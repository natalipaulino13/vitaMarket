# AC2.2 · Nota de comprobación: Packs semanales

Página: [`catalogo-adaptable.html`](../../catalogo-adaptable.html) · Estilos propios: [`scss/ac22.scss`](../../scss/ac22.scss), compilado a [`css/ac22.css`](../../css/ac22.css) · Bootstrap 5.3.9 en local: `css/bootstrap.min.css`

Boceto estrecho previo: [boceto-estrecho.svg](boceto-estrecho.svg)

## 1. Anchos (mobile-first)

| Ancho | Columnas | Resultado | Captura |
|---|---|---|---|
| 320 px | 1 | El menú pasa a varias líneas, el texto de los botones se parte en 2 líneas. Sin solapamientos, recortes ni desplazamiento horizontal. | [01-320.png](capturas/01-320.png) |
| 375 px | 1 | Ficha a todo el ancho, el botón cabe en una línea. | [02-375.png](capturas/02-375.png) |
| 600 px (intermedio) | 2 | `row-cols-sm-2` desde 576 px; fichas 3 y 4 en la segunda fila. | [03-600.png](capturas/03-600.png) |
| 768 px | 2 | Nombre y menú en la misma línea (`@media (min-width: 768px)` de `ac22.css`). | [04-768.png](capturas/04-768.png) |
| 1280 px | 4 | `row-cols-xl-4`: los 4 packs en una fila, misma altura (`h-100`). | [05-1280.png](capturas/05-1280.png) |

Las 4 columnas se aplican desde 1200 px (`xl`) y no desde 992 px (`lg`): con `lg` cada ficha quedaba tan estrecha que el texto del botón se partía en 3 líneas. El cambio se decidió según el contenido, no según un dispositivo.

## 2. Teclado y foco

Se recorrió la página con Tab: el orden es menú → botones de las fichas → pie, y todos los enlaces reciben el foco.

| Problema detectado | Causa | Corrección | Antes | Después |
|---|---|---|---|---|
| El foco del menú casi no se veía sobre el verde. | `.nav-link:focus-visible` de Bootstrap (especificidad 0,2,0) quitaba el `outline` y ganaba a nuestra `a:focus-visible` (0,1,1). | `.cabecera-packs .nav-link:focus-visible` con `outline: 3px solid #ffffff`. | [06-foco-menu-antes.png](capturas/06-foco-menu-antes.png) | [06-foco-menu.png](capturas/06-foco-menu.png) |
| Con el foco, el botón cambiaba al verde de Bootstrap. | Bootstrap pinta el botón con sus variables `--bs-btn-…`. | Cambiar esas variables (primero en `.btn-success`; con Sass, en el mixin `boton-pack`) para usar los verdes de VitaMarket. | [07-foco-boton-antes.png](capturas/07-foco-boton-antes.png) | [07-foco-boton.png](capturas/07-foco-boton.png) |

## 3. Imágenes, encabezados y enlaces

- Las 4 imágenes son informativas y tienen `alt` descriptivo (por ejemplo, «Hamburguesas vegetales del pack vegano»). Se adaptan al ancho con `card-img-top`, sin anchos ni alturas fijas.
- Encabezados: un `h1` («Packs semanales por dieta») y un `h2` por ficha. No se salta ningún nivel.
- Cada botón describe su destino («Ver productos sin gluten en el catálogo») y lleva a una página real. No hay botón de compra: un aviso indica que la compra no está disponible en el prototipo.

## 4. Contraste de los colores añadidos

Calculado con la fórmula de WCAG 2.

| Colores | Dónde | Contraste | Mínimo |
|---|---|---|---|
| Blanco sobre `#2f5d34` | Cabecera, pie y botones | 7,67:1 | 4,5:1 |
| Blanco sobre `#24482a` | Botón con ratón encima o con foco | 10,32:1 | 4,5:1 |
| `#2f5d34` sobre `#e8f3e4` | Etiqueta del precio | 6,71:1 | 4,5:1 |
| `#212529` sobre `#e8f3e4` | Aviso | 13,5:1 | 4,5:1 |
| `#1a4fa3` sobre blanco | Recuadro del foco | 7,8:1 | 3:1 |
| Blanco sobre `#2f5d34` | Recuadro del foco en menú y pie | 7,67:1 | 3:1 |

## 5. Prueba con una compañera

Prueba realizada por Mia Kaori con su teléfono móvil (pantalla estrecha). Se le dieron 4 tareas sin ayuda.

| Tarea | Resultado | Observaciones |
|---|---|---|
| 1. Llegar a los packs desde Inicio | Sí | Observó un poco la página antes de encontrar el enlace, pero lo encontró sin dificultad. |
| 2. ¿Qué pack es el más barato y cuánto cuesta? | Sí | Comparó los precios y le pareció útil que estuvieran visibles en cada ficha. |
| 3. ¿Se puede comprar un pack? ¿Cómo lo sabes? | Sí | Entendió que no hay compra real por los botones y el aviso de la página. |
| 4. Ver los productos del pack sin gluten y volver | Sí, con alguna duda | Volvió usando el menú, pero comentó que la opción de volver podría estar más visible en el móvil. |

Al preguntarle qué cambiaría, comentó que los precios podrían destacar más y que los botones fueran fáciles de localizar y pulsar.

### Cambios aplicados tras la prueba

| Comentario | Cambio | Captura |
|---|---|---|
| Que los precios destaquen más | El precio va en una etiqueta con fondo verde claro (`.precio-pack` con `inline-block`, `padding` y `border-radius`). | [08-mejora-precio.png](capturas/08-mejora-precio.png) |
| Que volver sea más visible | Enlace «← Volver a los packs semanales» debajo del título de `catalogo.html`. | [09-mejora-volver.png](capturas/09-mejora-volver.png) |
| Botones fáciles de pulsar | Ya ocupaban todo el ancho de la ficha (`w-100`), pero los de una línea medían 38 px de alto. Se aumentó el relleno vertical con `--bs-btn-padding-y: 0.625rem`: ahora miden 46 px, por encima de los 44 px recomendados para pulsar con el dedo. | [10-mejora-boton.png](capturas/10-mejora-boton.png) |

## 6. Ampliación con Sass

El CSS propio se escribe en [`scss/ac22.scss`](../../scss/ac22.scss) y se compila con la extensión Live Sass Compiler de VS Code (configuración en `.vscode/settings.json`) a `css/ac22.css`, que se enlaza después de Bootstrap. El archivo `.css` no se edita a mano.

| Requisito | Dónde está | Qué genera en el CSS |
|---|---|---|
| Variables (7) | `$verde`, `$verde-hover`, `$verde-claro`, `$foco`, `$blanco`, `$radio`, `$espacio`. `$verde` aparece en 5 reglas del CSS generado y `$blanco` en 7. | Sass escribe el valor en cada regla, por ejemplo `#2f5d34`. |
| Regla anidada | `.cabecera-packs, .pie-packs` contiene `.nav-link`, y este contiene `&:hover`, `&:focus-visible` y `&[aria-current="page"]`. Dos niveles. | Selectores completos como `.cabecera-packs .nav-link:hover, .pie-packs .nav-link:hover`. |
| Mixin con parámetros | `@mixin boton-pack($fondo, $texto, $fondo-hover)`, que da valor a las variables `--bs-btn-…` de Bootstrap. Usa interpolación `#{ }` porque son propiedades personalizadas de CSS. | Dos bloques con las mismas propiedades y distintos valores. |
| Dos variantes del componente | `.btn-pack` (verde con texto blanco) en los botones de las fichas y `.btn-pack-claro` (blanco con texto y borde verdes) en el nuevo enlace «Ver el catálogo completo» del aviso, que lleva a `catalogo.html`. | `.btn-pack` y `.btn-pack-claro`. |

Captura: [11-sass-variantes.png](capturas/11-sass-variantes.png). La página se ve igual que antes de pasar a Sass, y la variante blanca tiene un contraste de 7,67:1 (`#2f5d34` sobre blanco).