# Descuentos y Comisiones V5 | Venejugos 2015

Dashboard autónomo, independiente de NEXUS, con carga local de Excel en sus formatos originales, consolidación, detalle de facturas y sincronización con GitHub. Todos los archivos se entregan en la raíz del ZIP. **Contiene datos comerciales reales; no compartir ni subir a un repositorio o sitio público.**

## Inicio rápido

1. Descomprimir todo en una misma carpeta. Abrir `index.html` con Chrome o Edge actualizado. No se requiere Python, servidor, ni conexión a internet para ver la instantánea inicial o consolidar Excel. Si la política del navegador bloquea archivos locales, servir la carpeta en un servidor HTTP interno (por ejemplo `python -m http.server 8000 --bind 127.0.0.1`) y abrir `http://127.0.0.1:8000/`.
2. En **Facturas**, seleccionar vendedor, cliente, coordinación, unidad de negocio, origen, fecha desde/hasta o número de factura. Pulsar el número para expandir la factura completa, incluso si hay productos de otras líneas. Los gráficos se recalculan con los segmentadores y los encabezados de las tablas principales permiten ordenar ascendente/descendente. Los importes del listado y las tarjetas corresponden a los renglones filtrados; el detalle muestra la factura completa y todas las notas asociadas del corte. Exportar el listado filtrado o la factura completa y sus notas a CSV.
3. En **Carga de datos**, seleccionar los seis reportes (individualmente o juntos), incluido IMPRESION NOTAS DE CREDITO (1).xlsx (o el formato anterior DEVOLUCIONES.xlsx), pulsar **Validar y consolidar archivos** y revisar el resumen y Auditoría. El JSON se genera en el navegador, sin transmitir los Excel. Se puede descargar o enviar a GitHub directamente desde la memoria. Los cinco reportes requeridos reemplazan sus respectivas fuentes. Si no se selecciona un reporte de notas de crédito/devoluciones, se conservan los movimientos y detalles de esa fuente de la última instantánea cargada. No acumula ventas de cortes anteriores. El historial visible es de la sesión actual.
4. El lector local acepta XLSX sin cifrar y XLS BIFF5/8 con los tipos de celdas habituales de estos reportes; se probó con los seis archivos originales y los formatos actualizados, incluido parcial.xls de Módulo B. Los libros con cambios de estructura, protección, macros que deban ejecutarse o formatos no soportados requieren adaptación. Se lee la primera hoja, con encabezados verificados en sus posiciones actuales. No se ejecutan macros ni fórmulas de los archivos.

## Formatos de carga y actualización de noviembre de 2026

| Archivo recibido | Fuente identificada por encabezados |
| --- | --- |
| `ventas.xlsx` | Ventas Mobilvendor (24.019 VT; 691 renglones NC) |
| `parcial.xls` | Módulo B (6.006 ventas y 171 devoluciones) |
| `final.xlsx` | Devoluciones totales (76 movimientos) |
| `LISTA DE PRECIOS DETALLISTA(1).xlsx` | Lista detallista |
| `LISTA DE PRECIOS MAYORISTA(1).xlsx` | Lista mayorista |
| `IMPRESION NOTAS DE CREDITO (1).xlsx` | 718 renglones, 488 notas: 474 completas cruzadas con NC y 14 anuladas excluidas |

No hay que renombrar los archivos. La carga múltiple identifica la fuente mediante la estructura de sus encabezados y valida que no existan dos archivos para el mismo espacio. Los nombres anteriores también son admitidos si mantienen la estructura. Los dos archivos de precios nuevos son idénticos a los originales.

La vista inicial está filtrada al mes de noviembre de 2026. Se reemplazaron las 134 notas de diciembre conservadas anteriormente; los seis reportes corresponden al nuevo corte, con movimientos del 2 al 30 de noviembre. La impresión de notas cubre del 1 al 30 de noviembre según el encabezado. La fecha de factura original se conserva, incluso cuando es de un mes anterior (132 notas). Los importes se recuperan de PrecioTotal de las NC en ventas.xlsx, antes de IVA, cruzando código de nota, número de control y fecha; cuando la factura original está en el corte, también se verifica el cliente, fecha y control. Los 691 renglones NC se contabilizan una sola vez. No hay solapamiento identificado entre las nuevas notas parciales y el reporte de totales. No usar como cierre contable definitivo.

**Resultados de noviembre:** 30.746 movimientos, 30.025 renglones de ventas, 6.042 facturas. Devoluciones totales USD 29.953,308; parciales Módulo B USD 6.028,71; nuevas parciales Mobilvendor USD 11.976,0274 (334 notas). Pronto pago USD 401,645 (72 notas); otras financieras USD 2.409,89 (68 notas). Las 14 notas anuladas no se incluyen en importes; son distintas de las 76 devoluciones totales registradas en final.xlsx, que mantienen la regla anterior.

**Cantidad y monto:** 412 notas coinciden en cantidad de venta, 50 coinciden en cantidad de inventario y 12 presentan ítems en impresión que no aparecen en NC. Se conserva el detalle impreso (sin monto asignado a esos ítems) y se muestra la incidencia en Auditoría y en la factura cuando está vinculada. El pronto pago se reconoce por código o comentario (incluido PRONTOPAGO sin espacio); 2% es la política teórica, sin sustituir el importe real registrado. Dos notas con comentario del 8% se marcan para revisión. No se asigna el 2% teórico a facturas de meses previos no disponibles. Las devoluciones totales sin factura original siguen sin período verificado.

## Sincronización GitHub (repositorio privado)

- Subir los archivos de este ZIP a la raíz del repositorio privado `Venejugosserver/descuentos-y-comisiones`, rama `main` (configurables). No subir los Excel fuente ni tokens. Para alojamiento, usar un sitio de acceso privado/autenticado: que un repositorio sea privado **no garantiza** que GitHub Pages sea privado. No desplegar este ZIP en Pages público. Si el repositorio actualmente es público, convertirlo a privado antes de subir estos datos.
- Abrir la pestaña **GitHub**. Configurar propietario, nombre, rama y ruta del JSON. Introducir un token fine-grained limitado a ese repositorio con `Contents: Read and write`; se conserva únicamente durante la sesión y nunca se incorpora al JSON. Crear token en https://github.com/settings/personal-access-tokens/new.
- Probar conexión, elegir el JSON generado o un archivo JSON alternativo, comprobar la vista previa y pulsar **Actualizar GitHub**. Se exige confirmación y se bloquea escritura en repositorios públicos. La API obtiene el SHA vigente antes de reemplazar el archivo y vuelve a leerlo después del commit. Conflictos o permisos insuficientes se muestran como errores.
- Se actualiza solamente `consolidado.json` (o la ruta elegida). El sitio HTTP carga `consolidado.json` al abrir sin caché; `embedded.js` es una copia inicial para uso sin servidor. Si el despliegue tarda, leer desde GitHub con el token, o descargar el JSON reciente y cargarlo manualmente. No se sincronizan automáticamente las copias locales desconectadas.
- El flujo se probó con respuestas simuladas de GitHub, incluyendo validación de rama, SHA, contenido Base64 UTF-8, confirmación, lectura posterior, token no incluido en el JSON y bloqueo de repositorio público. **No se usó un token real ni se escribió en GitHub.**

## Reglas y conciliación

- Mobilvendor: VT para facturas; precio bruto = cantidad × precio unitario; descuento = bruto menos precio total de origen, antes de IVA. NC solo aporta el detalle de las notas vinculadas. Módulo B: `precio_dolar` para bruto y `total_venta_dolar` para neto/devoluciones; no utilizar `precio` en bolívares como USD. El neto se toma de la fuente; pequeños redondeos de precios pueden hacer que bruto menos descuento no negativo difiera del neto registrado (USD 0,0609 acumulados en este corte). El 100% se mantiene como descuento comercial. Se incluyen 88 movimientos con `desactivar=1`, cuyo significado comercial no fue confirmado; no se excluyen sin autorización.
- Lista detallista: precio × factor del archivo, encabezados de páginas descartados. Mayorista: SKU, unidad y vigencia. Se muestran ambas referencias cuando son inequívocas. Yeison Umbria y Keiber Betancourt se segmentan aparte, con precio facturado como referencia principal. La lista detallista corresponde a un corte, no a un histórico verificado. Módulo B no informa lista de precios y conserva sus unidades de negocio originales.
- Devoluciones: se enlazan por número de factura y cliente, con control de factura como alternativa única para MV. El total prevalece sobre la devolución parcial de la misma factura cuando se procesan reportes nuevos juntos. La impresión de notas se cruza por código y control con NC; las cantidades de venta y de inventario no se suman entre sí. Las notas conservadas se mantienen sin modificar sus importes, fechas ni productos; cualquier coincidencia con una devolución total nueva queda en Auditoría. Las 76 del archivo de totales se clasifican como devoluciones completas, incluso con comentarios de anulación. Notas no completas quedan en Auditoría, no en importes consolidados. Si no hay factura original, se conserva la nota y su período como sin verificar, salvo cuando Módulo B o la impresión de notas suministren la fecha original. La atribución del vendedor sin factura localizada usa el vendedor de NC si está disponible; en otras fuentes, el usuario informado es provisional.
- Se muestran notas financieras y pronto pago por separado. Pronto pago: 2% teórico sobre neto facturado cuando la factura está disponible, conservando el subtotal realmente registrado en la fuente monetaria. No se prueba fecha efectiva de pago ni se inventa una diferencia. Notas no conciliadas quedan en Auditoría.
- Cuando faltan detalles de devolución o la distribución por SKU/unidad es ambigua, no se inventan cantidades ni montos por renglón. Las notas con varias líneas no se prorratean; aparecen como Varias líneas. El saldo tras notas es un cálculo comercial del corte, no cartera ni saldo contable definitivo.
- Los posibles duplicados exactos de venta se marcan sin borrarlos (no hay identificador de renglón suficiente para decidir si son repetidos legítimos). No se hallaron coincidencias exactas documento/cliente entre los dos módulos en este corte; esto no demuestra que no exista solapamiento por otros identificadores. No se calcula comisión salarial sin fórmula autorizada.

## BCV

Se conserva `bcv.json`, tasa manual y script/workflow de V4. `bcv.yml` se incluye suelto por requerimiento de entrega. Para que GitHub Actions lo reconozca, moverlo a `.github/workflows/bcv.yml` desde el repositorio privado (única excepción a la estructura plana). Para ejecutarlo manualmente, instalar `pip install -r requirements.txt` y correr `python bcv.py`. Si falla la consulta se conserva la última tasa; no se ha verificado la fuente oficial en vivo. La tasa manual o última tasa mostrada es una conversión de referencia, no un histórico por factura. No se inventó tasa BCV.

## Archivos

`index.html`, `estilos.css`, `dashboard.js`, `excel.js`, `consolidacion.js`, `consolidado.json`, `embedded.js`, `bcv.json`, `bcv.py`, `bcv.yml`, `requirements.txt`, `.gitignore`, `README.md`, `VERIFICACION.txt`.


## V5 optimizada para GitHub

- Los archivos `consolidado.json` y `embedded.js` contienen el mismo informe, comprimido sin pérdida con gzip y codificado en base64 (formato `venejugos-report-gzip-v1`). Se mantienen los nombres para conservar la configuración.
- Se requiere un navegador moderno con `DecompressionStream` (Chrome/Edge/Firefox actuales). El dashboard descomprime los datos automáticamente y sigue admitiendo JSON sin comprimir. En HTTP primero lee `consolidado.json`; solo descarga la copia `embedded.js` si falla la lectura. Al abrir `index.html` localmente usa la copia incluida.
- Las futuras consolidaciones generan JSON comprimido automáticamente cuando el navegador admite `CompressionStream`. Un JSON manual antiguo se puede importar y comprimir al actualizar GitHub.
- Subir todos los archivos de esta versión juntos la primera vez, ya que el código anterior no entiende el nuevo formato. Después solo actualizar `consolidado.json` desde el panel GitHub. Para actualizar también la copia de apertura local, se requiere regenerar `embedded.js` con el mismo informe.
- No subir los Excel originales; no se requieren para visualizar los datos consolidados. No publicar datos comerciales en repositorios o sitios públicos.
