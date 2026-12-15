# Filtros del tablero (`DashboardFilters`)

`@asteby/metacore-runtime-react` trae el filtro de un tablero como piezas que se
combinan: el estado (`useDashboardFilter`), la barra (`<DashboardFilters>`) y el
consumo (`<DashboardGrid filter={...}>`). El contrato de datos (`DashboardFilter`,
`DashboardWidget.params`) coincide campo por campo con el del kernel, de modo que
el filtro se envía tal cual al backend.

```
useDashboardFilter ──► filter ──► <DashboardFilters value onChange />   (barra)
                          └─────► <DashboardGrid filter loadData />      (datos)
                                       loadData(keys, filter) ──► backend
```

## Receta

```tsx
import {
  DashboardFilters,
  DashboardGrid,
  useDashboardFilter,
  type LoadWidgetData,
} from '@asteby/metacore-runtime-react'
import { useQueryClient } from '@tanstack/react-query'

export function SalesDashboard({ widgets, branches }) {
  // ?preset=&from=&to=&compare=&branches=  (URL > almacenamiento > initial)
  const { filter, setFilter } = useDashboardFilter(
    { preset: 'this_month', compare: 'previous_period' },
    { url: true },
  )
  const [refreshTick, setRefreshTick] = React.useState(0)
  const [loading, setLoading] = React.useState(false)

  // `loadData` recibe el filtro como segundo argumento. Su identidad cambia con
  // `refreshTick`: así «Actualizar» recarga sin tocar el filtro.
  const loadData = React.useCallback<LoadWidgetData>(
    async (keys, f) => {
      setLoading(true)
      try {
        return await api.post('/dashboard/widgets/data', { keys, filter: f })
      } finally {
        setLoading(false)
      }
    },
    [refreshTick],
  )

  return (
    <>
      <DashboardFilters
        value={filter}
        onChange={setFilter}
        branches={branches /* [{ id, name }]; se oculta con 1 o ninguna */}
        onRefresh={() => setRefreshTick((n) => n + 1)}
        refreshing={loading}
        locale="es-MX"
      />
      <DashboardGrid widgets={widgets} loadData={loadData} filter={filter} locale="es-MX" currency="MXN" />
    </>
  )
}
```

Sin `filter`, `DashboardGrid` se comporta exactamente como antes y `loadData` se
llama solo con las claves.

## `DashboardFilter`

| Campo | Tipo | Notas |
| --- | --- | --- |
| `preset` | `today` `last_7_days` `last_30_days` `this_month` (defecto) `last_month` `this_year` `custom` | |
| `from`, `to` | `YYYY-MM-DD` inclusivos | solo con `custom` |
| `compare` | `none` (defecto) `previous_period` `same_period_last_year` | |
| `branches` | `string[]` (uuid) | vacío o ausente = todas las que el usuario ve |
| `tz` | zona IANA | resuelve «hoy»; sin ella, la del navegador |
| `week_start` | `0..6` | reservado para presets semanales |

El tablero recarga cuando el filtro cambia **por valor** (el orden de `branches`
no importa y un objeto nuevo igual al anterior no recarga). Una respuesta tardía
de un filtro anterior se descarta.

### Períodos resueltos

`resolveDashboardPeriod(filter, now?)` devuelve los días concretos y la ventana de
comparación. Es la referencia que la barra y las etiquetas usan; el backend debe
aplicar los mismos rangos:

- `this_month`: del día 1 a hoy. `this_year`: del 1 de enero a hoy.
- `last_30_days`: hoy y los 29 días anteriores (igual `last_7_days`).
- `previous_period`: en `this_month`/`last_month`, el mes anterior con los mismos
  días transcurridos (se recorta si es más corto); en `this_year`, el año anterior;
  en los demás, la ventana de igual duración inmediatamente anterior.
- `same_period_last_year`: el mismo rango un año antes (29 de febrero → 28).

Si el backend ya calculó otra ventana, devuélvela en `WidgetData.compare_period`
(`{ from, to }`) y la etiqueta «vs …» la usa en lugar de la derivada.

## Persistencia y URL

```ts
useDashboardFilter(initial, {
  url: true,                                     // history.replaceState
  // url: { read: () => search, write: (s) => navigate({ search: s }) },  // tu router
  storage: webStorageDashboardFilter('ops:dashboard'),   // o tu adaptador { load, save }
})
```

Orden al montar: URL > almacenamiento > `initial` > defecto. Solo se escribe en la
URL lo que difiere de `initial`. Helpers puros para otros usos:
`dashboardFilterToSearch(filter, into?, defaults?)`, `dashboardFilterFromSearch(search, base?)`,
`searchHasDashboardFilter(search)`. Los parámetros inválidos se ignoran: una URL
editada a mano nunca rompe el tablero.

## `<DashboardFilters>`

Controlado (`value` / `onChange`). Props útiles: `branches`, `onRefresh` +
`refreshing` (botón «Actualizar» deshabilitado y `aria-busy` mientras carga),
`presets` y `compares` (subconjuntos; `compares={[]}` oculta el comparativo),
`collapsible` / `defaultOpen` (en móvil los controles se pliegan tras un botón
«Filtros (resumen)» con `aria-expanded`), `calendarProps` (`locale` de date-fns,
`weekStartsOn`, `labels` del calendario).

Al elegir «Rango personalizado» se rellena con el período en pantalla (el filtro
nunca queda a medias) y se abre el calendario de rango; el primer clic empieza un
rango nuevo y «Aplicar» lo confirma. Debajo se muestra siempre el período resuelto
y, si se compara, `vs 01/10–20/10`.

Todos los textos salen de i18n (`dashboardFilters.*`, `dashboardWidget.*` en
`@asteby/metacore-i18n`, es/en); el `defaultValue` en inglés cubre hosts que no
cargan el bundle base.

## `WidgetData` ampliado

| Campo | Render |
| --- | --- |
| `delta` | ▲/▼ + porcentaje + «vs 01/10–31/10»; frase completa para lector de pantalla («Sube 14.2% frente a 01/10–31/10»). Nunca solo color. |
| `currency` | moneda de las filas del widget (gana sobre la del tablero) |
| `by_currency` | una línea por moneda con su formato y su delta, sin convertir ni sumar; la moneda del alcance primero. Con `by_branch`, detalle por sucursal en un Popover. Una sola moneda: KPI normal |
| `unavailable` / `reason` | tarjeta informativa (`role=status`, no error): `mixed_currencies`, `too_many_currencies`, `too_many_branches`; otro motivo, texto genérico |
| `series_by_currency` | `[{ currency, series }]` o `{ MXN: [...] }`. Barras/línea/área: una serie por moneda en la misma gráfica, leyenda con patrón de trazo (no solo color) y nota «cada serie está en su moneda y escala». Pie/dona/lista: una sección por moneda |
| `compare_period` | ventana comparada que envía el host |

`DashboardWidget.params`:

- `period_override: false`: el widget ignora el período del tablero. Con filtro
  muestra la insignia «Fijo» y no muestra delta.
- `compare`, `branch_scope`, `currency`: los lee el host; `currency` fija la moneda
  de formato si las filas no la traen.

`currencyLines`, `branchGroups`, `currencySeriesList`, `isCurrencyGuardReason`,
`MultiCurrencyStat` y `formatLineAmount` (antes copiadas en Ops) se exportan desde
el SDK con los mismos nombres y firmas: en Ops basta con importar de
`@asteby/metacore-runtime-react` y borrar la copia local.

### Selectores (shadcn, sin `<select>` nativo)

«Período» y «Comparar» usan el `Select` de shadcn/Radix de `@asteby/metacore-ui`
(mismo aspecto que el resto del panel en claro y oscuro y en móvil, en lugar de la
lista del navegador). Teclado completo: flecha abajo/arriba o Enter abren la
lista, flechas mueven, Enter elige, Esc cierra sin cambiar y escribir salta a la
opción (type-ahead). Cada disparador se nombra con su etiqueta visible
(`aria-labelledby`). El contrato no cambia: mismas props, misma forma de
`DashboardFilter`, mismos parámetros de URL.

El selector de sucursales sigue siendo múltiple (casillas) y, desde 8 sucursales,
añade un buscador (`dashboardFilters.branchesSearch`, «Sin resultados» con
`dashboardFilters.branchesEmpty`).
