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

- **Toque corto**: muestra los controles por 7 segundos (otro toque los oculta):
  - Arriba: pestañas para cambiar de vista (**Carátula**, **Álbum**, **A continuación**). La vista elegida queda guardada.
  - Abajo: canción, artista, barra de progreso y botones anterior / reproducir-pausa / siguiente.
  - Bajo los botones: el **dispositivo** donde suena (en verde). Al tocarlo se abre la lista de dispositivos; toca otro para pasar la música ahí. Los que Spotify marca como no controlables aparecen atenuados.
- Solo aparecen dispositivos con Spotify abierto o activo hace poco. Si falta uno (p. ej. un parlante dormido), abre Spotify en él o despiértalo y toca "Actualizar lista".
- **Vista Álbum**: carátula y lista de canciones del álbum, con la actual destacada. Tocar una canción la reproduce.
- **Vista A continuación**: lo que suena y la cola de Spotify.
- **Mantener presionado ~1 segundo**: menú (pantalla completa, cerrar sesión, cambiar Client ID).
- Los controles requieren Spotify Premium. Si sale "No hay un dispositivo activo", abre Spotify en algún equipo y reproduce algo.
- Al actualizar desde la versión anterior, la página pide conectar la cuenta una vez más (se agregó el permiso para controlar la reproducción). No hay que cambiar nada en el dashboard de Spotify.
- En pausa, la carátula se atenúa; si sigue en pausa 2 minutos, pasa al reloj.
- Si no hay nada sonando (Spotify cerrado o sin dispositivo activo), muestra un reloj grande con la fecha. Vuelve a la carátula apenas empieza a sonar algo.
- Los tiempos se cambian al inicio del script en index.html: `NONE_TO_CLOCK_MS` y `PAUSE_TO_CLOCK_MS`.
- Revisa cada 4 segundos, así que el cambio de carátula llega con ese desfase.
