# Carátula Spotify — puesta en marcha

Página web instalable (PWA) que muestra a pantalla completa la carátula de lo que suena en tu Spotify.

## 1. Publicar los archivos (GitHub Pages, gratis)

1. Crea una cuenta en github.com si no tienes una.
2. Crea un repositorio nuevo **público**, por ejemplo `caratula`.
3. "Add file" → "Upload files" → sube los 5 archivos: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Confirma con "Commit changes".
4. En el repositorio: **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, carpeta `/ (root)` → Save.
5. En 1–2 minutos queda en: `https://TU-USUARIO.github.io/caratula/`

(Sirve cualquier hosting con https; lo importante es que la URL sea fija.)

## 2. Crear la app en Spotify

1. Entra a developer.spotify.com/dashboard con tu cuenta de Spotify → **Create app**.
2. Nombre y descripción: lo que quieras.
3. **Redirect URI**: la URL del paso 1, exactamente igual, con la `/` final. Ej: `https://TU-USUARIO.github.io/caratula/`
4. En "Which API/SDKs are you planning to use?" marca **Web API**. Acepta los términos y guarda.
5. Copia el **Client ID** (no necesitas el Client Secret).
6. La app queda en modo desarrollo: tu propia cuenta tiene acceso. Si usarás otra cuenta de Spotify, agrégala en **User Management**.

## 3. Configurar el tablet Android

1. Abre la URL en **Chrome** en el tablet.
2. La página te muestra el Redirect URI que espera (verifica que coincida con el del paso 2) y te pide el Client ID. Pégalo → **Conectar** → autoriza en Spotify.
3. Menú de Chrome (⋮) → **Instalar app** / **Agregar a pantalla principal**. Queda un ícono "Carátula" que abre a pantalla completa.

Solo inicias sesión una vez; la página renueva el acceso sola.

## 4. Modo kiosko (opcional, recomendado)

Con **Fully Kiosk Browser** (Play Store):
- *Start URL*: tu URL de GitHub Pages.
- Activa: *Keep Screen On*, *Start on Boot*, y si quieres *Kiosk Mode* para que no se pueda salir.
- La primera vez tendrás que pegar el Client ID y autorizar también dentro de Fully Kiosk (tiene su propio almacenamiento, distinto al de Chrome).

Sin kiosko: en Ajustes del tablet → Pantalla, pon el tiempo de apagado al máximo. La página además pide mantener la pantalla encendida mientras está abierta.

## Uso

- **Toque corto**: muestra canción y artista por 6 segundos.
- **Mantener presionado ~1 segundo**: menú (pantalla completa, cerrar sesión, cambiar Client ID).
- En pausa, la carátula se atenúa; si sigue en pausa 2 minutos, pasa al reloj.
- Si no hay nada sonando (Spotify cerrado o sin dispositivo activo), muestra un reloj grande con la fecha. Vuelve a la carátula apenas empieza a sonar algo.
- Los tiempos se cambian al inicio del script en index.html: `NONE_TO_CLOCK_MS` y `PAUSE_TO_CLOCK_MS`.
- Revisa cada 4 segundos, así que el cambio de carátula llega con ese desfase.
