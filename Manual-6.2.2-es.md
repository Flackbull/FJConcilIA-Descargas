# FJConcilIA 6.2.2 · Windows x64

El pie de página del PDF usa una letra más legible en todas las páginas, incluido el detalle de movimientos. La actualización conserva los cálculos y los formatos de Excel. Respalda tu perfil antes de actualizar.

El informe ejecutivo separa abonos, cargos y neto. Excel enlaza los subtotales de ambas hojas y el PDF mantiene la numeración hasta el detalle. Respalda tu perfil antes de actualizar. Los datos de identificación vacíos se muestran como «No especificado». Revisa las alertas aunque la diferencia sea cero.

## Cierre anterior y controles de importación

Elige la empresa, el banco y la cuenta. Para una institución fuera de la lista chilena selecciona **OTROS BANCOS** y escribe el nombre. Usa la misma identificación y moneda para continuar un período del mes anterior.

1. Carga el Mayor y la cartola. Revisa las columnas, especialmente N° Asiento y N° Oper. Las fechas de dos dígitos se interpretan entre 2000 y 2099.
2. El tercer espacio **Pendientes del cierre anterior** es opcional. El archivo manual reemplaza el arrastre automático. Usa Tipo, Documento, Fecha, Descripción y Monto con signo. Para el Mayor, indica Cheque en circulación con importe negativo o Depósito en tránsito con importe positivo.
3. El sistema bloquea una cartola con estructura de pendientes o con al menos 80 % de movimientos fuera de los meses del Mayor. Confirma los avisos de menos de cinco movimientos o de ausencia de ambos saldos solo después de revisar el archivo. Sin saldo inicial o final el control queda sin verificar.
4. Comprueba la apertura y los vínculos en Arrastre, especialmente si el banco usa otra referencia para un depósito. Revisa los ajustes de comisión, los duplicados y las fechas fuera de tolerancia. Los cheques anteriores aún abiertos figuran en el Anexo 1.


1. Respalda tu perfil antes de actualizar desde 6.0.1. Cierra todas las ventanas. Conserva la copia anterior para volver a esa versión.
2. Descarga un solo paquete desde [Descargas](https://flackbull.github.io/FJConcilIA-Descargas/). Verifica su SHA-256. Los paquetes no tienen firma digital. Si Windows bloquea la ejecución, mantén las protecciones.
3. Elige español o inglés en el EXE o MSI. Para uso portátil, extrae todo el ZIP en una carpeta privada nueva y abre FJConcilIA.exe.
4. Crea un usuario local y selecciona empresa, cuenta y período. Importa el Mayor y las cartolas del Banco en la misma moneda. Comprueba fechas, columnas y signos antes de conciliar.
5. Ajusta los días de tolerancia. Los documentos coincidentes admiten diez días y los cheques identificados por número no tienen límite de días. Revisa números reutilizados.
6. Revisa los grupos, especialmente los empates, los pendientes y las cuentas propuestas antes de registrar ajustes. Exporta el informe y guarda un respaldo independiente. Un informe no permite restaurar el perfil.
7. Cierra la aplicación y desinstala desde Configuración → Aplicaciones de Windows. El perfil instalado se conserva. Para la edición portátil, respalda Datos antes de eliminar la carpeta.

## Novedades de 6.1.0

- Las nuevas conciliaciones proponen ±3 días. La diferencia de monto debe ser inferior al 5 % por defecto. Configura cero para desactivar esta regla.
- Para aplicar las reglas a un período guardado, entra en **Editar**, elige los días, activa **Volver a calcular cruces automáticos** y guarda. Los vínculos manuales se conservan.
- En **Exportar Informe Ejecutivo**, elige **Cartola reconstruida en texto (.xlsx)**. Se calcula en orden de importación. Conserva la cartola original. Para reimportar el Excel sin cifrar, guárdalo en una ubicación privada.

[Seguridad y privacidad](SECURITY.md)

## Moneda e idioma del informe

- En **Configuración** elige la moneda predeterminada. En **Nueva conciliación** puedes cambiarla. La vista previa examina una muestra. La validación completa considera los archivos de ambos lados.
- Usa una sola moneda por conciliación. La aplicación no convierte divisas. Si un solo origen identifica la moneda, comprueba que los demás estén expresados en esa misma unidad. Cuando no existe una indicación inequívoca, la opción automática usa CLP. El símbolo $ por sí solo no identifica USD. Selecciona USD manualmente si corresponde.
- CLP se registra en pesos enteros. USD admite centavos, por ejemplo 1,234.56 o 1.234,56. Para evitar ambigüedades escribe 1234 o 1234,00 en lugar de 1.234. No combines monedas.
- Selecciona **Idioma del informe** al exportar. Elige el idioma de instalación, Español o English. En la edición portable se propone el idioma guardado de la aplicación. Las glosas y los nombres ingresados se conservan. Excel muestra los separadores según la configuración regional.
- Para volver a una versión anterior, restaura la copia previa. Los perfiles antiguos sin apertura requieren confirmación manual.

## Identificación bancaria y contable

En **Nueva conciliación** o **Editar**, elige una empresa del historial o escribe su nombre. Selecciona la cuenta frecuente si hay varias. Completa el banco, tipo y número de cuenta. El RUT es opcional y se comprueba su dígito verificador. Elige la cuenta del plan o escribe juntos el código y nombre ERP. Cada período mantiene sus datos. Las conciliaciones anteriores conservan la referencia histórica. Para añadir la nueva información, edita el período sin reemplazar los movimientos ni cambiar la tolerancia.

## Informe ejecutivo

1. Selecciona **Exportar Informe Ejecutivo (Excel / PDF)** y elige el formato. Excel contiene el resumen con fórmulas y el detalle filtrable. PDF se genera sin tener Excel instalado. Ambos incluyen todos los movimientos en el idioma seleccionado y separan visualmente el monto del asiento.
2. Comprueba los cierres y la diferencia A − B. Las copias duplicadas quedan fuera de las partidas en tránsito. El resumen muestra los reversos y los ajustes por diferencias. Revisa los cheques anteriores y el Anexo 4 antes de aprobar ajustes.
3. El número bancario queda oculto salvo los últimos cuatro dígitos de números largos. Para incluirlo completo, desactiva la opción en el período antes de exportar. Revisa por separado las glosas y demás textos libres, que podrían contener información sensible.
4. Activa la protección para crear un archivo .fjreport. Para obtener los archivos abiertos confirma la exportación sin cifrar. **Exportar** conserva el CSV técnico y los demás formatos.

## Primer uso de 6.1.0

1. Selecciona **Crear usuario**, escribe el nombre y repite la contraseña. Conserva la clave de recuperación en un lugar seguro. Tras el aviso de creación, vuelve a **Iniciar sesión**.
2. Arrastra el separador entre el Mayor y el Banco. Usa **A−** o **A+** en cada panel. En **Configuración** puedes desactivar **Mostrar ayudas al pasar el mouse** y administrar el plan de 291 cuentas. Antes de editar o eliminar cuentas, guarda un respaldo y revisa los asientos pendientes.
3. Importa CSV en UTF-8 o Windows-1252, con punto y coma o coma. Si la coma separa columnas, encierra los valores decimales entre comillas. En Excel también se admite **Detalle Transacción**. Se ignora la hora de fechas como 01-03-2027 09:15:00 o 2027-03-01T14:20:00.
4. En CLP, prefiere Debe/Haber o Abonos/Cargos cuando estén ambas columnas. En Haber y Cargos, 450.000 y (450.000) son salidas. En Monto ($), 890.000- equivale a −890.000 y $ 1.250.000 a un abono. Se admite ,00. Corrige en el origen las fracciones de peso que se indiquen en pantalla. El programa no redondea.
5. A más de dos días, el cruce individual por monto exige documento, RUT o palabra significativa coincidente. Revisa las coincidencias antes de aprobar ajustes, especialmente cuando varios clientes comparten nombres similares.

## Controles de auditoría en 6.1.0

- Ordena las cartolas desde la más antigua. Se toma la apertura del primer archivo por origen. Confirma los saldos en la cabecera. Si falta uno, se usa cero con advertencia.
- Las copias se conservan en los datos de origen. Los pares con diferencia generan solo el ajuste por la diferencia. Los empates y las búsquedas que exceden el límite de trabajo quedan para revisión.
- Al detectar columnas, el importador prioriza Folio, Docto. o Documento y reconoce Referencia u Operación. Solo usa Comprobante si no existe ninguno de esos identificadores. Verifica la selección antes de importar.
- Para agrupar dos o más movimientos, cada parte debe estar a un máximo de dos días del movimiento objetivo y compartir al menos una palabra significativa con su glosa. La suma debe ser exacta y los signos deben coincidir. La tolerancia general de ±15 días no amplía este límite. Las palabras genéricas o las cifras por sí solas no bastan.
- Actualizar no cambia los períodos guardados. Si se usó Comprobante en lugar de Docto., respalda la cuenta y prueba los originales en una conciliación nueva. Para revisar agrupaciones anteriores, comprueba primero los identificadores. Cambiar la tolerancia y guardar recalcula los cruces automáticos y conserva los manuales.

## Recuperar glosas bancarias

El importador asigna «Descripción Movimiento» a **Glosa** en Excel y CSV. Reconoce variantes con o sin tildes, espacios y mayúsculas al comparar encabezados de varias cartolas con el mismo orden de columnas. Conserva el texto original de los movimientos, incluidos acentos y ñ.

1. Respalda la cuenta y abre la conciliación guardada. En **Editar**, elige **Reimportar cartolas · Recuperar glosas vacías**.
2. Selecciona las cartolas originales sin cambiar sus nombres, hoja ni orden de filas. Verifica la columna **Glosa** y pulsa **Revisar glosas**.
3. Revisa el conteo y la muestra. Si coinciden con la cartola, pulsa **Completar glosas**. Puedes cancelar sin guardar.

Solo se completan glosas bancarias vacías que coincidan por archivo, fila, fecha, importe con signo e identificadores disponibles. Se conservan los cruces automáticos y manuales, los pendientes, los ajustes y las glosas existentes. Las filas ambiguas quedan sin cambios. **Reemplazar movimientos y cruces del período** es una acción distinta que sustituye la conciliación.

### Saldos y totales

Al importar Excel y CSV se conservan movimientos como «PAGO TOTAL FACTURA» y «Abono saldo anterior». Las etiquetas de resumen como «TOTAL GENERAL» y «SALDO ANTERIOR ACUMULADO» siguen fuera de la conciliación.

**Si usaste Preview 4**, guarda un respaldo y vuelve a importar los archivos originales en una conciliación nueva. La actualización no recupera automáticamente las filas omitidas. Compara los movimientos y los importes de cada lado con los originales antes de aprobar ajustes.

## Sesión y configuración

- En el inicio de sesión, **Recordar contraseña** guarda el acceso protegido por el perfil de Windows al autenticarte. Cualquier persona con acceso a esa sesión de Windows podría entrar. Para retirarla, desmarca la casilla e inicia sesión correctamente. El bloqueo por inactividad exige escribir la contraseña.
- **Otra ventana** abre una vista vacía para iniciar otra conciliación. Las ventanas comparten la cuenta y su historial. Cerrar sesión afecta a todas.
- En **Configuración** puedes cambiar la contraseña o elegir **Automático**, **Día** o **Noche**. Automático sigue el tema de Windows. **Borrar datos** conserva las opciones de eliminación y el registro de actividad.

## Auditoría en 6.1.1

- El porcentaje directo cuenta ambos movimientos de cada cruce uno a uno exacto, por fecha o cheque, sobre las filas transaccionales del Mayor y el Banco. Las aperturas se excluyen. Agrupaciones, manuales, neteos, diferencias, arrastres, duplicados y pendientes se presentan aparte.
- Verifica los nombres y formatos de origen en el PDF y el CSV técnico. El CSV conserva las once columnas iniciales y añade seis de auditoría. Las métricas se refieren al período completo.
- Revisa el mapeo del saldo corrido y selecciona monto con signo o entradas y salidas. Los cheques pendientes de cobro no generan asiento.
- Si instalaste una compilación de prueba con el mismo número 6.1.1, respalda el perfil y desinstala esa prueba antes de instalar la versión definitiva.

## Exportación en 6.1.2

- El CSV técnico conserva 17 columnas separadas por punto y coma. El porcentaje directo se muestra como 56,00% en español.
- La fuente incluye nombre, formato y hoja de Excel cuando está disponible. Los períodos guardados con versiones anteriores pueden carecer de ese dato.
- El Anexo 2 del PDF amplía la glosa. En el Anexo 4, Δ = |Banco| − |Mayor|. En un cargo, una magnitud bancaria menor produce una alerta negativa y un ajuste positivo al Mayor. No registres la alerta como un segundo ajuste.

## Informes PDF en 6.2.2

El informe ejecutivo y el PDF técnico muestran «FJConcilIA/N» en cada página. La numeración continúa del resumen a los anexos y al detalle. En las propiedades del PDF puedes consultar el título, el autor y el asunto. Para aplicar este formato a un período existente, abre la conciliación y vuelve a exportar el PDF. No necesitas recalcular los cruces.
