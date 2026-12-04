# Marla Center — Connected Demo

Prototipo de control horario. Google Apps Script sirve el frontend y ejecuta el backend. Google Sheets almacena los registros. Solo para pruebas con datos ficticios.

## Instalación
1. Abrir la hoja DEMO existente y elegir Extensiones > Apps Script.
2. Copiar Code.gs al editor y crear un archivo HTML llamado Index con el contenido de Index.html.
3. En configuración del proyecto, mostrar appsscript.json y copiar el manifiesto.
4. Añadir las propiedades privadas del script SHEET_ID, ADMIN_PASSWORD, MC01_PASSWORD y MC02_PASSWORD. Los valores se entregan por separado; nunca introducirlos en GitHub.
5. Ejecutar setup_ desde el editor y conceder autorización. La función elimina las propiedades temporales de contraseña y guarda verificadores HMAC con un secreto privado.
6. Implementar como aplicación web, ejecutada como propietario, con acceso inicial restringido al propietario. Ampliar acceso únicamente tras configurar contraseñas fuertes y comprobar el control de acceso. La dirección /exec es la aplicación, no la vista HTML de GitHub.

## Pruebas de aceptación
- Autenticación de los tres perfiles; intentos fallidos; cierre de sesión.
- Verificar separación de datos entre dos empleados y prohibición de operaciones administrativas.
- Registrar entrada, pausa, regreso y salida; comprobar persistencia en Attendance.
- Asignar jornadas desde dirección; comparar minutos efectivos, previstos, diferencias y días trabajados.
- Probar jornadas nocturnas, cambios de hora, sesiones abiertas, solicitudes y exportación CSV.
- Confirmar que la hoja sigue privada.

## Límites
Demo sin geolocalización real, migración, nóminas, recuperación de contraseña, backups o garantías de disponibilidad. Las horas previstas son manuales; una diferencia no implica por sí sola horas extra o incumplimiento laboral. Los registros abiertos son provisionales. La aprobación de una solicitud de fichaje no modifica el registro original. La autenticación utiliza caché y no es apta para producción. No introducir información laboral real. No publicar credenciales, cuentas, identificadores privados ni exportaciones. El despliegue y las pruebas de integración deben completarse en Google Apps Script.
