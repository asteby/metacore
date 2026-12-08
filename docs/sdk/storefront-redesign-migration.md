# Migración del rediseño de tienda al SDK (`@asteby/storefront-react` >= la versión que publique estos PRs)

Para los agentes que implementan el rediseño de una tienda (Gods Nutrition, 7 Leguas, Protek...). Regla del dueño: **nada
hardcodeado, un primitivo una sola vez, shadcn/SDK antes que componentes propios**. Estas piezas viven en el SDK; la tienda
solo pone sus textos, sus íconos, su router y sus tokens.

Cuándo: cuando el «version packages» de changesets publique los PRs (#1707 tokens, #1708 cascarón, #1709 listados,
#1710 tarjeta y favoritos, #1711 avisos y guía). Hasta entonces la tienda sigue con sus piezas locales; **no las borres antes de
tener la versión publicada instalada**.

## 0. Qué ya existía (no lo reinventes)

`AnnouncementBar`, `Swatch`, `VariantSelectorUI`, `ProductThumb`/`ProductPreview`, `ThemeToggle`, `InstallApp`, `PendingButton`,
`Select` (todo en `/ui`); carrusel y banner (`/hero`); galería (`/product`); cajón del carrito (`/cart`); promociones
(`/promotions`); cuenta (`/account`); `themeToCss` / `<ThemeStyle>` (tema dinámico de `content.theme()`).

## 1. Orden

1. `pnpm up @asteby/storefront-react` y `import "@asteby/storefront-react/tokens.css"` **antes** de `ui.css` y de tu propio CSS.
2. Tokens (sección 2), luego piezas (sección 3), luego borrar el archivo local que quedó sin uso y su prueba.
3. Una pieza por PR, con la captura antes/después en claro y oscuro, móvil y escritorio.

## 2. Tokens: qué sale de `app/app.css`

`tokens.css` trae los valores por omisión en `:where(:root)`; lo que la tienda declare en `:root` gana. Borra de `app.css` lo que
coincida con el default y deja solo lo que de verdad es de la marca.

| En la tienda (hoy) | En el SDK |
| --- | --- |
| `--surface`, `--surface-2`, `--surface-3` | `--surface-1`, `--surface-2`, `--surface-3` (deja `--surface: var(--surface-1)` si algo local lo lee) |
| `--success-text/-wash/-line`, `--warning-*`, `--error-*` (claro y oscuro) | los mismos nombres: **borra los de la tienda**, salvo los que la marca cambie |
| `--radius-card`, `--radius-control`, `--shadow-soft` | los mismos nombres |
| `--text-xs: max(12px, 0.75rem)` y la escala | `--text-xs … --text-3xl` |
| `--brand-text` (el azul como texto en oscuro) | `--primary-text` (la tienda lo define en su bloque oscuro si el primario es oscuro) |
| botón/área táctil de 44 px escrita a mano | `--tap-size` |

Tema por tienda desde OPS: en el `root`, `<ThemeStyle theme={theme} dark policy={{ minContrast: 4.5 }} />` en lugar de armar el CSS a mano.
Los tokens oscuros viajan como `dark.<nombre>`; lo rechazado sale de `applyThemePolicy(theme, policy).rejected` (regístralo, no lo silencies).
Los nombres permitidos son los de `THEME_TOKEN_NAMES`; el `@theme inline` de Tailwind de la tienda sigue siendo suyo.

## 3. Qué export reemplaza qué archivo de `app/components` y `app/lib` (Gods)

| Archivo local | Reemplazo | Lo que se queda local |
| --- | --- | --- |
| `components/announcement-bar.tsx` | `AnnouncementBar` (`/ui`; ya publicado, ahora con `starts_at`/`ends_at` y `now={loaderTime}`) | el ícono (`renderIcon`) y el `Link` (`renderLink`) |
| `components/listing-patterns.tsx` (`ActiveFilterChips`, `ListingEmpty`) | `ActiveFilterChips`, `ListEmptyState` | `renderLink` con `<Link preventScrollReset>`; los textos de `t()` por props o `messages` |
| `lib/active-filters.ts` (+ su prueba) | `activeFilters`, `clearFiltersHref` | opciones: `tagLabels` → `valueLabels: { "f.tag": … }`, `inStockLabel` → `flags: [{ param: "disponible", label }]`, `tras` → `drop: ["tras"]` |
| conteo «N productos» suelto en `product-listing.tsx` | `ResultCount` (`count`, `total`, `locale`) | el sustantivo si no es «producto»: `messages={{ "results.other": "{count} …" }}` |
| `components/product-card.tsx` (marco, imagen, hover, enlace, precio con «desde», miniaturas, acción) | `ProductCard` | `badgeFor`, `objectiveTags`, `servingsRange`, `rating` (van en `badges`, `eyebrow`, `presentation`, `rating`); el precio con descuento automático (`price={…}`); `QuickAdd` (`renderAction`) |
| `components/trust-block.tsx` (lista ícono + texto) | `TrustStrip` / lista de `TrustStrip` | los textos (de `t()` y de `shop.policies`: el SDK no afirma nada) |
| botones de «Quitar / Deshacer» o avisos propios | `ToastProvider` + `useToast()` con `action: { onAction }` | el texto y la acción de deshacer |
| barra inferior móvil (rama `feat/redisenio-base`) | `BottomNav` (`hideOn`, `badge` del carrito, `renderLink`) | los íconos y las rutas (los `items`) |
| acordeones de PDP/ayuda hechos con `<details>` a mano | `Accordion` (`exclusive` si solo uno abierto) | el contenido |
| pestañas de categoría / vista (`hash-tabs-panel.tsx` si navega; si cambia paneles sin URL, NO) | `PillTabs` (enlaces con `aria-current`) | las URLs |
| corazón de favoritos | `FavoriteButton` + `useFavorites(localStorageFavorites("gods:favorites"))` | si hay favoritos en la cuenta (servidor): `createFavoritesAdapter({ list, add, remove })` |
| chip «Black Friday −20%» | `PromoChip` (`tone`, `value`, `href`) | el texto y la URL |
| `components/theme-toggle.tsx`, `components/pwa.tsx` | ya existen `ThemeToggle`, `InstallApp` de `/ui` (si la tienda aún tiene copia, bórrala) | — |

Al migrar `ProductCard` quita sus clases locales de la tarjeta (`tag-cat`, `badge`, colores `bg-white`, etc.) y vístela con
`classNames` o con los atributos `data-sf-card*`; si algo falta en el SDK, **pídelo como prop/slot en el SDK**, no lo reescribas en la tienda.

## 4. Reglas al integrar

- Textos: por props o `messages` (es/en del SDK, `shopMessages(locale, overrides)`); nada escrito dentro de la pieza.
- Sin colores en CSS de pieza: tokens. Si el diseño necesita un color nuevo, es un token (y entra en `THEME_TOKEN_NAMES`).
- Sin `window`/`localStorage` en el render: las piezas ya son seguras en SSR (`useFavorites` arranca vacío y se llena al hidratar).
- `BottomNav` va al FINAL del `<body>` (su espaciador reserva el alto) y se oculta en el pago con `hideOn={["/pagar"]}`; el aviso de `ToastProvider` se sube solo sobre la barra en móvil.
- Verifica: axe sin violaciones (incluido contraste, que las pruebas unitarias del SDK no miden), 390×844 y 1440×900, claro y oscuro, tamaños táctiles >= 44 px, sin scroll horizontal.

## 5. 7 Leguas y Protek

Mismas piezas, otros tokens: basta con su `content.theme()` (con `policy`) y sus textos. Si una necesita algo que Gods no, se añade
como prop opcional en el SDK (compatible hacia atrás), no se bifurca.
