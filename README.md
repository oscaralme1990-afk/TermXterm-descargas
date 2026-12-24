# TermXterm — descargas para Windows x64
**Última versión: 28.35**

- [ZIP de instalación](v28.35/TermXterm-28.35-win64.zip)
- [Paquete de actualización local](v28.35/TermXterm-28.35.txupdate)
- [Historial de versiones y novedades](v28.35/RELEASE-NOTES.md)
- [Manifiesto firmado](latest.json), utilizado por la opción Actualizar a partir de 28.9.

El ZIP contiene ejecutable nativo Rust x64, loader WebView2, licencias y el historial de versiones. No hay perfiles, credenciales ni código fuente privado en este repositorio. Requiere WebView2 Runtime del sistema.

En TermXterm 28.8, elige Actualizar → Elegir paquete y selecciona el archivo .txupdate; desde 28.9, Actualizar comprueba el canal y descarga e instala futuras versiones directamente. Si una versión anterior muestra que está actualizada aunque exista una posterior, descarga el paquete .txupdate de esta página, cierra las pestañas de TermXterm y utiliza Actualizar → Instalar paquete local. No descomprimas el ZIP sobre tu perfil. Desde 28.12 se consulta el manifiesto sin reutilizar su URL de caché.

Novedades 28.35: Ctrl+C siempre interrumpe, incluso con selección; Ctrl+Mayús+C copia. Doble clic selecciona un token completo delimitado por espacios (IP, ruta o hostname). Actualizar incorpora el historial desde 28.9 y muestra las novedades acumuladas en futuras actualizaciones. Versionado coherente entre aplicación y paquetes. Las notas nuevas están verificadas por firma independiente.
