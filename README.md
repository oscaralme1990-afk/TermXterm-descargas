# TermXterm — descargas para Windows x64
**Última versión: 28.29**

- [ZIP de instalación](v28.29/TermXterm-28.29-win64.zip)
- [Paquete de actualización para la versión 28.8 o anterior compatible](v28.29/TermXterm-28.29.txupdate)
- [Manifiesto firmado](latest.json), utilizado por la opción Actualizar a partir de 28.9.

El ZIP contiene ejecutable nativo Rust x64, loader WebView2 y licencias. No hay perfiles, credenciales ni código fuente privado en este repositorio. Requiere WebView2 Runtime del sistema.
En TermXterm 28.8, elige Actualizar → Elegir paquete y selecciona el archivo .txupdate; en 28.9, Actualizar comprueba el canal y descarga e instala futuras versiones directamente.

Si una versión anterior muestra que está actualizada aunque exista una posterior, descarga el paquete .txupdate de esta página, cierra las pestañas de TermXterm y utiliza Actualizar → Instalar paquete local. No descomprimas el ZIP sobre tu perfil. Desde 28.12 se consulta el manifiesto sin reutilizar su URL de caché.

Novedad 28.29: asignación de perfiles de elevación mediante árbol de conexiones y búsqueda, elevación automática independiente por conexión y Vault abierto hasta cerrar la aplicación o bloquearlo manualmente.
