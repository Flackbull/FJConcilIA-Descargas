# FJConcilIA 5.1 RC1 · Windows x64

1. Guarda una copia de seguridad antes de actualizar. Usa datos ficticios. La versión interna 5.1.0 actualiza las vistas previas anteriores y convive con 4.1.2.
2. Descarga un solo paquete desde [Descargas](https://flackbull.github.io/FJConcilIA-Descargas/). Verifica su SHA-256. Los paquetes no tienen firma digital. Si Windows bloquea la ejecución, mantén las protecciones.
3. Elige español o inglés en el EXE o MSI. Para uso portátil, extrae todo el ZIP en una carpeta privada nueva y abre FJConcilIA.exe.
4. Crea un usuario local y selecciona empresa, cuenta y período. Importa el Mayor y las cartolas del Banco en CLP. Comprueba fechas, columnas y signos antes de conciliar.
5. Ajusta la tolerancia de días. Los documentos coincidentes pueden cruzarse hasta con diez días de diferencia. Los duplicados se ordenan por similitud y, en empate, por fila. Las agrupaciones buscan de dos a cinco movimientos en ambos sentidos dentro de dos días.
6. Revisa los grupos, especialmente los empates, los pendientes y las cuentas propuestas antes de registrar ajustes. Exporta el informe y guarda un respaldo independiente. Un informe no permite restaurar el perfil.
7. Cierra la aplicación y desinstala desde Configuración → Aplicaciones de Windows. El perfil instalado se conserva. Para la edición portátil, respalda Datos antes de eliminar la carpeta.

[Seguridad y privacidad](SECURITY.md)

## Controles de auditoría en 5.1 RC1

- Al detectar columnas, el importador prioriza Folio, Docto. o Documento y reconoce Referencia u Operación. Solo usa Comprobante si no existe ninguno de esos identificadores. Verifica la selección antes de importar.
- Para agrupar de dos a cinco movimientos, cada parte debe estar a un máximo de dos días del movimiento objetivo y compartir al menos una palabra significativa con su glosa. La suma debe ser exacta y los signos deben coincidir. La tolerancia general de ±15 días no amplía este límite. Las palabras genéricas o las cifras por sí solas no bastan.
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
