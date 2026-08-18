<p align="center">
  <img src="./assets/banner.svg" alt="SLU Pocket Student — herramientas offline para estudiantes" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Kimit0-12/slu-pocket-releases/releases/tag/v2.3.0-student"><img src="https://img.shields.io/badge/ÚLTIMA_VERSIÓN-v2.3.0_Student-f47c20?style=for-the-badge&logo=windows&logoColor=white" alt="Última versión v2.3.0 Student"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-x64-174f70?style=flat-square&logo=windows&logoColor=white" alt="Windows x64">
  <img src="https://img.shields.io/badge/Modo-offline-31d5c5?style=flat-square" alt="Modo offline">
  <img src="https://img.shields.io/badge/Perfil-Student-f47c20?style=flat-square" alt="Perfil Student">
</p>

Distribución oficial para Windows de **SLU Pocket Student**. Una experiencia local y sin dependencias externas para consultar herramientas del campus desde un único sitio.

## Descargar

| Opción | Recomendada para | Enlace |
| --- | --- | --- |
| **Instalador** | La mayoría de usuarios | [Descargar Setup](https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SLU-Pocket-2.3-Student-Setup.exe) |
| **Portable** | Usar la app sin instalar | [Descargar Portable](https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SLU-Pocket-2.3-Student-Portable.exe) |
| **Checksums** | Verificar la integridad | [Descargar SHA256SUMS.txt](https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SHA256SUMS.txt) |

También puedes consultar las [notas completas de la versión](https://github.com/Kimit0-12/slu-pocket-releases/releases/tag/v2.3.0-student).

## Qué incluye Student

- Mapas, edificios y departamentos públicos
- Calendario y datos locales
- Canutín y minijuegos
- Funcionamiento completamente offline
- Paquete autónomo para Windows x64

## Acceso Staff

El instalador público **no concede acceso Staff** ni descarga herramientas administrativas.

1. El dispositivo autorizado genera un código de solicitud.
2. El usuario envía ese código directamente al administrador de SLU Pocket.
3. El administrador devuelve una invitación firmada y vinculada a ese equipo.
4. La aplicación valida la invitación localmente antes de habilitar el acceso.

## Límite de seguridad

| Público | Se mantiene privado |
| --- | --- |
| Aplicación Student, instalador, portable y checksums | Herramienta de creación de invitaciones |
| Clave pública necesaria para verificar invitaciones | Clave privada de firma |
| Paquete Staff cifrado e inutilizable sin autorización | Flujo administrativo y material de emisión |

El instalador no descarga claves, herramientas administrativas ni datos adicionales. Cada invitación se valida mediante criptografía de clave pública y queda vinculada al dispositivo solicitado.

## Verificar una descarga

En PowerShell:

```powershell
Get-FileHash .\SLU-Pocket-2.3-Student-Setup.exe -Algorithm SHA256
```

Compara el resultado con `SHA256SUMS.txt`.

> **Aviso de Windows:** la aplicación todavía no dispone de firma comercial de Microsoft. SmartScreen puede mostrar una advertencia al abrirla por primera vez.
