---
ontology: true
type: project-guide
domain: maintenance-tool
tags: [powershell, wpf, windows, mantenimiento, github-actions]
summary: Guía para agentes sobre Maintenance Tool (app de mantenimiento para Windows 10/11)
status: active
---

# CLAUDE.md: Maintenance Tool

## Qué es y para quién

Maintenance Tool es una aplicación de mantenimiento para equipos con Windows 10/11, pensada para personas que no son técnicas. Tiene interfaz gráfica (WPF) y un modo consola para usuarios avanzados. Hace limpieza de temporales y cachés, diagnóstico, reparación de Windows, gestión de programas de arranque y tareas programadas, entre otras cosas.

Versión actual: `$script:AppVersion` en `Maintenance.ps1` (línea 35). Hoy es 4.3.0.

No requiere instalar nada: usa Windows PowerShell 5.1 y WPF, que ya vienen con Windows. No hay compilación.

## Stack

- **PowerShell 5.1** (Windows PowerShell, no PowerShell 7). Sin módulos externos.
- **WPF** para la GUI (`PresentationFramework`, XAML embebido).
- **Lanzadores `.bat`** que piden permisos de administrador (`fltmc` y `Start-Process -Verb RunAs`).
- **GitHub Actions** para pruebas y releases.

## Mapa de carpetas

| Ruta | Contenido |
|------|-----------|
| `Maintenance.ps1` | **Motor.** Toda la lógica: pasos de mantenimiento, borrado seguro, registros, tareas programadas, arranque, uso de procesos, actualizaciones, desinstalación. Tiene el bloque `param(...)` de la consola. |
| `MaintenanceApp.ps1` | **Interfaz gráfica WPF.** Carga `Maintenance.ps1` con dot-sourcing (`. $script:Engine`) y ejecuta los pasos en runspaces. |
| `MaintenanceApp.bat` | Lanzador de la GUI. Eleva permisos y abre la app sin ventana de consola. |
| `MaintenanceScript.bat` | Lanzador de la consola. Eleva permisos y ejecuta `Maintenance.ps1` con los argumentos recibidos. |
| `tests/Test-Maintenance.ps1` | Pruebas del borrado seguro, cachés, arranque, tareas, registros, preferencias, espacio, procesos y desinstalación. Usan carpetas falsas en `%TEMP%`. |
| `.github/workflows/test.yml` | CI en `windows-latest`: sintaxis, pruebas unitarias, autoprueba de la GUI, simulación y ejecución real de pasos seguros. |
| `.github/workflows/release.yml` | Publica el Release cuando `test` pasa en `master` (ver "Publicar"). |
| `.gitattributes` | `*.bat`, `*.cmd` y `*.ps1` se guardan con CRLF. |
| `README.md` | Documentación para el usuario final (instalación, secciones, pasos, qué no hace). |

Los cuatro archivos de la app deben quedar en la misma carpeta: la GUI y los lanzadores buscan `Maintenance.ps1` junto a ellos.

## Comandos

Ejecutar desde la carpeta del proyecto, en Windows.

```bat
rem Abrir la GUI (pide administrador)
MaintenanceApp.bat

rem Consola: menú interactivo
MaintenanceScript.bat

rem Consola: simulación sin cambios
MaintenanceScript.bat -DryRun

rem Consola: pasos concretos, sin preguntas
MaintenanceScript.bat -Unattended -Steps Temporales,Caches,Dns

rem Solo diagnóstico, sin cambios
MaintenanceScript.bat -DiagnosticOnly
```

Otros parámetros de la consola: `-Skip`, `-TempDays`, `-KeepLogDays`, `-NoNotify`, `-LogRoot`, `-InstallTask`, `-RemoveTask`, `-Uninstall` (con `-RemoveLogs` opcional).

Claves de los pasos (las que acepta `-Steps` y `-Skip`): `Restore`, `Diagnostico`, `Disco`, `Reparar`, `Update`, `Store`, `Temporales`, `Caches`, `Optimizar`, `Apps`, `Dns`, `Bateria`, `Procesos`, `AutoMant`. Un nombre desconocido debe devolver código de salida 2.

### Probar

Pruebas del núcleo (desde PowerShell o cmd, en Windows):

```bat
powershell -NoProfile -ExecutionPolicy Bypass -File tests\Test-Maintenance.ps1
```

Autoprueba de la GUI (con simulación real a través de la ventana):

```bat
powershell -NoProfile -ExecutionPolicy Bypass -STA -File MaintenanceApp.ps1 -SelfTest
```

Verificación de sintaxis (lo mismo que hace el CI): `Parser::ParseFile` sobre `Maintenance.ps1`, `MaintenanceApp.ps1` y `tests\Test-Maintenance.ps1`, y revisión de caracteres no ASCII en `Maintenance.ps1` y en los `.bat`.

No hay pruebas automáticas de `cleanmgr`, `DISM`/`sfc`, `wsreset`, `defrag`, `winget`, punto de restauración, UAC ni del disparo real de tareas programadas. Se prueban a mano en un equipo real.

### Publicar

1. Sube el cambio a `master` (`git pull` antes; `git push` al terminar).
2. El workflow `test` corre en cada push.
3. Si `test` pasa en `master`, `release.yml` crea el tag `v<AppVersion>`, arma `MaintenanceTool-<versión>.zip` (con `Maintenance.ps1`, `MaintenanceApp.ps1`, los dos `.bat` y `README.md`) y lo publica como Release.
4. **Si no subes `AppVersion`, no sale Release nuevo**: el workflow detecta que el tag ya existe y termina sin hacer nada.

Por eso, para publicar una versión nueva, sube `$script:AppVersion` en `Maintenance.ps1` junto con el cambio.

## Reglas de seguridad que el código ya cumple

Esto es lo que el proyecto garantiza. Si un cambio lo rompe, el cambio está mal. Hay pruebas que lo verifican.

- **Borrado solo dentro de rutas válidas.** `Test-SafeTarget` rechaza rutas vacías o inexistentes, enlaces, raíces de unidad, `C:\`, `%SystemRoot%`, el perfil del usuario, `AppData\Local`, `Program Files`. Acepta `%TEMP%`.
- **No sigue ni borra enlaces ni junctions.** `Invoke-CleanWalk` y `Invoke-SafeClean` respetan esto.
- **Solo archivos antiguos.** Temporales borra lo que tenga más de N días (7 por defecto).
- **Cachés de navegador, nunca perfiles.** `Clear-AppCache` vacía `Cache` y `Code Cache` de cada perfil. No toca marcadores, contraseñas, historial, extensiones ni `Local State`. Si la aplicación está abierta, se omite.
- **Sin borrado masivo.** Nada de `del C:\*.tmp /s`, nada de vaciar `%TEMP%` completo, nada de `cleanmgr /VERYLOWDISK`. `cleanmgr` solo usa categorías seguras.
- **No cierra programas a la fuerza.**
- **No desinstala programas.** `winget upgrade` solo se usa en el paso *Actualizar programas*, que está desmarcado por defecto.
- **Arranque de Windows con el mismo interruptor que el Administrador de tareas.** No borra entradas.
- **Análisis de espacio y rendimiento son de solo lectura.** Doble clic abre el Explorador; no borra.
- **Registros propios.** `Remove-OldLogs` solo borra carpetas creadas por la herramienta, de más de 90 días.
- **Elevación controlada.** Los `.bat` usan `-InvokedBy` para no reintentar la elevación en bucle.
- **Actualizaciones:** solo consulta la API de GitHub. No envía datos del equipo. Se puede desactivar en Herramientas.

## Convenciones de código

- **Codificación:** `MaintenanceApp.ps1` debe ser UTF-8 **con BOM** (Windows PowerShell 5.1 lo necesita para los acentos). `Maintenance.ps1` y los `.bat` deben ser **solo ASCII**. El CI rechaza otra cosa.
- **Finales de línea:** CRLF para `.ps1` y `.bat` (ver `.gitattributes`).
- **Textos de la interfaz y del usuario en español.** Los nombres de funciones y variables van en inglés (verbos aprobados de PowerShell, `Step-*`, `Get-*`, `Invoke-*`). Los textos que ve la persona van en español.
- **Pasos:** cada paso es `Step-<Nombre>` y se registra en `Get-StepList`. Los pasos devuelven su resultado con marcadores en el registro (`Write-Marker`, `Read-Marker`).
- **Simulación:** todo cambio debe respetar `-DryRun` y el modo *Simular* de la GUI.
- **Trabajo en segundo plano:** la GUI usa runspaces; el código que corre ahí debe hacer `. $Engine` antes de llamar funciones del motor.
- **Pruebas primero para lo destructivo.** Un cambio en borrado, arranque, tareas o desinstalación debe tener prueba en `tests\Test-Maintenance.ps1` que use carpetas falsas.
- **Sin dependencias externas.** No añadir módulos, instaladores ni compiladores.

## Lecciones de la versión 1.x

No repetir estos errores (están documentados en el README):

- Patrones de borrado con comodín sobre todo el disco.
- Borrar carpetas completas de perfiles de navegador.
- Usar `%VAR%` dentro de bloques `if ( ... )` de cmd: se expande antes de asignarse.
- Ejecutar `sfc`/`DISM` sin salida en pantalla durante 30-60 minutos: parece colgado.

## Qué no va en el repo

- Nada de secretos, tokens ni llaves. El repo es privado, pero el ZIP de los Releases es público.
- Nada de rutas de un solo sistema operativo ni de usuario en archivos versionados.
- Nada de registros reales de un equipo (`Documentos\Maintenance\...`) ni datos de `settings.json`.
- Sin binarios ni ejecutables compilados.
