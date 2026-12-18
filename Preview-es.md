# FJConcilIA 5.0 Preview 4 · Windows x64

1. Guarda una copia de seguridad antes de actualizar. Usa datos ficticios. La versión interna 5.0.3 actualiza las vistas previas anteriores y convive con 4.1.2.
2. Descarga un solo paquete desde [Descargas](https://flackbull.github.io/FJConcilIA-Descargas/). Verifica su SHA-256. Los paquetes no tienen firma digital. Si Windows bloquea la ejecución, mantén las protecciones.
3. Elige español o inglés en el EXE o MSI. Para uso portátil, extrae todo el ZIP en una carpeta privada nueva y abre FJConcilIA.exe.
4. Crea un usuario local y selecciona empresa, cuenta y período. Importa el Mayor y las cartolas del Banco en CLP. Comprueba fechas, columnas y signos antes de conciliar.
5. Ajusta la tolerancia de días. Los documentos coincidentes pueden cruzarse hasta con diez días de diferencia. Los duplicados se ordenan por similitud y, en empate, por fila. Las agrupaciones buscan de dos a cinco movimientos en ambos sentidos dentro de dos días.
6. Revisa los grupos, especialmente los empates, los pendientes y las cuentas propuestas antes de registrar ajustes. Exporta el informe y guarda un respaldo independiente. Un informe no permite restaurar el perfil.
7. Cierra la aplicación y desinstala desde Configuración → Aplicaciones de Windows. El perfil instalado se conserva. Para la edición portátil, respalda Datos antes de eliminar la carpeta.

[Seguridad y privacidad](SECURITY.md)

## Importación en Preview 4

Excel y CSV ahora descartan las filas de saldo, subtotal, total y resumen antes de validar fecha y monto. Por ejemplo, se omite SALDO ANTERIOR ACUMULADO en la fila 6. También se omiten las filas sin fecha con importes vacíos o en cero.

**Antes de conciliar**, compara el número de movimientos y los importes con los originales. El filtro se aplica a la glosa completa y puede excluir pagos reales como «PAGO TOTAL FACTURA». Si ocurre, usa una copia del archivo para precisar la glosa sin la palabra reservada y conserva el original.

## Sesión y configuración

- En el inicio de sesión, **Recordar contraseña** guarda el acceso protegido por el perfil de Windows al autenticarte. Cualquier persona con acceso a esa sesión de Windows podría entrar. Para retirarla, desmarca la casilla e inicia sesión correctamente. El bloqueo por inactividad exige escribir la contraseña.
- **Otra ventana** abre una vista vacía para iniciar otra conciliación. Las ventanas comparten la cuenta y su historial. Cerrar sesión afecta a todas.
- En **Configuración** puedes cambiar la contraseña o elegir **Automático**, **Día** o **Noche**. Automático sigue el tema de Windows. **Borrar datos** conserva las opciones de eliminación y el registro de actividad.
