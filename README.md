# SLU Pocket

Distribución oficial para Windows de **SLU Pocket Student**.

## Edición pública

La aplicación se instala y funciona como perfil Estudiante, completamente offline. Incluye mapas, edificios, departamentos públicos, calendario local, Canutín y minijuegos.

El acceso Staff no se entrega con el instalador. Un dispositivo autorizado debe generar una solicitud y enviarla directamente al administrador de SLU Pocket para recibir una invitación firmada y vinculada a ese equipo.

## Seguridad

- La herramienta de creación de invitaciones y la clave privada no forman parte de este repositorio.
- El instalador no descarga claves, herramientas administrativas ni datos adicionales.
- Las invitaciones se verifican con criptografía de clave pública y solo funcionan en el dispositivo solicitado.
- El paquete Staff incluido permanece cifrado y no puede abrirse sin una invitación válida y el PIN local.
- Cada release incluye `SHA256SUMS.txt` para verificar los ejecutables.

## Descargas

Abre **Releases** y descarga una de estas opciones:

- `SLU-Pocket-2.3-Student-Setup.exe`: instalación normal para Windows x64.
- `SLU-Pocket-2.3-Student-Portable.exe`: ejecución directa, sin instalación.

> La aplicación todavía no tiene firma comercial de Microsoft. Windows SmartScreen puede mostrar un aviso al abrirla por primera vez.
