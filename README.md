# Descargas de NEXUS

Aquí solo están los instaladores de [NEXUS](https://nexusrc.pages.dev), para ver y manejar tu PC desde el móvil o el navegador. NEXUS está en pruebas.

**[Descargar NEXUS Host para Windows](https://github.com/Xavito99/nexus-descargas/releases/latest/download/NexusHost.exe)** (Windows 10 1809 o posterior, 64 bits)

**[Descargar NEXUS para Android](https://github.com/Xavito99/nexus-descargas/releases/download/v1.2.0/NEXUS.apk)** (Android 7 o posterior, 64 bits). [Cómo instalarla](https://nexusrc.pages.dev/guias.html#android)

El instalador no lleva todavía firma digital, así que Windows puede mostrar «Windows protegió su PC». Antes de seguir, comprueba en PowerShell que la huella coincide con la de la [última versión](https://github.com/Xavito99/nexus-descargas/releases/latest):

```powershell
Get-FileHash .\NexusHost.exe
```

Las licencias de los componentes de terceros se instalan con el programa, en `LICENCIAS.txt`. Las de la app de Android están en `LICENCIAS-Android.txt`, junto a la descarga. NEXUS: todos los derechos reservados.
