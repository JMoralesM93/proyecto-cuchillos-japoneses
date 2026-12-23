

# Trabajo final bootcamp



Proyecto final del bootcamp de análisis de datos sobre una tienda de cuchillos japoneses.



## Contexto

Negocio con venta en tienda física y online, y servicios (afilado, cuchillos personalizados, accesorios). Los datos los facilita el propietario del negocio y no se publican en este repositorio, porque contienen información comercial (costes, márgenes y stock).



## Preguntas de negocio



### Evolución y rentabilidad

- ¿Cómo ha evolucionado la facturación y el beneficio en los últimos años?

- ¿Cuál es la rentabilidad del negocio y cómo ha cambiado con el tiempo?

- ¿Qué líneas de negocio (tienda física, online, servicios) han crecido más?



### Productos e inventario

- ¿Qué categorías y marcas tienen más margen?

- ¿Cuáles son los productos más y menos rentables?

- ¿Cuánto vale el stock y qué parte está parada (sin rotación)?



### Ventas y canales

- ¿Qué canal genera más ingresos y margen?

- ¿Hay estacionalidad en las ventas?



### Servicios y clientes

- ¿Cuánto aportan los servicios al ingreso total?

- ¿Los clientes que contratan servicios vuelven a comprar más?



### Operativa

- ¿Qué tasa de devoluciones hay y por qué motivos?



## Herramientas

Excel · Power Query · SQL · Python · R · Power BI · Git/GitHub



## Estructura del proyecto

- `data/raw/`: datos originales del propietario. No se modifican y no se suben a GitHub.

- `excel/`: libro de trabajo donde se hace la limpieza.

- `data/processed/`: datos limpios en CSV, listos para SQL, Python, R y Power BI.



## Datos

| Tabla | Estado |

|---|---|

| Inventario (productos, costes y precios) | Recibida, en limpieza |

| Clientes | Pendiente |

| Pedidos | Pendiente |



## Proceso de limpieza del inventario



### 1. Importación

El inventario es una exportación de WooCommerce (CSV con `;` como separador y UTF-8). Tiene 800 filas y 44 columnas, la mayoría metadatos técnicos (Facebook, SEO, notificaciones). Se importó en Excel con Datos > Desde texto/CSV, sin abrirlo con doble clic, y se conservó una hoja con el original importado como copia de seguridad.



### 2. Selección y renombrado de columnas

Se conservaron solo las columnas útiles y se renombraron en minúsculas y sin espacios, para poder usarlas igual en SQL:



`nombre`, `stock`, `precio`, `id_categoria`, `coste`



Las columnas `MARGEN` y `Meta: _alg_wc_cog_profit_margin` se descartaron, porque la exportación las dejó en notación científica y estropeadas. El margen se recalcula desde el precio y el coste.



### 3. Tipos de datos

Con Power Query se fijaron `precio` y `coste` como número decimal fijo, y `stock` e `id_categoria` como número entero.



### 4. Columnas calculadas

| Columna | Qué es | Fórmula |

|---|---|---|

| `precio_sin_iva` | Precio de venta sin IVA | `precio / 1,21` |

| `margen_eur` | Beneficio por unidad en euros | `precio_sin_iva - coste` |

| `margen_pct` | Margen sobre el precio sin IVA | `margen_eur / precio_sin_iva` |

| `valor_stock_coste` | Dinero invertido en el stock | `MAX(0; stock) * coste` |

| `sin_coste` | Marca `sí` si el coste está vacío o es 0 | |

| `duplicado` | Marca `sí` si el nombre aparece más de una vez | |



`margen_eur`, `margen_pct` y `valor_stock_coste` quedan vacíos cuando no hay coste, para no mostrar márgenes falsos. El stock negativo se trata como 0 en el valor del stock.



### 5. Limpieza de filas

- [ ] Eliminar las 5 filas sin nombre (están totalmente vacías).

- [ ] Eliminar los duplicados que son una fila vacía gemela de otra con datos (la mayoría de los 12 nombres repetidos).

- [ ] Unificar el nombre escrito con distinta mayúscula (`Nigara SG2` y `Nigara Sg2`).

- [ ] Consultar al propietario el producto con dos precios distintos antes de borrar nada.

- [ ] Los productos con stock negativo (3) se mantienen marcados, sin corregir.



Criterio general: no se borra nada que tenga datos sin confirmarlo antes con el propietario.



### 6. Calidad de los datos

- 355 de 800 productos no tienen coste (310 vacíos y 45 a 0), por lo que solo se puede calcular el margen en el resto.

- 28 productos no tienen precio.

- 3 productos tienen stock negativo.

- Las categorías vienen como ID numéricos de WordPress, sin nombre. Se creará una tabla `categorias` y se contrastará con la clasificación real de la tienda.



## Estado

En curso: limpieza del inventario. Pendientes las tablas de clientes y pedidos. Las preguntas se irán ajustando según los datos disponibles.

