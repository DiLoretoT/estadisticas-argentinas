# Contrato de los orígenes de datos

La versión 2 de Estadísticas Argentinas muestra 10 series en su página principal, según el acta de constitución del proyecto entregada el 02/11/2026. El acta se está reescribiendo porque cambiaron el alcance y los integrantes, así que las menciones al acta en este documento corresponden a la versión del 02/11/2026 y se revisan cuando exista la nueva. En este documento, "la carga" es el proceso automático que pide esos datos a los orígenes, los valida y los guarda en la base de datos. Cada serie sale de la API del INDEC, de la API de estadísticas del BCRA o de la API de argentinadatos.com. Las 4 series del INDEC usan la API de Series de Tiempo de datos.gob.ar como respaldo mientras la API del INDEC siga en beta, y la página del sitio que muestra el estado de cada carga registra qué fuente se usó. Este contrato fija qué pide la carga a cada origen y qué forma tiene la respuesta, según lo observado al consultar los orígenes el 02/11/2026. Las pruebas automáticas de la carga leen las respuestas reales grabadas en `carga/tests/fixtures/`.

## Las 10 series

En argentinadatos.com cada tipo de cotización del dólar se identifica con un nombre corto, que la API llama `casa`.

| Serie | Origen | Identificador en el origen | Frecuencia | Unidad | Último dato observado al consultar el 02/11/2026 |
|---|---|---|---|---|---|
| Dólar oficial | argentinadatos.com | casa `oficial` | Diaria, con sábados y domingos | Pesos por dólar | 02/11/2026 |
| Dólar blue | argentinadatos.com | casa `blue` | Diaria, con sábados y domingos | Pesos por dólar | 02/11/2026 |
| Dólar MEP | argentinadatos.com | casa `bolsa` | Diaria, con sábados y domingos | Pesos por dólar | 02/11/2026 |
| Dólar contado con liquidación | argentinadatos.com | casa `contadoconliqui` | Diaria, con sábados y domingos | Pesos por dólar | 02/11/2026 |
| Inflación (Índice de Precios al Consumidor, IPC, nacional) | API del INDEC, respaldo en datos.gob.ar | Servicio `ipc_nacional`, respaldo `148.3_INIVELNAL_DICI_M_26` | Mensual | Índice, base diciembre de 2016 | Agosto de 2026 en datos.gob.ar |
| Actividad económica (Estimador Mensual de Actividad Económica, EMAE, sin el efecto de la estacionalidad) | API del INDEC, respaldo en datos.gob.ar | Servicio `estimador-mensual-de-actividad-economica-nivel-general`, respaldo `143.3_NO_PR_2004_A_31` | Mensual | Índice, base 2004 igual a 100 | Julio de 2026 en datos.gob.ar |
| Desocupación | API del INDEC, respaldo en datos.gob.ar | Servicio `mercado_trabajo_eph`, respaldo `42.3_EPH_PUNTUATAL_0_M_30` | Trimestral | En datos.gob.ar, proporción de la población activa expresada como fracción | Segundo trimestre de 2026 en datos.gob.ar |
| Salarios (índice de salarios del INDEC) | API del INDEC, respaldo en datos.gob.ar | Servicio `indice_salarios`, respaldo `149.1_TL_INDIIOS_OCTU_0_21` | Mensual | Índice, base octubre de 2016 según datos.gob.ar | Julio de 2026 en datos.gob.ar |
| Reservas del BCRA | API del BCRA | variable `1` | Diaria, días hábiles | Millones de dólares | 29/10/2026 |
| Tasa de política monetaria | API del BCRA | variable `160` | Diaria, días hábiles | Porcentaje nominal anual | 10/07/2025, discontinuada |

## Forma de la respuesta de cada origen

### API del INDEC, en beta

Esta sección sale de la especificación pública de la API (`https://api.indec.gob.ar/v1/`) y de su catálogo, leídos el 04/11/2026. El estado beta y el vencimiento del token salen del sitio del INDEC, según la lectura del 03/11/2026 anotada en la evaluación de la propuesta técnica. Ningún pedido de datos se probó todavía, porque todos exigen un token y sin token la API responde 401.

El pedido es `GET https://api.indec.gob.ar/v1/<servicio>` con el encabezado `Authorization: Bearer <token>`. El token vence a los 12 meses y se guarda como secreto del entorno donde corre la carga, nunca en el repositorio. La carga registra una respuesta 401 como falla del sistema propio y no como falla del origen, porque la especificación define ese código como token faltante o inválido.

Los parámetros `select`, `order`, `limit` y `offset` eligen columnas, orden y porción de filas, y cada columna admite filtros como `eq` o `gte`. Una respuesta trae como máximo 1.000 filas, así que la carga trae la historia completa con varios pedidos ordenados por las columnas que identifican cada fila, que la especificación indica para cada servicio. Si el pedido incluye el encabezado `Prefer: count=exact`, la API responde 206 en lugar de 200 y el encabezado `Content-Range` informa el rango devuelto y el total de filas.

La respuesta es una lista de filas con estas tres características.

- Un servicio guarda muchas series en la misma tabla. El servicio `ipc_nacional` combina región, clasificador, nivel, código y tipo de indicador, y el servicio del EMAE combina la serie original, la desestacionalizada y la de tendencia-ciclo, que es una versión suavizada de la serie. La carga filtra hasta quedarse con una sola serie.
- El período es un texto `AAAAMM` en los servicios mensuales y `AAAANT` en el trimestral, donde `T` es el número de trimestre. La especificación no da un ejemplo del formato trimestral, así que se confirma con el token. La carga convierte el período a la fecha de su primer día.
- El servicio `mercado_trabajo_eph` no tiene columna `valor`, y la desocupación está en la columna `tasa_de_desocupacion`, con una fila por área geográfica. En los otros 3 servicios, la columna `valor` admite un número o un nulo. Los 4 servicios traen una columna `observaciones` con notas sobre el dato.

Las pruebas de la carga verifican que cada servicio traiga las columnas esperadas, para detectar un cambio de estructura de la beta antes de publicar.

### datos.gob.ar, API de Series de Tiempo, como respaldo

El pedido es `GET https://apis.datos.gob.ar/series/api/series/?ids=<identificador>&format=json`. El parámetro `limit` fija cuántos datos devuelve la respuesta, `sort` fija el orden por fecha y `start_date` descarta los datos anteriores a una fecha. La dirección sin la barra final (`/series/api/series?...`) responde con una redirección 301 hacia la dirección con barra, por eso la carga usa directamente la dirección con barra.

La carga lee solo los campos `data` y `meta` de la respuesta.

- `data` es una lista de pares `[fecha, valor]`. La fecha viene como texto `AAAA-MM-DD` y corresponde al primer día del período. El IPC de agosto de 2026 llega con fecha `2026-08-01`, y el segundo trimestre de 2026 llega con fecha `2026-04-01`.
- `meta` es una lista. Su primer elemento trae la frecuencia (`month`, `quarter`). Su segundo elemento trae la descripción y la unidad de la serie, el título del conjunto de datos y el organismo que produce el dato.

La desocupación llega como fracción aunque la descripción en `meta` dice "En porcentaje". El valor del segundo trimestre de 2026 es `0.079`, que equivale a 7,9 %. La carga guarda el valor tal como llega y el sitio lo convierte a porcentaje al mostrarlo.

### API de estadísticas del BCRA, versión 4.0

El pedido es `GET https://api.bcra.gob.ar/estadisticas/v4.0/Monetarias/<variable>`. Los parámetros `desde` y `hasta` limitan el rango de fechas, `limit` fija cuántos datos devuelve la respuesta y `offset` indica cuántos datos saltear desde el comienzo. Sin parámetros, la API devuelve los 1.000 datos más recientes, ordenados del más nuevo al más viejo. Las reservas tenían 7.590 datos el 02/11/2026, así que la carga trae la historia completa con varios pedidos, sumando 1.000 al valor de `offset` en cada uno.

La respuesta trae el total de datos disponibles en `metadata.resultset.count` y la lista de datos en `results[0].detalle`, donde cada dato es un objeto `{"fecha": "AAAA-MM-DD", "valor": número}`. El pedido `GET .../Monetarias` sin variable devuelve el catálogo del BCRA, que informa para cada variable su unidad (`unidadExpresion`), su periodicidad y la fecha de su último dato (`ultFechaInformada`).

### argentinadatos.com

El pedido es `GET https://api.argentinadatos.com/v1/cotizaciones/dolares/<casa>`. La carga no usa parámetros para acotar este pedido, y la respuesta trae la historia completa de la casa como una lista de objetos `{"casa", "compra", "venta", "fecha"}`, ordenada de la fecha más vieja a la más nueva. El 02/11/2026 la lista del dólar oficial tenía 5.783 elementos, desde el 03/01/2011, y las cuatro respuestas pesaban entre 288 KB y 543 KB.

La lista incluye sábados y domingos. En los cinco días grabados, del jueves 29/10 al lunes 02/11/2026, los valores del sábado 31/10 se repiten el domingo 01/11 y el lunes 02/11 en las cuatro casas. En las casas `bolsa` y `contadoconliqui` el valor del sábado 31/10 difiere del valor del viernes 30/10. La carga no puede tratar cada fila como un dato nuevo, porque una parte de las filas repite el último valor conocido.

## Decisiones tomadas en este documento

1. La inflación usa el IPC nacional y no el IPC del Gran Buenos Aires que usa la versión 1 del sitio, porque el sitio informa datos del país.
2. La actividad usa el EMAE desestacionalizado, que permite comparar un mes con el anterior sin el efecto de la estacionalidad.
3. Los salarios usan el índice de salarios del INDEC. La serie del RIPTE (`158.1_REPTE_0_0_5`) devolvió una lista de datos vacía el 02/11/2026, aunque su metadato declara datos hasta julio de 2026.
4. La carga guarda la compra y la venta de cada cotización del dólar, y el sitio muestra la venta. La venta es el precio que paga una persona que compra dólares.
5. Las 4 series del INDEC toman la API del INDEC como fuente principal, porque es la fuente primaria, y datos.gob.ar queda como respaldo mientras esa API siga en beta. El acta nombra a datos.gob.ar como origen, y la carga lo sigue usando como respaldo hasta que el INDEC declare estable su API, momento en que se vuelve a evaluar.

## Pendientes

1. El BCRA no publica la variable `160` desde el 10/07/2025, y el pedido con `desde=2025-07-11` devuelve una lista vacía. El acta pide mostrar esta tasa en la página principal, así que queda por elegir un reemplazo o definir cómo se muestra una serie cerrada. Las variables con datos al 30/10/2026 que pueden reemplazarla son la tasa BADLAR de bancos privados (variable `7`, con datos desde 1999), la tasa TAMAR de bancos privados (variable `44`) y la tasa de pases entre terceros a 1 día (variable `150`).
2. Falta crear la cuenta y el token de la API del INDEC, así que la API todavía no se probó con datos reales. Con el token se graban las respuestas reales y se confirman los valores exactos de los filtros de cada serie (región, nivel, tipo de indicador y área geográfica), que la especificación no enumera. También se confirman el formato del período trimestral, si `tasa_de_desocupacion` llega como porcentaje o como fracción, y en qué columna llegan los signos convencionales de la API, como `*` para un dato provisorio, porque `valor` solo admite un número o un nulo.
3. La descripción del servicio `ipc_nacional` indica datos desde diciembre de 2016. La calculadora por inflación, que es uno de los entregables del acta, queda acotada a los meses desde diciembre de 2016, salvo que se agregue otra serie para los años anteriores.
4. El 02/11/2026 el último IPC disponible en datos.gob.ar correspondía a agosto de 2026. Falta comparar agosto de 2026 con el calendario de publicaciones del INDEC, para saber cuántos días después de su publicación por el INDEC aparece un dato en datos.gob.ar, que es lo que se demora el sitio cuando la carga usa el respaldo. Uno de los indicadores del acta mide cuántas horas pasan entre la publicación de un dato en el origen y su aparición en el sitio.
5. Falta definir cómo distingue la carga un valor nuevo de argentinadatos.com de una fila que repite el último valor conocido, y si la fecha de cada fila corresponde al día de la operación o al día de la publicación.
6. El 02/11/2026 la casa `oficial` tenía compra 1.510 y venta 1.560, sin cambios en los cinco días grabados. Falta confirmar en la documentación de argentinadatos.com qué cotización publica con ese nombre.
7. Falta determinar si la licencia de argentinadatos.com permite usar sus datos en un sitio comercial. La respuesta va en la propuesta técnica, que es la segunda entrega del trabajo final y define lenguaje, arquitectura y base de datos.
