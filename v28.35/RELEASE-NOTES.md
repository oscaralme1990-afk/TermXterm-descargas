# TermXterm — Historial de versiones

## 28.35 · Historial de actualizaciones y selección en terminal (2026-12-24)

- Ctrl+C interrumpe siempre la terminal, incluso con un texto seleccionado, y devuelve la vista al final del historial. Ctrl+Mayús+C copia; la copia automática al seleccionar se conserva.
- Doble clic selecciona un token completo delimitado por espacios, incluidas direcciones IPv4 e IPv6, nombres de host y rutas, sin partirlos por signos de puntuación.
- Consulta las novedades de cada versión disponible antes de descargarla, incluidas las versiones intermedias si te saltas actualizaciones.
- Historial de versiones desde la primera publicación en Git (28.9), disponible también sin conexión a Internet.
- Notas de publicación verificadas mediante firma y SHA-256, sin alterar la seguridad ni la compatibilidad del actualizador anterior.
- Versionado unificado: un único número controla el título, Acerca de, el actualizador, las propiedades del ejecutable Windows y los paquetes publicados.

## 28.34 · Apertura de terminales por carpeta (2026-12-24)

- Menú contextual para abrir todas las conexiones directas o incluir también las subcarpetas, incluso si están plegadas o filtradas.
- Confirmación con recuento y opción de omitir las conexiones que ya están abiertas.

## 28.33 · Foco al final y selector de multivista (2026-12-23)

- Al escribir, pegar o enviar Ctrl+C sin selección, la terminal destinataria vuelve al final del historial; copiar una selección no la desplaza.
- Acceso de nuevo al selector Terminales visibles desde Conexiones y Herramientas, sin perder distribución ni emisión.

## 28.32 · Colores en vi, Vim y less (2026-12-23)

- Resaltado configurable también en pantalla completa y nuevo perfil de Configuración / servicios para claves, bloques, comentarios, IP y rutas.
- Corrección de decoraciones que quedaban en posiciones incorrectas al desplazarse por archivos largos.

## 28.31 · Perfiles de resaltado configurables (2026-12-23)

- Perfiles de Estados y registros, Shell Unix/Bash, Redes/Cisco, Perl y SQL; edición y creación de reglas de palabras, colores y detectores.
- Selección del perfil por conexión, perfil general o solo ANSI, con vista previa y decoraciones incrementales.

## 28.30 · SFTP con usuario elevado (2026-12-22)

- SFTP sigue la elevación integrada y verificada para perfiles sudo compatibles; vuelve al usuario SSH original al salir de la elevación.
- Si falta autorización para el canal elevado se informa del fallo, sin cambiar silenciosamente al usuario original. Requiere sudo sin TTY y sftp-server en el servidor.

## 28.29 · Elevación automática y Vault (2026-12-22)

- Asignación de perfiles de elevación mediante el árbol de conexiones, con búsqueda, selección por ramas y respeto de las conexiones filtradas.
- Casilla Auto por conexión: inicia elevación después de autenticarse en SSH.
- El Vault permanece desbloqueado hasta cerrar la aplicación o bloquearlo manualmente.

## 28.28 · Perfiles de elevación (2026-12-22)

- Incorpora la elevación SSH introducida en el desarrollo 28.27 (no publicado por separado): usuario destino, métodos sudo/su y retorno al usuario original.
- Creación y asignación de perfiles de elevación cifrados en el Vault, con autenticación manual o mediante credenciales compatibles.
- Elevación simultánea de las terminales seleccionadas en Emitir, con pausa de emisión y retos de contraseña independientes.

## 28.26 · Detección de errores de conexión (2026-12-21)

- Snake se activa también ante rechazo TCP reconocido en OpenSSH o Plink, incluidos mensajes fragmentados, sin confundirlo con errores de autenticación.

## 28.25 · Emisión en ventanas desacopladas (2026-12-21)

- Indicador global de emisión sincronizado, casillas de inclusión y distintivo individual/emisión en ventanas principales y flotantes.
- Las terminales excluidas envían solo su propia entrada; se respetan las terminales ocultas en multivista.

## 28.24 · Snake por timeout y Vault (2026-12-21)

- Restricción del juego a tiempos de espera de conexión, con botón de cierre y conservación del historial; se excluyen errores de autenticación y cierres normales.
- Correcciones del reconocimiento del prompt de contraseña y renovación del tiempo de inactividad del Vault.

## 28.23 · Reconexión con Snake (2026-12-21)

- El juego aparece al desconectarse una terminal compatible y una derrota provoca un intento de reconexión sin duplicar procesos ni bloquear otras terminales.

## 28.22 · Snake en terminales desconectadas (2026-12-21)

- Juego opcional dentro de una terminal remota desconectada, con pausa y reconexión mediante R; sus teclas no se emiten.

## 28.21 · Multivista y emisión (2026-12-18)

- Historial y rueda de desplazamiento independientes por terminal en multivista, sin cambiar el foco ni la distribución.
- Emisión en una sola operación a los workers independientes; respuestas de protocolo y del ratón solo al servidor de origen.
- Se evita la actualización automática de claves alternativas en known_hosts de OpenSSH, sin desactivar la comprobación de huellas.

## 28.20 · Autenticación coherente con el Vault (2026-12-18)

- Al seleccionar una credencial de contraseña se desactiva y limpia el uso de la clave privada de destino.
- SSH, SFTP, SCP, monitor y túneles respetan el método efectivo de autenticación; las claves de los saltos siguen siendo independientes.

## 28.19 · Actividad real de las pestañas (2026-12-18)

- Marca naranja solo por cambios visibles de texto o nuevas líneas, no por telemetría ni movimientos de cursor.
- Corrección del cierre por clic central cuando hay desplazamiento horizontal de pestañas.

## 28.18 · Unidades de red (2026-12-18)

- Selector de KiB/s, MiB/s y GiB/s en el monitor de red; la preferencia se guarda por perfil.

## 28.17 · Detalles del monitor integrados (2026-12-18)

- Red, discos y usuarios se muestran sobre la barra inferior en un panel no modal, que se actualiza sin bloquear la terminal.

## 28.16 · Monitor y cierre directo (2026-12-18)

- CPU, RAM y uptime en la barra inferior de SSH y detalles de red, discos y usuarios.
- Cierre inmediato de una pestaña con X, clic central o menú contextual; se mantiene la confirmación de cierre masivo.

## 28.15 · Plantillas de multivista y credenciales (2026-12-17)

- Galería visual de distribuciones, separadores ajustables por grupo y memoria de las geometrías.
- Desde el editor de conexiones se pueden vincular, retirar o crear credenciales cifradas del Vault.

## 28.14 · Cierre seguro de consolas (2026-12-17)

- Gestión del ciclo de vida de los procesos y auxiliares en grupos; cancelación y cierre global sin terminar procesos ajenos.
- Corrección de bloqueos de lectores ConPTY durante el cierre.

## 28.13 · Diseño definitivo de la zona de trabajo (2026-12-17)

- Se conserva el árbol clásico de 28.12 y se recupera el aspecto Rust de las terminales de 28.10, manteniendo las mejoras posteriores.

## 28.12 · Árbol de conexiones y actualización (2026-12-17)

- Panel de conexiones con estilo clásico, colores de carpetas, sangría y selección rectangular.
- Consulta de versiones sin caché y aviso si el canal devuelve una versión anterior a la instalada.

## 28.11 · Selección de texto y aspecto de terminal (2026-12-17)

- Al mantener pulsado el ratón y usar Fin, se conserva el inicio de la selección y se puede ajustar el extremo hasta el final del historial.
- Se recupera temporalmente el estilo clásico de las pestañas, terminal y monitor.

## 28.10 · Conexiones, herramientas y colores (2026-12-17)

- Creación de conexiones dentro de carpetas y duplicación editable con opción de conservar el vínculo a una credencial.
- Barra de herramientas configurable, menú central y resaltado de números, IP, rutas y estados; preferencias de fuente.

## 28.9 · Actualizaciones desde TermXterm (2026-12-17)

- Canal oficial de actualizaciones en línea con comprobación manual, descarga e instalación desde la aplicación.
- Paquetes firmados con ECDSA y comprobación SHA-256; copia del ejecutable anterior y conservación del perfil. Sigue disponible la instalación de un paquete local.

