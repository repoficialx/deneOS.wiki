# Aplicaciones Made for deneOS
## Extensiones de archivo
### *.exe
Archivo ejecutable de Windows, compatible en deneOS.

Aviso -> **Las aplicaciones que se envíen en .exe no podrán ser aprobadas para deneStore y serán rechazadas automáticamente. No se bloqueará la cuenta ni se retirará el permiso de publicación, se podrá volver a subir una vez esté pasada por DPKBundler.**

### *.dpk
Paquete de instalación para deneOS, hecho con DPKBundler, incluye metadatos y todo lo necesario para su publicación en deneStore. Los DPKs se instalan en C:\SOFTWARE\<nombre app>\

### *.dna
Formato futuro aún no implementado de app portable y embedida para deneOS. Es empaquetada y se descomprime al abrirla para ejecutar los archivos y al cerrarla se elimina lo desempaquetado así que no es persistente. Debe almacenar datos de manera externa.

### *.wpi
Ejecutable de Windows '.exe' renombrado a '.wpi', origen en iNS Windoze, se mantiene por compatibilidad pero **no es reomendado y en deneOS v1.0 se retirará sooporte**