# Alcance de caché: la sucursal como parte de primera clase

Todas las memorias del cliente que guardan respuestas del servidor
(`useMetadataCache`, el lote `/q` con sus partes `mm:`/`m:`/`i:`, las listas de
opciones y la caché de filas de la tabla) se aíslan por el alcance
que devuelve `cacheScope()` de `@asteby/metacore-runtime-react`:
`org:user:lang`, más segmentos opcionales de sucursal y mercado.

Seguimiento: el fitment se aísla por cliente (commits d619f968/391ab38d), no
por alcance; no lee `cacheScope()` ni se registra en `onCacheScopeChange`.
Conectarlo sería otro PR.

Una respuesta del servidor puede depender de la sucursal activa (cabecera
`X-Branch-ID`): `/metadata/modal`, existencias, opciones filtradas por mercado.
Sin la sucursal en el alcance, una memoria de 30 s llenada en la sucursal A se
serviría en la B.

## Contrato

```ts
import { setCacheScopeBranchProvider, syncCacheScope } from '@asteby/metacore-runtime-react'

setCacheScopeBranchProvider(() => activeBranchId) // string | number | null | undefined
// al cambiar de sucursal:
syncCacheScope()
```

- Solo se acepta `string` (no vacío tras recortar) o `number` finito. Cualquier
  otro tipo (objeto, booleano, `NaN`, `Infinity`, arreglo, función, símbolo,
  `bigint`) lanza y el alcance queda desconocido (falla cerrado): convertido en
  texto colapsaría sucursales distintas en una misma clave.
- El proveedor recorta las cadenas (`' b1 '` = `'b1'`). Un `branch` explícito de
  `setCacheScopeProvider` NO se recorta, para no cambiar claves existentes.
- Valor no vacío: la clave pasa a `org:user:lang:branch=id=<id codificado>:market=legacy`
  (mismo formato que ya usaba `branch` en `CacheScopeParts`; `scopedDimension`
  y `composeScope` son el único sitio que lo construye).
- Semántica de «sin sucursal»: aquí `null` significa «sin segmento»; en el
  `branch` de `setCacheScopeProvider`, `null` significa «todas»
  (`branch=all`). No son equivalentes.
- Sin proveedor, o con `null`/`undefined`/`''`/solo espacios: la clave es EXACTAMENTE la de
  antes (`org:user:lang`). Hay pruebas que fijan el formato.
- Funciona con las dos vías de lectura: `auth_user` en `localStorage` y
  `setCacheScopeProvider`. Si el objeto de `setCacheScopeProvider` trae
  `branch` (incluso `null` = «todas»), manda ese; el proveedor de sucursal solo
  rellena el `undefined`.
- Falla cerrado: si el proveedor lanza, el alcance es `null` y nada se lee ni
  se guarda en memoria.
- Reacciona igual que un cambio de idioma o usuario: al cambiar el alcance,
  `syncCacheScope()` (o cualquier llamada a `cacheScope()`) avisa a las memorias
  registradas con `onCacheScopeChange`, que se vacían. `flushQueryBatch`
  compara `cacheScope()` al lanzar y al volver la respuesta, así que lo que
  viajaba para la sucursal anterior se descarta (`batch scope changed`).
- Ningún consumidor asume tres segmentos: se revisaron todos los usos de
  `cacheScope()`/`peekCacheScope()`; solo `bulk-image-wizard` parte la clave y
  toma los dos primeros segmentos (org:user), que no cambian.

## Relación con lo que ya existía

- `optionsScope()` (listas de opciones) añade `|<active_branch_id>` leído de
  `localStorage`. Se conserva para los hosts que solo guardan esa llave (su
  clave no cambia) y ahora usa `readActiveBranchId()` (antes duplicaba la
  lectura). Un host que alimenta el proveedor de sucursal queda aislado por el
  alcance mismo; el sufijo es redundante pero inofensivo.
- Los selectores de relación reaccionan a la sucursal con
  `useActiveBranchSignature()` (refetch en caliente); eso es de UI, no de
  caché, y sigue igual.

## Cómo lo usa un host (Ops)

Ops hoy devuelve `lang@branch:<id>` desde el proveedor de idioma
(`cache-scope-sync.ts`, `cacheScopeVariant`) para colar la sucursal. Al adoptar
esta API:

1. El proveedor debe leer la MISMA fuente que pone la cabecera `X-Branch-ID`.
   En Ops es `localStorage` (`active_branch_id`, `lib/api.ts`), no el store:
   `activeBranchId` del store vale el centinela `'all'` para «Todas» (daría
   `branch=id=all`) y `resetActiveBranch({persisted:false})` cambia el store sin
   tocar `localStorage`. Correcto:

   ```ts
   setCacheScopeBranchProvider(() => {
       const v = localStorage.getItem('active_branch_id')
       return v && v !== 'all' ? v : null
   })
   ```
2. El proveedor de idioma devuelve solo el idioma.
3. Retirar `cacheScopeVariant` y llamar `syncCacheScope()` al cambiar de
   sucursal (donde hoy lo hace para el idioma).

## Coste y migración

- Al adoptar el proveedor, cada cambio de sucursal vacía metadata, lotes,
  opciones y tabla (deliberado: es lo que impide servir la sucursal A en la B).
- Las memorias se vacían una vez solo si la clave realmente cambia. Ops (que
  viene de `lang@branch`) las vacía. Un host sin cuña previa que mapee «todas» a
  `null` conserva la clave `org:user:lang`: la metadata persistida antes de
  adoptar el proveedor se reutiliza y pudo pedirse con otra sucursal; si
  importa, llamar `clearMetadataCache()` al adoptar.
