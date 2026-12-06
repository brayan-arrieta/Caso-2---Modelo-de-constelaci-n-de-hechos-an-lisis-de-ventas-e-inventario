# Caso 2 --- Modelo de constelación de hechos: análisis de ventas e inventario

**Universidad de Costa Rica**\
**Facultad de Ciencias Agroalimentarias**\
**Escuela de Economía Agrícola y Agronegocios**\
**Curso:** AE-0163 --- Gestión y Visualización de Datos\
**Periodo:** II Ciclo 2026\
**Autor:** Brayan Arrieta Coto

------------------------------------------------------------------------

## Descripción del proyecto

Este repositorio contiene el desarrollo del Caso 2 del curso Gestión y
Visualización de Datos. El proyecto implementa en Power BI un modelo
dimensional de **constelación de hechos** para analizar conjuntamente
dos procesos de negocio: las ventas en línea y la disponibilidad de
inventario.

El análisis utiliza las tablas de hechos `Fact.OnlineSales` y
`Fact.Inventory`, relacionadas mediante dimensiones compartidas. A
partir de este modelo se construye un dashboard interactivo de una sola
página que permite explorar el comportamiento comercial, la distribución
de descuentos y la disponibilidad de productos.

## Pregunta de negocio

> ¿En qué medida los niveles de inventario disponible responden al
> comportamiento de las ventas por producto, fabricante y tipo de
> tienda, y qué oportunidades existen para mejorar la gestión del
> inventario y reducir posibles desequilibrios entre oferta y demanda?

## Objetivos

-   Implementar un modelo de constelación con varias tablas de hechos y
    dimensiones compartidas.
-   Analizar las ventas y el inventario desde perspectivas comunes, como
    producto, fecha y tienda, según las relaciones disponibles en el
    modelo.
-   Identificar diferencias en el comportamiento de las ventas y la
    disponibilidad de productos.
-   Examinar la distribución de descuentos por tipo de stock.
-   Presentar indicadores y visualizaciones que faciliten la
    interpretación de los datos y apoyen el análisis de negocio.

## Modelo de datos

### Tablas de hechos

  -----------------------------------------------------------------------
  Tabla                   Proceso analizado       Información principal
  ----------------------- ----------------------- -----------------------
  `Fact.OnlineSales`      Ventas en línea         Importes de ventas,
                                                  cantidades
                                                  comercializadas y
                                                  descuentos, de acuerdo
                                                  con los campos
                                                  disponibles en la
                                                  fuente.

  `Fact.Inventory`        Inventario              Existencias y
                                                  cantidades de
                                                  inventario, de acuerdo
                                                  con los campos
                                                  disponibles en la
                                                  fuente.
  -----------------------------------------------------------------------

### Dimensiones seleccionadas

  -----------------------------------------------------------------------
  Dimensión                           Función analítica
  ----------------------------------- -----------------------------------
  `dim.Date`                          Permite analizar la información por
                                      periodos y años calendario, cuando
                                      la relación temporal esté
                                      disponible para cada hecho.

  `dimProduct`                        Permite analizar los hechos por
                                      producto, clase de producto y
                                      fabricante, según los atributos
                                      existentes.

  `dim.Store`                         Permite segmentar la información
                                      por tienda o tipo de tienda, según
                                      las relaciones disponibles.

  -----------------------------------------------------------------------

La estructura corresponde a una **constelación de hechos** porque
contiene más de una tabla de hechos que comparte dimensiones
conformadas. No se define como una combinación de un esquema estrella y
uno copo de nieve.

### Granularidad y agregación

Antes de comparar ventas e inventario es necesario comprobar la
granularidad de ambas tablas. Las ventas pueden estar registradas por
transacción o línea de producto, mientras que el inventario puede
representar existencias por producto, tienda y fecha de corte.

Por ello, no se deben sumar registros históricos de inventario como si
fueran existencias simultáneas. Para comparar ventas con inventario, se
debe definir un corte temporal de inventario coherente y evitar
duplicaciones al cruzar tablas de hechos.

## Preparación de datos

En la exploración inicial se seleccionaron las tablas de hechos
`Fact.OnlineSales` y `Fact.Inventory`, así como las dimensiones
`dim.Date`, `dimProduct`, `dim.Store` y `dim.Currency`.

Como parte de la depuración de `dimProduct`, se planteó retirar campos
que no resultaban pertinentes para el objetivo del dashboard o que no
contenían información útil en la revisión inicial. Entre ellos se
mencionaron atributos de tamaño, peso y unidades de medida, así como
`StopSaleDate`, `ImageURL` y `ProductURL`.

En `dim.Store` se planteó retirar `CloseDate` por ausencia de valores y
campos de dirección o códigos postales que no aportaban al análisis
propuesto.

La eliminación definitiva de columnas debe confirmarse en el archivo de
Power BI y responder a la calidad y pertinencia de los datos, procurando
conservar los campos necesarios para las relaciones y el análisis.

## Dashboard

El informe se plantea en **una sola página**, con formato panorámico
16:9. Su propósito es integrar el análisis comercial y el análisis de
inventario en una vista ejecutiva e interactiva.

### Filtros

-   Año calendario.
-   Empresa manufacturera.
-   Clase de producto.
-   Tipo de tienda.

La disponibilidad y el efecto de cada filtro dependen de las relaciones
implementadas en el modelo.

### Indicadores principales

-   Ventas totales.
-   Unidades vendidas.
-   Inventario disponible.

### Visualizaciones

  ---------------------------------------------------------------------------------------
  N.º               Visualización     Campos o medidas principales    Propósito
  ----------------- ----------------- ------------------------------- -------------------
  1                 Barras agrupadas: Tipo de stock y                 Comparar el volumen
                    unidades vendidas `[Unidades Vendidas]`;          de unidades
                    por tipo de stock `[Ventas Totales]` como         vendidas entre
                                      información sobre herramientas  categorías de
                                                                      stock.

  2                 Barras agrupadas: Tipo de stock y                 Comparar los
                    descuentos por    `[Descuentos Totales]`; ventas  descuentos
                    tipo de stock     y porcentaje de descuento como  monetarios y
                                      información sobre herramientas  contextualizarlos
                                                                      respecto a las
                                                                      ventas.

  3                 Columnas          Tipo de tienda y                Examinar cómo se
                    agrupadas:        `[Inventario Disponible]`       distribuyen las
                    inventario por                                    existencias entre
                    tipo de tienda                                    tipos de tienda.

  4                 Dispersión:       `[Unidades Vendidas]` en X,     Contrastar el
                    ventas frente a   `[Inventario Disponible]` en Y, movimiento
                    inventario por    `[Ventas Totales]` como tamaño  comercial con las
                    producto          y producto como detalle         existencias
                                                                      disponibles por
                                                                      producto.

  5                 Matriz            Producto, `[Ventas Totales]`,   Consultar el
                    comparativa por   `[Unidades Vendidas]`,          detalle y reconocer
                    producto          `[Inventario Disponible]`,      diferencias entre
                                      `[Balance Inventario-Ventas]` y ventas y
                                      `[Cobertura Relativa]`          existencias.

  6                 Barras agrupadas: Empresa manufacturera y         Identificar
                    ventas por        `[Ventas Totales]`; unidades    fabricantes con
                    fabricante        vendidas como información sobre mayor volumen de
                                      herramientas                    ventas.
  ---------------------------------------------------------------------------------------

El gráfico circular inicialmente utilizado para mostrar descuentos se
sustituye por barras, ya que facilitan la comparación entre categorías.

### Interpretación del cruce ventas-inventario

El gráfico de dispersión permite explorar cuatro situaciones relativas a
las medianas de ventas e inventario:

-   **Ventas altas e inventario alto:** productos con movimiento
    comercial elevado y existencias también elevadas.
-   **Ventas altas e inventario bajo:** productos que podrían requerir
    revisión de reposición.
-   **Ventas bajas e inventario alto:** productos cuya disponibilidad
    podría ser elevada respecto a su movimiento comercial.
-   **Ventas bajas e inventario bajo:** productos con menor movimiento y
    menor disponibilidad.

Estas categorías son señales para profundizar el análisis, no
conclusiones automáticas sobre desabastecimiento, exceso de inventario o
decisiones de compra. La interpretación depende del periodo de ventas,
la fecha de corte del inventario y la granularidad de los datos.

## Medidas DAX

Las siguientes medidas constituyen la base propuesta para las
visualizaciones. Los nombres de tablas y columnas deben ajustarse a los
nombres exactos presentes en el modelo.

``` dax
Ventas Totales =
SUM(Fact.OnlineSales[SalesAmount])
```

``` dax
Unidades Vendidas =
SUM(Fact.OnlineSales[SalesQuantity])
```

``` dax
Descuentos Totales =
SUM(Fact.OnlineSales[DiscountAmount])
```

``` dax
Inventario Disponible =
SUM(Fact.Inventory[OnHandQuantity])
```

``` dax
Balance Inventario-Ventas =
[Inventario Disponible] - [Unidades Vendidas]
```

``` dax
Cobertura Relativa =
DIVIDE(
    [Inventario Disponible],
    [Unidades Vendidas],
    0
)
```

``` dax
Porcentaje Descuento =
DIVIDE(
    [Descuentos Totales],
    [Ventas Totales],
    0
)
```

### Consideraciones sobre las medidas

-   `Ventas Totales`, `Unidades Vendidas` y `Descuentos Totales` se
    calculan a partir de `Fact.OnlineSales`.
-   `Inventario Disponible` se calcula a partir de `Fact.Inventory`. La
    fórmula simple con `SUM` solo es apropiada si los registros que
    quedan en el contexto representan existencias que se pueden sumar
    sin duplicar cortes históricos.
-   `Balance Inventario-Ventas` compara existencias disponibles con
    unidades vendidas. Es una diferencia entre magnitudes y periodos que
    deben ser compatibles; no representa por sí sola una medición de
    desabastecimiento.
-   `Cobertura Relativa` expresa la razón entre inventario disponible y
    unidades vendidas dentro del contexto filtrado. No equivale a días
    de inventario.
-   `Porcentaje Descuento` expresa descuentos sobre ventas. Debe
    comprobarse que `DiscountAmount` y `SalesAmount` estén definidos en
    bases monetarias compatibles.
-   Para el gráfico de dispersión, cada punto debe representar un
    producto y el inventario debe agregarse de forma coherente con su
    fecha de referencia, tienda y granularidad.

## Hallazgos y resultados

El dashboard está diseñado para obtener hallazgos cuantitativos sobre
ventas, descuentos, inventario y fabricantes. Los resultados definitivos
deben documentarse una vez que se ejecuten las medidas y se revisen los
filtros en el archivo `.pbix`.

En la exploración visual inicial se observó la siguiente distribución de
la cantidad de descuentos por tipo de stock:

  Tipo de stock     Participación observada
  --------------- -------------------------
  High                              57,03 %
  Mid                               30,09 %
  Low                               12,88 %

Esta distribución indica que la categoría High concentra la mayor
participación de los descuentos mostrados en el dashboard inicial. No
permite concluir, por sí sola, que tenga una tasa de descuento superior
o una rentabilidad menor.

También se observó que la categoría Store presenta la mayor
disponibilidad de producto en la visualización inicial de inventario por
tipo de tienda. La magnitud exacta debe verificarse con la medida y los
filtros del informe.

Se recomienda completar esta sección con cifras verificadas del `.pbix`,
incluyendo ventas totales, unidades vendidas, inventario disponible,
principales fabricantes y productos que destaquen en el cruce de ventas
e inventario.

## Herramientas utilizadas

-   **Microsoft Power BI Desktop:** preparación, modelado y
    visualización de datos.
-   **DAX:** creación de medidas explícitas para los indicadores del
    dashboard.
-   **Python (opcional):** posible complemento para análisis o
    visualizaciones estadísticas adicionales. El diseño principal
    prioriza los visuales nativos de Power BI para conservar la
    interactividad con segmentadores y filtros.

## Referencias

-   GeeksforGeeks. (2025). *Fact Constellation in Data Warehouse
    modelling*.
    https://www.geeksforgeeks.org/dbms/fact-constellation-in-data-warehouse-modelling/
-   IBM. (2021, 8 de marzo). *IBM InfoSphere Data Architect: Starflake
    schemas*.
    https://www.ibm.com/docs/es/ida/9.1.2?topic=schemas-starflake
-   Snowflake. (2026). *¿Qué es un esquema en estrella? Guía completa
    del modelado de datos*.
    https://www.snowflake.com/content/snowflake-site/global/es/fundamentals/star-schema

------------------------------------------------------------------------

**Proyecto académico --- Caso 2, AE-0163 Gestión y Visualización de
Datos, II Ciclo 2026.**
