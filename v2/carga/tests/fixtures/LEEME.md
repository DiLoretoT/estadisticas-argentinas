# Respuestas grabadas de los orígenes

Respuestas reales de datos.gob.ar, la API del BCRA y argentinadatos.com, descargadas el 02/11/2026. La API del INDEC todavía no tiene respuestas grabadas, porque exige un token que aún no existe. Las pruebas de la carga leen estos archivos en lugar de llamar a las APIs, así que dan el mismo resultado sin conexión. El contrato de cada origen está en `v2/docs/origenes.md`.

| Archivo | Pedido |
|---|---|
| `datos_gob_ar/ipc.json` | `https://apis.datos.gob.ar/series/api/series/?ids=148.3_INIVELNAL_DICI_M_26&limit=5&sort=desc&format=json` |
| `datos_gob_ar/emae.json` | `https://apis.datos.gob.ar/series/api/series/?ids=143.3_NO_PR_2004_A_31&limit=5&sort=desc&format=json` |
| `datos_gob_ar/desocupacion.json` | `https://apis.datos.gob.ar/series/api/series/?ids=42.3_EPH_PUNTUATAL_0_M_30&limit=5&sort=desc&format=json` |
| `datos_gob_ar/salarios.json` | `https://apis.datos.gob.ar/series/api/series/?ids=149.1_TL_INDIIOS_OCTU_0_21&limit=5&sort=desc&format=json` |
| `bcra/reservas.json` | `https://api.bcra.gob.ar/estadisticas/v4.0/Monetarias/1?limit=5` |
| `bcra/tasa_politica_monetaria.json` | `https://api.bcra.gob.ar/estadisticas/v4.0/Monetarias/160?limit=5` |
| `argentinadatos/dolar_<casa>.json` | `https://api.argentinadatos.com/v1/cotizaciones/dolares/<casa>`, recortada a los últimos 5 elementos |

Los archivos de datos.gob.ar y del BCRA son la respuesta sin cambios. Los de argentinadatos.com son la lista original recortada a los últimos 5 elementos, porque la API devuelve la historia completa de cada tipo de cotización. Las cuatro respuestas completas pesaban entre 288 KB y 543 KB el 02/11/2026.
