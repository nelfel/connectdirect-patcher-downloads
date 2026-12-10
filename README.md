# ConnectDirect Patcher

Descarga únicamente **ConnectDirectPatcher.exe** desde [Releases](../../releases).
No necesitas descargar los ZIP de código fuente, scripts, Rust ni otros archivos adjuntos.

## Uso

1. Abre el EXE con doble clic en Windows de 64 bits (Windows 10/11 o Windows Server 2019/2022).
2. En el primer uso crea tu contraseña local; cada usuario de Windows configura la suya.
3. Introduce los servidores y ejecuta el precheck integrado.
4. Selecciona los instaladores IBM aprobados y revisa el plan antes de iniciar.

Requiere Windows PowerShell 5.1, acceso WinRM/Kerberos y permisos administrativos en los destinos.
Los instaladores IBM se seleccionan por separado y no se incluyen en esta descarga.
El programa crea su configuración local y reportes automáticamente.

Versión inicial para piloto no productivo. Incluye avance por servidor, respaldo verificado,
restauración del estado de servicios y comparación de versión/iFix. No se ha completado
un parchado real de validación ni la revisión visual automatizada. No hay reinicio ni rollback automáticos.

La contraseña es un bloqueo local de la interfaz; no sustituye la autorización de Windows.
El EXE no tiene firma digital. Este repositorio distribuye binarios; no incluye datos de servidores,
contraseñas, instaladores de IBM ni reportes operativos.
