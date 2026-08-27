# MatchPoint

App móvil para organizar partidos de pádel amateur: crear un partido, encontrar
jugadores del mismo nivel y zona, cargar el resultado y que quede validado por los
cuatro. Resuelve el problema real de que los partidos se arman en grupos de WhatsApp
y el resultado nunca queda registrado en ningún lado, así que no hay ranking ni
reputación que sobrevivan al partido siguiente.

Publicada en la App Store: https://apps.apple.com/app/id6784829408

---

## Stack

Versiones tomadas del `package.json` del proyecto.

**App**
- Expo `~54.0.35`
- React Native `0.81.5`
- React `19.1.0`
- TypeScript `~5.9.2` en modo `strict`
- React Navigation: `@react-navigation/native` `^7.1.18`, `native-stack` `^7.3.25`, `bottom-tabs` `^7.8.1`
- `@tanstack/react-query` `^5.90.5`
- `@supabase/supabase-js` `^2.99.1`
- `@react-native-async-storage/async-storage` `2.2.0` (persistencia de sesión)
- `react-native-svg` `15.12.1`, `lucide-react-native` `^0.542.0` (iconografía y gráficos)
- `expo-image-picker` `~17.0.11`, `expo-clipboard` `~8.0.8`, `expo-linking` `~8.0.12`, `expo-splash-screen` `~31.0.13`
- `react-native-safe-area-context` `~5.6.0`, `react-native-screens` `~4.16.0`

**Backend (Supabase)**
- Postgres con RLS, funciones `SECURITY DEFINER` (RPC) y Realtime
- Edge Functions en Deno (`delete-account`, `cancel-expired-matches`)

**Testing y build**
- Jest `^29.7.0` + `jest-expo` `~54.0.0` + `@testing-library/react-native` `^12.9.0`
- Dos suites separadas: unitaria con Supabase mockeado, y una suite de contrato/flujo
  contra la base real (`jest.real.config.js`)
- EAS Build/Submit para distribución en iOS y Android

---

## Arquitectura

Cuatro capas, con una regla que no se rompe: **las pantallas no hablan con Supabase**.
Todo acceso a datos pasa por `src/services/*`, que exponen funciones planas sin hooks y
devuelven siempre `{ data, error }` o `{ error }`. React Query orquesta cuándo se llaman
y cuándo se invalida lo cacheado.

```mermaid
flowchart TB
    subgraph UI["UI"]
        S["screens/<br/>auth · tabs · flow"]
        C["components/<br/>MatchCard · MatchChat · ui"]
    end

    subgraph NAV["navigation/"]
        RN["RootNavigator<br/>(Native Stack)"]
        MT["MainTabs<br/>(Bottom Tabs)"]
        NT["types.ts<br/>RootStackParamList"]
    end

    subgraph STATE["Estado"]
        AC["AppContext<br/>sesión + tema"]
        RQ["React Query<br/>queryClient + queryKeys"]
        HK["hooks/<br/>useSubmitMatchResult"]
    end

    subgraph SVC["services/ — única capa con acceso a datos"]
        SV["matches · matchResults · ranking<br/>matchChat · userProfile · playerRatings<br/>matchHistory · matchReports · rpc"]
    end

    subgraph SB["Supabase"]
        PG[("Postgres + RLS")]
        RPC["RPC SECURITY DEFINER<br/>join_match · leave_match · delete_match<br/>mp_submit_match_result<br/>mp_confirm_match_result<br/>mp_submit_corrected_result<br/>mp_submit_player_ratings<br/>mp_register_late_leave"]
        RT["Realtime<br/>postgres_changes"]
        EF["Edge Functions<br/>delete-account<br/>cancel-expired-matches"]
        AU["Auth"]
    end

    S --> C
    S --> RN
    RN --> MT
    NT -.tipa.-> RN
    S --> HK
    HK --> RQ
    RQ --> SV
    S --> AC
    AC --> AU
    SV --> PG
    SV --> RPC
    SV --> EF
    RPC --> PG
    EF --> PG
    RT -.invalida queries.-> RQ
    PG -.emite cambios.-> RT
```

### Flujo de datos: carga y confirmación de un resultado

El caso más interesante del sistema, porque combina RPC, cache y realtime.

```mermaid
sequenceDiagram
    participant J1 as Jugador 1
    participant SC as SubmitResultScreen
    participant HK as useSubmitMatchResult
    participant SV as services/matchResults
    participant PG as Postgres (RPC)
    participant RT as Realtime
    participant J2 as Jugador 2 (otro device)

    J1->>SC: carga los sets
    SC->>HK: submit(sets)
    HK->>SV: submitMatchResult(matchId, sets)
    SV->>SV: valida participante, estado y ventana de 30 min
    SV->>PG: rpc mp_submit_match_result(p_try_finalize: true)
    PG->>PG: guarda submission y evalúa si ya hay consenso
    PG-->>SV: outcome: submitted | pending | confirmed | disputed
    SV-->>HK: { error, outcome, detail }
    HK->>HK: invalida matchResultState, match y, si finalizó, profile y ranking
    PG-->>RT: cambio en match_result_submissions / match_results
    RT-->>J2: evento en el canal del partido
    J2->>HK: invalida matchResultState y refetchea
```

Encima de realtime hay un `refetchInterval` de 15 s en la query de estado del resultado:
si el socket se cae o el evento se pierde, la pantalla igual converge.

---

## Modelo de datos

Entidades y relaciones que el cliente usa (sin DDL). El esquema vive en el proyecto
Supabase; la suite de tests reales verifica que estas tablas y los RPC existan con los
nombres y firmas que el cliente espera.

```mermaid
erDiagram
    profiles ||--o{ match_players : "juega"
    profiles ||--o{ matches : "crea"
    profiles ||--o{ match_messages : "envía"
    profiles ||--o{ match_reports : "reporta"
    profiles ||--o{ reputation_events : "recibe"
    profiles }o--|| zones : "zona preferida"
    profiles ||--o{ schedules_profiles : "disponibilidad"
    schedules ||--o{ schedules_profiles : ""

    matches ||--o{ match_players : "tiene"
    matches ||--o{ match_result_submissions : "recibe"
    matches ||--o| match_results : "resuelve en"
    matches ||--o{ match_messages : "chat"
    matches ||--o{ match_reports : ""
    matches }o--|| clubs : "se juega en"
    matches }o--|| sports : "deporte"
    clubs }o--|| zones : "ubicado en"

    profiles {
        uuid id PK
        text name
        text avatar_url
        int level
        int points
        int ranking
        int wins
        int losses
        int matches_played
        int positive_reviews
        int negative_reviews
        int reputation
        uuid preferred_zone_id FK
        text preferred_side
        text dominant_hand
        text player_archetype
    }

    matches {
        uuid id PK
        uuid creator_id FK
        uuid club_id FK
        text club_name
        text address
        timestamptz scheduled_at
        int level
        int max_players
        text status
    }

    match_players {
        uuid match_id FK
        uuid user_id FK
        int team
    }

    match_result_submissions {
        uuid id PK
        uuid match_id FK
        uuid submitted_by FK
        text status
        jsonb sets
        timestamptz created_at
    }

    match_results {
        uuid id PK
        uuid match_id FK
        uuid submitted_by FK
        text status
        int winner_team
        jsonb sets
        timestamptz confirmed_at
    }

    match_messages {
        uuid id PK
        uuid match_id FK
        uuid sender_id FK
        text content
        text message_type
        timestamptz created_at
        timestamptz deleted_at
    }

    match_reports {
        uuid match_id FK
        uuid reporter_id FK
        uuid reported_user_id FK
        text report_type
        text reason
        text comment
        text status
    }
```

Dos decisiones de modelado que valen la aclaración:

- **`match_result_submissions` y `match_results` son tablas distintas.** La primera es el
  log de lo que declaró cada jugador; la segunda es el resultado oficial del partido, uno
  solo por partido. Sin esa separación no hay forma de reconstruir quién dijo qué cuando
  aparece una disputa.
- **Los sets viven en `jsonb`**, no en una tabla `sets` normalizada. Un partido de pádel
  amateur tiene dos o tres sets, siempre se leen completos y nunca se consultan por
  separado; normalizarlos habría agregado un join a cada lectura sin habilitar ninguna
  consulta que la app haga.

---

## Decisiones técnicas

### 1. Confirmación de resultados entre jugadores

**Problema.** Cuatro personas juegan, una carga el resultado y ese número define puntos
y ranking de las cuatro. El que carga tiene incentivo para mentir, y el resto se entera
después. Sin un mecanismo de validación, el ranking no vale nada al mes de operar.

**Alternativas evaluadas.**
- Que el creador del partido cargue y listo. Un solo punto de confianza, y justo el que
  tiene más interés en el resultado.
- Confirmación de a uno: alguien carga, los demás aprietan "confirmar". Rápido, pero se
  confirma por inercia sin mirar lo que se está confirmando.
- Carga independiente de cada jugador y consenso automático. Más fricción, pero el dato
  que se compara es el que cada uno declaró sin ver el del otro.

**Qué elegí.** Cada jugador carga su resultado por separado, en `match_result_submissions`.
El RPC `mp_submit_match_result` se invoca con `p_try_finalize: true`: al guardar cada
submission, Postgres evalúa si ya hay suficiente información para cerrar el partido y
devuelve el desenlace en la misma llamada (`submitted`, `pending`, `confirmed`,
`disputed`). Si las cargas coinciden, el resultado pasa a `confirmed` y recién ahí se
aplican los puntos. Si no coinciden, queda `disputed` y no se aplica nada.

El resultado oficial vive en `match_results` con cuatro estados:

```mermaid
stateDiagram-v2
    [*] --> waiting: partido sin cargas
    waiting --> pending: primera submission
    pending --> pending: más submissions, sin consenso todavía
    pending --> confirmed: las cargas coinciden
    pending --> disputed: las cargas no coinciden
    confirmed --> [*]: puntos aplicados
    disputed --> annulled: resolución administrativa
    disputed --> [*]
```

Alrededor de eso hay tres controles más:

- **Ventana de 30 minutos.** `RESULT_UNLOCK_DELAY_MS` bloquea la carga hasta media hora
  después del horario de inicio. Evita el resultado cargado antes de jugar y el partido
  fantasma creado para farmear puntos.
- **Correcciones explícitas.** `mp_submit_corrected_result` permite mandar una corrección
  mientras el resultado no esté `confirmed`; el cliente chequea el estado antes de
  llamar y un resultado confirmado no se toca más.
- **Reportes.** Desde la pantalla de carga se puede reportar a un jugador; el reporte se
  clasifica en `result_dispute`, `fair_play`, `abuse`, `no_show` u `other` y queda en
  `match_reports` con estado `open`.

**Trade-off aceptado.** Un resultado disputado queda trabado hasta resolución
administrativa: no hay desempate automático, porque cualquier regla automática
(gana la mayoría, gana el primero que cargó) es exactamente la que un grupo coordinado
puede explotar. Prefiero un partido sin puntos a un ranking envenenado. Y sí, es más
fricción: cuatro cargas en vez de una.

### 2. La lógica sensible vive en RPCs de Postgres, no en el cliente

**Problema.** El cliente corre con la `anon key`, que por definición es pública. Todo lo
que decida el cliente sobre puntos, cupos o resultados es, en la práctica, opcional para
cualquiera que hable HTTP contra la API.

**Alternativas evaluadas.**
- Lógica en el cliente + RLS. RLS controla *quién* toca *qué fila*, pero no expresa bien
  reglas como "solo si hay lugar y el partido todavía no empezó y no estás en otro
  partido activo".
- Una API propia (Node) entre la app y la base. Control total, pero un servicio más para
  operar, desplegar y monitorear, en un producto de dos personas.
- Funciones `SECURITY DEFINER` en Postgres, expuestas como RPC de PostgREST.

**Qué elegí.** Postgres. Unirse, salir, borrar un partido, cargar/confirmar/corregir un
resultado y calificar jugadores son todos RPC. Corren con permisos elevados, ven el
estado real de las tablas sin que RLS les tape filas, y devuelven un contrato uniforme
`(ok, code, message)` que el cliente traduce a mensajes en español. El permiso de
ejecución se revoca de `anon` y se concede solo a `authenticated`.

**Trade-off aceptado.** Lógica de negocio en PL/pgSQL: menos ergonómico para testear que
TypeScript, sin tipos compartidos con el cliente, y el versionado de funciones es más
frágil. Lo compensé con la suite de contrato: tests que corren contra la base real e
invocan cada RPC con un UUID inexistente, solo para verificar que la función existe con
esa firma exacta. Los tests unitarios mockean Supabase y pasan en verde aunque alguien
renombre un parámetro; estos no.

### 3. Cupos y condiciones de carrera

**Problema.** Un partido tiene `max_players` (4 por defecto). Dos jugadores tocando
"unirme" en el mismo segundo desde dos teléfonos leen la misma cantidad de jugadores,
los dos concluyen que hay lugar y los dos entran. Un partido de pádel con cinco jugadores
es un bug visible para el usuario, no una sutileza teórica.

**Alternativas evaluadas.**
- Chequear el cupo en el cliente antes de insertar. Es el bug, escrito como solución.
- Un `UNIQUE` o un `CHECK` que impida pasarse del máximo. Cubre la inserción, pero no
  permite transicionar el estado del partido en la misma operación ni devolver un motivo
  entendible.
- Serializar la operación en el servidor con un lock.

**Qué elegí.** Serializar por partido dentro del RPC, antes de leer nada:

```sql
perform pg_advisory_xact_lock(hashtextextended(p_match_id::text, 0));
select m.status, m.max_players into v_status, v_max_players
from public.matches m where m.id = p_match_id for update;
```

El advisory lock es por `match_id`: las operaciones sobre un mismo partido se serializan,
sobre partidos distintos siguen siendo concurrentes. Dentro de la misma transacción se
valida el estado, se inserta o borra la fila de `match_players` y se recalcula el estado
del partido entre `open` y `scheduled`. El resultado vuelve como `(ok, code, message)`,
con códigos que el cliente traduce: `MATCH_FULL`, `MATCH_NOT_JOINABLE`,
`USER_ALREADY_IN_MATCH`, `MATCH_NOT_LEAVABLE`, `HAS_ACTIVE_MATCH`.

`leave_match` además es idempotente: si el jugador ya no estaba en el partido, devuelve
`ok` en vez de error, porque el reintento tras un timeout de red es el caso normal en
móvil, no la excepción.

Dos reglas de negocio que se apoyan en lo mismo:
- Un jugador no puede estar en dos partidos activos a la vez.
- El creador solo puede irse si está solo, y en ese caso el partido se borra. Ese borrado
  también es un RPC `SECURITY DEFINER`: la tabla `matches` no tiene policy de `DELETE`,
  así que un `.delete()` desde el cliente afectaba cero filas **sin devolver error** y
  dejaba partidos huérfanos. Lo detectó la suite de tests reales, no la unitaria.

**Trade-off aceptado.** El advisory lock serializa las operaciones de un mismo partido, y
la latencia de unirse depende de la transacción anterior. Con cuatro cupos por partido es
irrelevante; con un lock global no lo sería.

### 4. Ranking y puntos

**Problema.** Un ranking que se pueda calcular en el cliente es un ranking que se puede
inventar en el cliente. Además tiene que ser barato de leer: la pestaña de ranking se
abre en cada sesión.

**Alternativas evaluadas.**
- Elo por partido. Correcto para competitivo real, opaco para el usuario amateur y
  sensible a partidos falsos.
- Calcular todo al vuelo agregando el historial en cada lectura. Un scan del historial
  completo cada vez que alguien abre una pestaña.
- Puntos acumulados materializados en `profiles`, escritos solo por el servidor.

**Qué elegí.** `profiles.points` es la fuente de verdad y solo se escribe desde el
servidor, cuando un resultado pasa a `confirmed`. El nivel es derivado, no almacenado:
`getLevelFromPoints` mapea puntos a cinco tramos (Iniciación 0, Básico 80, Intermedio 200,
Avanzado 380, Élite 600). El orden del ranking es explícito y tiene desempates definidos:
puntos, después nivel, después partidos jugados — sin ese último criterio el orden entre
empatados cambia entre renders y la lista "salta" cuando el usuario la scrollea.

El nivel derivado también alimenta el matchmaking: un partido se muestra con un rango de
nivel del creador ±1, acotado a 1–5.

**Trade-off aceptado.** Un ranking por puntos acumulados premia el volumen: el que juega
más sube, aunque pierda seguido. Es intencional para una comunidad amateur que arranca
de cero — el objetivo es que la gente juegue y cargue resultados. Un sistema tipo Elo es
mejor cuando ya hay masa crítica y un histórico creíble, y para eso hace falta primero la
masa crítica. El costo de migrar después es un recálculo desde el historial de
`match_results` confirmados, que es justamente el dato que la app viene guardando.

### 5. Tiempo real con canales de Supabase

**Problema.** Cuatro personas mirando la misma pantalla del mismo partido desde cuatro
teléfonos. Si uno se une, los otros tres tienen que ver el cupo actualizado sin hacer
pull-to-refresh. Lo mismo con las cargas de resultado, que es donde la gente está
mirando la pantalla y esperando.

**Alternativas evaluadas.**
- Polling puro. Simple, pero o refresca lento o quema batería y requests.
- Push notifications para todo. Sirve para avisar fuera de la app, no para mantener una
  pantalla abierta en sincronía.
- `postgres_changes` de Supabase Realtime, filtrado por partido.

**Qué elegí.** Un canal por pantalla, con el `matchId` en el nombre para que se cierre
junto con la pantalla, y filtros server-side por fila:

```ts
supabase.channel(`match-detail-live-${matchId}`)
  .on("postgres_changes",
      { event: "*", schema: "public", table: "match_players", filter: `match_id=eq.${matchId}` },
      () => void refreshMatch())
  .subscribe();
```

El evento **no trae el dato a la UI**: dispara una invalidación de React Query y la
pantalla refetchea por el mismo camino que usa siempre. Así hay un solo código de lectura,
que ya pasa por las policies de RLS, en vez de dos rutas de datos que pueden divergir.
El listado de búsqueda usa un canal global sin filtro, porque ahí interesa cualquier
partido nuevo, no uno en particular.

Sobre eso hay un `refetchInterval` de 15 s en la query de estado del resultado. Realtime
sobre WebSocket en móvil se cae: túnel, cambio de red, app en background. El polling es el
piso que garantiza convergencia; realtime es la optimización de latencia encima.

**Trade-off aceptado.** Invalidar en vez de aplicar el payload significa un round-trip
extra por evento. A cambio, un solo camino de lectura y cero riesgo de que la UI muestre
una fila que RLS no le habría dejado leer.

Hoy el chat no está sobre este mecanismo: `match_messages` se lee al abrir el chat y el
mensaje propio se agrega de forma optimista al enviarlo, pero los mensajes de los demás no
llegan solos. Está en la lista de abajo.

### 6. React Query como estado de servidor, no un store global

**Problema.** Casi todo el estado de esta app es una copia de algo que vive en Postgres:
partidos, perfil, ranking, historial, estado del resultado. Meter eso en un store global
es reimplementar cache, invalidación y estados de carga a mano.

**Alternativas evaluadas.**
- Redux o Zustand para todo. Mucho boilerplate para datos que en realidad son cache, y
  la lógica de "esto está viejo, recargalo" queda desparramada en thunks.
- `useState` + `useEffect` por pantalla. Es lo mismo, escrito cuatro veces, con cuatro
  bugs distintos de race condition al desmontar.
- React Query para lo remoto, Context solo para lo que es genuinamente global.

**Qué elegí.** El corte es explícito: **AppContext** guarda las dos únicas cosas que no
son cache de servidor — la sesión de auth y el tema — y **React Query** todo lo demás,
con defaults definidos en un solo lugar (`staleTime` 15 s, `gcTime` 5 min, `retry` 1,
`refetchOnReconnect: true`, `refetchOnWindowFocus: false`) y claves centralizadas
(`profile`, `ranking`, `match(id)`, `matchResultState(id)`).

Las claves centralizadas son lo que hace que la invalidación sea auditable: cuando un
resultado se confirma, el hook invalida `matchResultState`, `match`, `profile` y `ranking`
en un solo lugar, porque confirmar cambia puntos y por lo tanto ranking. Con claves
armadas ad-hoc en cada pantalla, ese fan-out se olvida en algún lado y el usuario ve
puntos viejos.

`refetchOnWindowFocus` va en `false` a propósito: en móvil el foco cambia constantemente
y el refetch por foco genera tráfico sin señal. La frescura la dan el `staleTime` corto,
realtime y `refetchOnReconnect`.

**Trade-off aceptado.** Los servicios devuelven `{ data, error }` en vez de lanzar
excepciones, así que cada `queryFn` tiene que convertir ese error en `throw` para que
React Query lo vea. Es una línea repetida por query. A cambio, los servicios son
funciones puras de datos, testeables sin React ni providers — y los tests unitarios de
servicios son la mayor parte de la suite.

### 7. TypeScript estricto

**Problema.** Los datos entran desde PostgREST, que devuelve `any` en la práctica, y las
formas cambian según cómo se escribió el `select`.

**Qué elegí.** `strict: true` desde el principio, dos fuentes de verdad de tipos
(`src/types/index.ts` para dominio, `src/navigation/types.ts` para rutas), y tipado
explícito de cada fila cruda en el borde de cada servicio antes de mapearla al tipo de
dominio.

Qué evitó concretamente:

- **Los embeds de PostgREST son objeto o array según el caso.** Un `profiles(name, level)`
  embebido puede volver como `{...}` o como `[{...}]`. Con `strict` el tipo es
  `T | T[] | null` y el compilador obliga a normalizarlo; de ahí salieron los helpers
  `firstNode` / `firstProfile` que se repiten en todos los servicios. Sin eso es un
  `undefined is not an object` en producción, en el device de otro.
- **Params de navegación.** `RootStackParamList` hace que `MatchDetail` acepte
  `{ match }` o `{ matchId }` y nada más. Cualquier `navigate` con la forma equivocada no
  compila. Es el bug clásico de React Navigation y desaparece entero.
- **Estados como uniones de literales.** `MatchResultStatus` es
  `"pending" | "confirmed" | "disputed" | "annulled"`. Agregar un estado rompe la
  compilación en todos los lugares que hacen exhaustividad sobre él, que es exactamente
  lo que uno quiere que pase.
- **Nulos del esquema.** `winner_team` es `number | null` y `confirmed_at` es
  `string | null` porque en la base pueden serlo; el compilador no deja leerlos sin
  contemplar el caso.

**Trade-off aceptado.** Los tipos de fila se escriben a mano y pueden desincronizarse del
esquema real: TypeScript valida contra lo que declaré, no contra Postgres. Podría generar
tipos desde el esquema; no lo hice porque el esquema todavía se movía. El reemplazo es la
suite de contrato contra la base real, que sí falla cuando una columna o un RPC cambia.

### 8. Borrado total de cuenta vía Edge Function

**Problema.** La App Store Review Guideline 5.1.1(v) exige que una app que permite crear
una cuenta permita borrarla desde la app, completa, no solo desactivarla. Borrar un
usuario de `auth.users` requiere la `service_role` key, que no puede estar en el cliente
bajo ninguna circunstancia — es una llave que ignora RLS entera.

**Alternativas evaluadas.**
- Un flag `deleted` en `profiles`. No cumple: los datos siguen ahí. Riesgo de rechazo.
- Mandar al usuario a un formulario web para pedir la baja. Fuera de la app; es
  exactamente lo que la guideline quiere evitar.
- Una Edge Function con la `service_role` del lado del servidor.

**Qué elegí.** La función `delete-account` corre en Deno, dentro de Supabase, y usa dos
clientes distintos a propósito:

1. Un cliente **anon** que reenvía el header `Authorization` del que llama, y hace
   `auth.getUser()` para resolver **quién es**. Si el token no vale, corta con 401.
2. Un cliente **service role** que borra, y que solo actúa sobre el `user.id` que devolvió
   el paso 1.

El `userId` nunca se toma del body: se deriva del token verificado. Ese es el punto entero
del diseño — si se leyera del body, cualquiera con un token válido borraría la cuenta de
cualquier otro.

Después borra en orden de dependencias (`schedules_profiles`, `reputation_events` por
`user_id` y por `created_by`, `match_messages`, `match_reports`, `match_players`,
`profiles`) y recién al final llama a `auth.admin.deleteUser`. Si alguna tabla falla,
responde 500 con el detalle y **no** borra el usuario de auth: prefiero una cuenta viva
con datos huérfanos, que un usuario de auth borrado con filas colgadas que nadie puede
limpiar después. Hay además un rate limit en memoria de 5 requests por IP cada 15 minutos,
solo acepta `POST`, y el cliente hace `signOut({ scope: "local" })` al recibir el OK.

**Trade-off aceptado.** El orden de borrado está escrito a mano en la función en vez de
delegarse a `ON DELETE CASCADE`. Es más frágil ante cambios de esquema — una tabla nueva
hay que agregarla acá — pero da control explícito sobre el orden y un error por tabla en
la respuesta, en lugar de una violación de foreign key genérica. Es la parte del sistema
que más disciplina exige al agregar tablas.

### 9. Nota transversal: dos suites de test con propósitos distintos

No estaba en la lista pero es la decisión que más bugs encontró. Los tests unitarios
mockean Supabase: son rápidos, corren en CI, cubren el mapeo y los caminos de error de
cada servicio (204 casos). El problema es que **pasan en verde aunque el backend haya
cambiado**, porque el mock nunca cambia.

Por eso hay una segunda suite, contra el proyecto Supabase real, en un config de Jest
separado (`npm run test:real`), con `npm run validate` como gate de pre-producción
(typecheck + unitarios + reales). Verifica que cada tabla y cada RPC que el cliente usa
existan con los nombres y firmas esperados, invocando los RPC con un UUID inexistente
para no mutar datos. La suite se saltea sola si no está configurada, así que nunca rompe
el pipeline por configuración faltante, y todo partido creado se limpia en `afterAll`
pase lo que pase.

Esa suite encontró dos bugs que los unitarios no podían ver: el `column reference
"match_id" is ambiguous` de `leave_match` — la función declaraba `match_id` como columna
de salida y el `DELETE` sin calificar chocaba con ella, enmascarado además por un
`EXCEPTION WHEN OTHERS` que lo devolvía como error genérico — y la ausencia de policy de
`DELETE` en `matches`, que hacía que el borrado desde el cliente afectara cero filas sin
error.

---

## Qué haría distinto hoy

**Chat sobre el mismo mecanismo de realtime que el resto.** Toda la app invalida React
Query desde canales de `postgres_changes`, pero el chat quedó con lectura al abrir más
append optimista del mensaje propio. Funciona para coordinar un partido puntual, pero es
la parte menos consistente del sistema y el usuario nota la diferencia. Es un canal más
sobre `match_messages` y mover el estado del chat a React Query.

**Tipos generados desde el esquema en vez de escritos a mano.** Los tipos de fila de cada
servicio están tipeados a mano contra lo que devuelve cada `select`. Con
`supabase gen types typescript` y una verificación en CI, la desincronización entre
cliente y esquema la agarra el compilador en vez de una suite que hay que acordarse de
correr. No lo hice porque el esquema se movía todas las semanas; hoy está lo bastante
estable como para congelarlo.

**Migraciones versionadas desde el día uno.** El esquema se editó en el dashboard de
Supabase y `supabase/migrations/` quedó vacío; lo único versionado en el repo son los dos
archivos SQL de los fixes de `leave_match` y `delete_match`, que se aplican a mano. Eso
significa que no hay forma de levantar el backend desde cero, ni de revisar un cambio de
esquema en un pull request, ni de tener un entorno de staging que sea de verdad igual a
producción. La suite de contra-la-base-real es un parche sobre ese problema: detecta que
algo cambió, pero no lo previene ni lo documenta. Es lo primero que ordenaría.
