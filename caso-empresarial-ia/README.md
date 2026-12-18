# Caso Empresarial IA | Análisis de ventas y rentabilidad

**Power BI · Power Query · DAX · Modelo estrella · Analítica con IA**

Proyecto de Business Intelligence que transforma datos comerciales de una empresa ficticia en un informe interactivo para analizar ventas, rentabilidad, desempeño de vendedores y comportamiento de clientes. Integra funciones de IA de Power BI para explorar factores asociados con el margen, descomponer resultados y detectar variaciones en las ventas.

![Resumen ejecutivo de ventas](assets/resumen-ejecutivo.png)

## Objetivo del proyecto

Apoyar decisiones comerciales mediante indicadores y visualizaciones que permitan responder:

- ¿Qué productos generan más ingresos y cuáles tienen mayor margen?
- ¿Cómo evolucionan las ventas y qué variaciones requieren investigación?
- ¿Qué vendedores, regiones y segmentos concentran los resultados?
- ¿Qué características se asocian con operaciones de margen alto?
- ¿Qué acciones pueden mejorar la rentabilidad?

## Datos y alcance

El modelo utiliza un archivo Excel con datos ficticios para práctica académica. Cada fila de `FactVentas` representa una operación de un solo producto y se identifica mediante `VentaID`.

| Elemento | Alcance |
|---|---:|
| Operaciones | 4,990 |
| Productos | 24 |
| Clientes | 100 |
| Vendedores | 12 |
| Periodo del ejercicio | 2025–2026, con noviembre de 2026 parcial |
| Tabla calendario | 730 fechas |

Los importes se expresan en **unidades monetarias del ejercicio**; no se asigna una moneda. La utilidad corresponde a ventas menos costo de los productos y no incorpora gastos operativos, impuestos, devoluciones ni cancelaciones.

## Herramientas y metodología

| Herramienta | Aplicación |
|---|---|
| Excel | Fuente de las tablas comerciales |
| Power Query | Importación, promoción de encabezados y asignación de tipos |
| Modelo estrella | Relación de ventas con productos, clientes, vendedores y fechas |
| DAX | Indicadores, clasificación de margen y comparaciones temporales |
| Power BI | Dashboard, filtros y exploración de resultados |
| IA nativa de Power BI | Influenciadores clave, divisiones de IA, anomalías y narrativa inteligente |

Flujo del análisis: **Excel → Power Query → modelo estrella → medidas DAX → visualizaciones → interpretación comercial**.

### Modelo de datos

```mermaid
erDiagram
    DimClientes ||--o{ FactVentas : ClienteID
    DimProductos ||--o{ FactVentas : ProductoID
    DimVendedores ||--o{ FactVentas : VendedorID
    DimFecha ||--o{ FactVentas : Fecha
```

Las dimensiones filtran la tabla de hechos mediante relaciones de uno a muchos. La ciudad corresponde al cliente; la región corresponde al vendedor. La dimensión de fecha permite comparar periodos y ordenar los meses cronológicamente.

## Indicadores principales

Resultados de la selección completa del modelo:

| Indicador | Resultado |
|---|---:|
| Ventas totales, después de descuentos | 21,225,914.50 |
| Costo total | 15,672,900.00 |
| Utilidad | 5,553,014.50 |
| Margen de utilidad | 26.16% |
| Unidades vendidas | 44,953 |
| Total de operaciones | 4,990 |
| Ticket promedio por operación | 4,253.69 |
| Operaciones con margen superior al 30% | 2,359 — 47.27% |
| Crecimiento comparable, enero–octubre 2026 vs. 2025 | 32.40% |

El dashboard también presenta cumplimiento frente a un objetivo fijo de 100,000. El resultado de 21,225.91% refleja que esa meta está superada; conviene calibrarla por periodo y región antes de utilizarla para evaluar el desempeño.

## Visualizaciones en Power BI

### 1. Resumen ejecutivo de ventas

Reúne seis tarjetas KPI, una serie mensual de ventas, ranking de productos, participación por categoría, ventas por vendedor, mapa por ciudad y una tabla de detalle. Incluye siete filtros: año, mes, producto, categoría, vendedor, región y segmento.

La captura al inicio muestra esta página con el mapa activo.

### 2. Influenciadores de margen

Explora qué características de producto, vendedor, región y descuento se asocian con una operación cuyo margen supera el 30%. Permite comparar las clases «Margen Alto» y «Margen Bajo» y explorar segmentos.

<details>
<summary>Ver influenciadores de margen</summary>

![Influenciadores de margen](assets/dashboard-2.png)

</details>

El visual identifica asociaciones, no causalidad. La estimación infinita que puede aparecer para descuento indica inestabilidad del ajuste; no debe interpretarse como un efecto ilimitado. Para analizar descuentos se deben contrastar proporciones observadas y tamaños de grupo.

### 3. Descomposición de ventas

Utiliza un árbol de descomposición para explorar las ventas por categoría, producto, región, vendedor y cliente. Las divisiones de IA ayudan a buscar contribuciones altas o bajas dentro de cada rama.

<details>
<summary>Ver árbol de descomposición</summary>

![Descomposición de ventas](assets/dashboard-3.png)

</details>

### 4. Tendencias y narrativa

Presenta ventas mensuales de periodos completos, detección nativa de anomalías con rango esperado, narrativa inteligente y una lectura ejecutiva dinámica en español. La serie excluye noviembre de 2026 por estar incompleto.

<details>
<summary>Ver tendencias y narrativa</summary>

![Tendencias y narrativa](assets/dashboard-4.png)

</details>

El crecimiento comparable utiliza enero–octubre de ambos años. La comparación entre el primer y el último punto de la narrativa describe otro cálculo y no equivale al crecimiento interanual. Un pico o caída tampoco constituye por sí solo una anomalía estadística.

### 5. Rentabilidad y decisiones

Compara ingresos, utilidad y margen por producto, crecimiento regional de meses comparables e ingresos por segmento. Complementa los resultados con propuestas de acción comercial.

<details>
<summary>Ver rentabilidad y decisiones</summary>

![Rentabilidad y decisiones](assets/dashboard-5.png)

</details>

## Código principal

### Medidas DAX del informe

Las siguientes expresiones corresponden al modelo de Power BI. El archivo [medidas_principales.dax](dax/medidas_principales.dax) reúne sus 20 medidas y la clasificación de margen por operación.

**Ventas después de descuentos**

```dax
Ventas Totales =
SUMX(
    FactVentas,
    FactVentas[Cantidad] *
    FactVentas[PrecioUnitario] *
    (1 - FactVentas[Descuento])
)
```

**Costo, utilidad y margen ponderado por ingresos**

```dax
Costo Total =
SUMX(
    FactVentas,
    FactVentas[Cantidad] * RELATED(DimProductos[CostoUnitario])
)

Utilidad = [Ventas Totales] - [Costo Total]

Margen Utilidad = DIVIDE([Utilidad], [Ventas Totales], 0)
```

**Operaciones y ticket promedio**

```dax
Total Operaciones = DISTINCTCOUNT(FactVentas[VentaID])

Ticket Promedio = DIVIDE([Ventas Totales], [Total Operaciones], 0)
```

**Crecimiento con periodos comparables**

```dax
Crecimiento Comparable =
DIVIDE(
    [Ventas Comparables Actual] - [Ventas Comparables Anterior],
    [Ventas Comparables Anterior],
    0
)
```

Las dos medidas de ventas comparables toman el año del último registro y excluyen su mes. Conservan filtros comerciales, pero reemplazan los filtros de fecha para fijar la misma ventana temporal en ambos años. Sus definiciones completas están en el archivo DAX.

### SQL

Esta versión documenta la implementación verificada en **Excel, Power Query y DAX**. Las consultas SQL originales del proyecto están pendientes de incorporar. El [estado del módulo SQL](sql/README.md) registra este pendiente; las expresiones anteriores son DAX.

## Hallazgos y decisiones propuestas

| Hallazgo | Interpretación y acción propuesta |
|---|---|
| Servidor lidera ingresos con 4,816,375.00 y utilidad con 1,007,575.00, pero su margen es 20.92%. | Revisar costos y descuentos, y evaluar ventas complementarias de productos con mayor margen. |
| Audífonos alcanza un margen de 41.50%; Teclado, 40.51%; Escáner, 39.87%. | Distinguir margen porcentual de contribución absoluta antes de priorizar productos. |
| Mayorista concentra 60.15% de los ingresos con margen de 24.07%; Empresarial alcanza 29.34% de margen. | Revisar condiciones comerciales y explorar oportunidades en clientes empresariales. |
| Norte crece 48.29% y Sur 17.64% en enero–octubre de 2026 frente al mismo periodo de 2025. | Priorizar el diagnóstico de Sur con información de cartera y oportunidades. |
| Carlos Pérez lidera las ventas con 2,087,033.00. | Comparar territorio, cartera y cobertura para identificar prácticas comerciales replicables. |
| Las ocho operaciones con descuento de 35% tienen margen agregado de −7.69%. | Revisar autorizaciones de descuento y establecer controles para evitar ventas con pérdida. |

Estas acciones son propuestas derivadas del análisis; el proyecto no acredita mejoras de negocio posteriores a su implementación. Los patrones del conjunto ficticio tampoco constituyen evidencia de mercado.

## Estructura del repositorio

```text
caso-empresarial-ia/
├── README.md
├── assets/                    # Imágenes de las cinco páginas
├── datos/
│   └── Base_Comercial_Modelo_Estrella.xlsx
├── dax/
│   └── medidas_principales.dax
├── powerbi/
│   ├── Caso_Empresarial_IA.pbix
│   └── Caso_Empresarial_IA.pdf
└── sql/
    └── README.md              # Estado de las consultas originales
```

## Cómo explorar el proyecto

1. Descarga el repositorio completo para conservar las imágenes y archivos vinculados.
2. Abre [Caso_Empresarial_IA.pbix](powerbi/Caso_Empresarial_IA.pbix) en Power BI Desktop. Los datos importados permiten explorar el informe guardado.
3. Para actualizar los datos, cambia la ruta del Excel en los pasos de origen de Power Query y selecciona [Base_Comercial_Modelo_Estrella.xlsx](datos/Base_Comercial_Modelo_Estrella.xlsx). El PBIX conserva la ruta local utilizada durante su desarrollo.
4. Prueba los filtros, las ramas del árbol de descomposición y los influenciadores de margen.
5. Consulta la [versión PDF](powerbi/Caso_Empresarial_IA.pdf) para una vista estática. La exportación no representa el mapa de la primera página; la captura del README sí lo incluye.

GitHub muestra las imágenes y el código; la interacción con el dashboard requiere abrir el PBIX en Power BI Desktop.

## Competencias aplicadas

Modelado dimensional, preparación de datos con Power Query, cálculo de indicadores con DAX, análisis de rentabilidad, comparación temporal, diseño de dashboards y comunicación de hallazgos mediante funciones de IA de Power BI.
