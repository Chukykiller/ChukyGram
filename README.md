# ChukyGram (BYCHUKY®)

Mensajería privada estilo Telegram para un grupo de amigos, como PWA instalable
en iPhone y Android, alojada en GitHub Pages y con backend en Firebase
(Authentication + Realtime Database, plan gratuito Spark).

- Cuentas individuales con correo y contraseña; solo entran los amigos que el
  administrador autorice (lista `/allowlist`).
- Cada chat (grupo o privado) tiene su propia contraseña y su propia clave
  AES-256. El contenido viaja cifrado de extremo a extremo con AES-256-GCM;
  Firebase solo guarda texto cifrado y metadatos (remitente, hora, tamaño).
- Respuestas, reacciones, mensajes fijados, fotos comprimidas, buscador,
  «escribiendo…», en línea / última vez, confirmaciones de lectura, tema
  oscuro/claro y copia de seguridad cifrada en `.json`.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La aplicación completa |
| `manifest.json` | Manifiesto PWA |
| `sw.js` | Service worker (solo guarda el cascarón, nunca mensajes) |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Iconos |
| `database.rules.json` | Reglas de seguridad de Realtime Database |

## 1. Pegar las reglas en Firebase (imprescindible)

La base de datos se creó en modo bloqueado, así que hasta pegar las reglas
nadie puede leer ni escribir.

1. Entra en [Firebase Console](https://console.firebase.google.com/) → proyecto **chukygram-e4cfe**.
2. **Compilación → Realtime Database → pestaña Reglas**.
3. Borra lo que haya, pega el contenido completo de `database.rules.json` y pulsa **Publicar**.

## 2. Subir a GitHub Pages

1. Crea un repositorio (por ejemplo `ChukyGram`) y sube `index.html`,
   `manifest.json`, `sw.js` y los tres iconos a la raíz.
2. En el repositorio: **Settings → Pages → Build and deployment**:
   fuente *Deploy from a branch*, rama `main`, carpeta `/ (root)`. Guarda.
3. En unos minutos la app estará en `https://chukykiller.github.io/ChukyGram/`
   (ese dominio ya está autorizado en Firebase Authentication).
4. En el móvil: abre la dirección, y en iPhone pulsa **Compartir → Añadir a
   pantalla de inicio**; en Android, el menú de Chrome → **Instalar aplicación**.

## 3. Autorizar al primer usuario (administrador)

1. Abre ChukyGram y crea tu cuenta con tu correo y una contraseña.
2. La app te mostrará la pantalla «Pendiente de autorización» con tu correo y tu **UID**.
3. En Firebase Console → **Realtime Database → Datos**, crea el nodo `allowlist`
   y dentro un hijo cuyo nombre sea tu UID, con estos dos valores:
   - `role` = `admin`
   - `email` = tu correo
4. Vuelve a la app y pulsa **«Ya me han autorizado, entrar»**.

## 4. Autorizar a tus amigos

1. Cada amigo abre ChukyGram, crea su cuenta y te pasa su correo y UID
   (la pantalla de pendiente tiene botón para copiarlos).
2. Tú, dentro de la app: **⚙️ Ajustes → Solicitudes de acceso → Autorizar**.
   No hace falta tocar la consola nunca más.

## 5. Crear el grupo y su contraseña

1. Pulsa ✏️ → **Crear grupo**, ponle nombre, elige miembros y una contraseña
   del grupo (mínimo 6 caracteres).
2. Comparte esa contraseña con los miembros **por otro medio** (en persona,
   llamada…). Sin ella no podrán leer el grupo, y si se pierde, los mensajes
   no se pueden recuperar: ni tú ni Firebase tenéis la clave.
3. Cada miembro, al abrir el grupo por primera vez, introduce la contraseña y
   puede marcar «Recordar en este dispositivo».
4. Los chats privados funcionan igual: ✏️ → elige amigo → contraseña del chat.
5. Para cambiar la contraseña de un chat: abre el chat → toca su cabecera →
   **Cambiar contraseña del chat** (hay que saber la actual). Avisa a los
   demás de la nueva.

## Límites del plan gratuito (Spark)

- Realtime Database: **1 GB** almacenado y **10 GB/mes** de descarga,
  100 conexiones simultáneas. Para un grupo de amigos sobra, pero las fotos
  cuentan: la app las comprime a menos de ~300 KB y carga el historial por
  páginas para no gastar descarga.
- No se usa Firebase Storage (hoy exige plan Blaze) ni Cloud Functions, así
  que **no hay notificaciones push** cuando la app está cerrada. Es la
  principal limitación frente a Telegram.
- La búsqueda funciona sobre los mensajes ya descifrados en el dispositivo
  (chats desbloqueados), porque el servidor no puede buscar en texto cifrado.
- La copia de seguridad exporta los chats desbloqueados en ese dispositivo
  (últimos 1000 mensajes por chat).
  Al importar, solo se restauran en Firebase tus propios mensajes en chats
  que sigan existiendo (las reglas impiden escribir como otra persona).

## Notas de seguridad

- La contraseña de la cuenta la gestiona Firebase Authentication; la del chat
  **nunca sale del dispositivo**: deriva una clave con PBKDF2-HMAC-SHA256
  (600.000 iteraciones, salt por chat) que envuelve la clave aleatoria
  AES-256 del chat.
- Cada mensaje usa AES-256-GCM con IV aleatorio y datos asociados
  (chat, mensaje y remitente), así un mensaje no se puede copiar a otro chat.
- «Recordar en este dispositivo» guarda la clave del chat envuelta con una
  clave local no extraíble en IndexedDB. En un móvil compartido, no lo actives;
  puedes borrarlas en Ajustes.
- Si alguien sale del grupo, quítale la autorización en la consola
  (borra su nodo en `/allowlist`) **y cambia la contraseña del grupo**: lo ya
  leído no se puede «desleer», pero no podrá entrar ni descifrar lo nuevo.
- El `firebaseConfig` de `index.html` no es un secreto: identifica el proyecto.
  La seguridad la dan Authentication y las reglas de `database.rules.json`.
  No pongas nunca reglas abiertas (`".read": true`).
