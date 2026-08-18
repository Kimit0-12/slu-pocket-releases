<p align="center">
  <img src="./assets/banner.svg" alt="SLU Pocket Student — herramientas offline para estudiantes" width="100%">
</p>

<p align="center">
  <strong>Todo el campus, en una aplicación local para Windows.</strong><br>
  Perfil Student · funcionamiento offline · sin descargas administrativas.
</p>

<p align="center">
  <a href="https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SLU-Pocket-2.3-Student-Setup.exe"><img src="https://img.shields.io/badge/DESCARGAR-INSTALADOR-f78a1d?style=for-the-badge&logo=windows&logoColor=white" alt="Descargar instalador"></a>
  <a href="https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SLU-Pocket-2.3-Student-Portable.exe"><img src="https://img.shields.io/badge/DESCARGAR-PORTABLE-174f70?style=for-the-badge&logo=windows&logoColor=white" alt="Descargar portable"></a>
</p>

<p align="center">
  <a href="https://github.com/Kimit0-12/slu-pocket-releases/releases/tag/v2.3.0-student"><img src="https://img.shields.io/badge/VERSIÓN-v2.3.0_Student-3158b7?style=flat-square" alt="Versión 2.3.0 Student"></a>
  <img src="https://img.shields.io/badge/Windows-x64-174f70?style=flat-square&logo=windows&logoColor=white" alt="Windows x64">
  <img src="https://img.shields.io/badge/Modo-offline-789844?style=flat-square" alt="Modo offline">
</p>

<br>

## Elige tu descarga

| Paquete | Cuándo elegirlo | Descarga |
| --- | --- | --- |
| **Setup** | Instalación normal y acceso desde Windows | [SLU Pocket Student Setup](https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SLU-Pocket-2.3-Student-Setup.exe) |
| **Portable** | Ejecutar directamente sin instalar | [SLU Pocket Student Portable](https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SLU-Pocket-2.3-Student-Portable.exe) |
| **SHA256SUMS** | Comprobar que los archivos están intactos | [Checksums oficiales](https://github.com/Kimit0-12/slu-pocket-releases/releases/download/v2.3.0-student/SHA256SUMS.txt) |

Consulta también las [notas completas de la versión](https://github.com/Kimit0-12/slu-pocket-releases/releases/tag/v2.3.0-student).

## Dentro de Student

| 🗺️ Campus | 📅 Vida diaria | 🎮 Un poco de Canutín |
| --- | --- | --- |
| Mapas, edificios y departamentos públicos. | Calendario, información y datos locales. | Canutín, minijuegos y pequeños descansos. |
| **💻 Windows x64** | **📴 Offline** | **🎓 Perfil Student** |
| Instalador y versión portable. | Funciona sin depender de servicios externos. | La instalación pública comienza siempre en Student. |

## Cómo funciona el acceso Staff

El instalador público **no concede acceso Staff** ni descarga herramientas administrativas.

```mermaid
flowchart LR
    A["Código de solicitud del dispositivo"] --> B["Revisión del administrador"]
    B --> C["Invitación firmada"]
    C --> D["Validación local"]
    D --> E["Acceso Staff en ese equipo"]
```

## Límite de seguridad

| Se distribuye públicamente | Permanece privado |
| --- | --- |
| Aplicación Student, Setup, Portable y checksums | Herramienta de creación de invitaciones |
| Clave pública para validar invitaciones | Clave privada de firma |
| Paquete Staff cifrado e inutilizable sin autorización | Flujo administrativo y material de emisión |

El instalador no obtiene claves, herramientas administrativas ni datos adicionales. Cada invitación está firmada, vinculada al dispositivo solicitado y validada localmente.

## Verificar una descarga

```powershell
Get-FileHash .\SLU-Pocket-2.3-Student-Setup.exe -Algorithm SHA256
```

Compara el resultado con `SHA256SUMS.txt`.

> [!NOTE]
> La aplicación todavía no dispone de firma comercial de Microsoft. SmartScreen puede mostrar una advertencia al abrirla por primera vez.
