# SocialLite

Instagram sin doomscrolling. Los mensajes directos nunca tienen límite. El resto (inicio, perfiles, historias y búsqueda) tiene fricción y un tiempo diario, y los Reels, Explorar, la publicidad y las sugerencias desaparecen.

Hay dos partes que comparten el mismo filtro, [`shared/filter.js`](shared/filter.js):

- **App para iPhone**: abre instagram.com dentro de la app y le aplica el filtro.
- **Extensión** para Firefox, Chrome, Edge y Brave en Windows.

Todo funciona en local: no hay servidor, cuentas propias, analítica ni telemetría. Lo único que sale del teléfono o del navegador es el tráfico normal hacia Instagram.

> Esta guía es para Windows, sin Mac. La app de iPhone se compila en GitHub Actions y se instala con SideStore (se renueva sola) o con Sideloadly.

---

## Qué hace

| | iPhone | Extensión |
|---|---|---|
| Abre en Mensajes; chatear no gasta tiempo | ✔ | (se cuenta aparte) |
| Tiempo diario fuera de mensajes (15 min por defecto); al agotarse quedan solo los mensajes, en vivo y sin recargar | ✔ | ✔ |
| Bajar el límite aplica de inmediato; subirlo o quitarlo rige desde mañana | ✔ | ✔ |
| Sin pestaña Reels ni feed de reels; un reel enviado por mensaje se abre, pero no se puede pasar al siguiente | ✔ | ✔ |
| Sin cuadrícula de Explorar (la búsqueda de perfiles sigue funcionando) | ✔ | ✔ |
| Sin publicidad, sugerencias ni reels en el inicio | ✔ | ✔ |
| El inicio se corta en 20 publicaciones al día, también después de recargar | ✔ | ✔ |
| Escala de grises fuera de mensajes | ✔ | ✔ |
| «¿A qué vienes?» al abrir y aviso de pausa cada 5 min seguidos fuera de mensajes | ✔ | ✔ |
| Modo solo mensajes | ✔ | ✔ |

---

## 1. Dónde está el proyecto y cómo se compila

El proyecto vive en la carpeta `sociallite/` del repositorio público [cifuentesf/Personal-Projects](https://github.com/cifuentesf/Personal-Projects). La CI está en `.github/workflows/`, en la raíz, porque GitHub solo lee los workflows desde ahí:

- `sociallite-ios.yml`: pruebas → autoprueba en el simulador de iPhone → `SocialLite.ipa` sin firmar, publicada en un enlace fijo (sección 2).
- `sociallite-extension.yml`: pruebas → revisión de Mozilla (`web-ext lint`) → prueba en Chromium → paquetes de la extensión.

Se ejecutan solos con cada `push` que toque `sociallite/`. Como el repositorio es **público**, los minutos de macOS son gratis. En un repositorio privado, cada minuto de macOS cuenta como 10.

### Opcional: moverlo a un repositorio propio

En PowerShell (con [Git para Windows](https://git-scm.com/download/win) instalado), cambiando `TU_USUARIO` por tu usuario de GitHub. Antes, crea un repositorio público vacío llamado `SocialLite` en github.com/new:

```powershell
cd $HOME\Documents
git clone https://github.com/cifuentesf/Personal-Projects.git
mkdir SocialLite
cd SocialLite
git init -b main
Copy-Item -Recurse ..\Personal-Projects\sociallite .\sociallite
New-Item -ItemType Directory -Force .github\workflows | Out-Null
Copy-Item ..\Personal-Projects\.github\workflows\sociallite-*.yml .github\workflows\
git add .
git commit -m "SocialLite"
git remote add origin https://github.com/TU_USUARIO/SocialLite.git
git push -u origin main
```

Se mantiene la subcarpeta `sociallite/` para que los workflows funcionen tal cual, sin editarlos.

---

## 2. Descargar la app (`SocialLite.ipa`)

**Enlace fijo:** <https://github.com/cifuentesf/Personal-Projects/releases/download/sociallite-ios/SocialLite.ipa>

- No vence y no pide iniciar sesión en GitHub. Sirve desde el PC o directo desde el iPhone: en Safari, el archivo queda en *Archivos → Descargas*.
- Siempre trae la última versión: la CI lo reemplaza cada vez que cambia `main`. La fecha y el commit de la versión están en el [Release *SocialLite para iPhone*](https://github.com/cifuentesf/Personal-Projects/releases/tag/sociallite-ios).
- También queda en **Actions → sociallite-ios →** la ejecución más reciente → **Artifacts → SocialLite-ipa**. Ahí dura 30 días, y trae además una captura de la app abriendo en el simulador (**SocialLite-capturas**).

---

## 3. Instalar en el iPhone desde Windows

Con un Apple ID gratis, toda app instalada así se apaga a los **7 días** y muestra *"SocialLite ya no está disponible"*. No se pierde nada: hay que renovar la firma. Hay dos caminos:

| | SideStore (recomendado) | Sideloadly |
|---|---|---|
| Renovar cada 7 días | Solo, desde el iPhone por Wi-Fi | A mano con el PC, o con el PC prendido en la misma red |
| Configuración | Una vez con el PC (unos 15 minutos) | Más simple |
| Apps a la vez con un Apple ID gratis | 3, y SideStore ocupa una: queda SideStore + SocialLite + *Al día* | 3 |

### 3.1 iTunes en el PC (para los dos caminos)

**iTunes de la web de Apple, no de Microsoft Store.** Las versiones de Microsoft Store de iTunes, *Dispositivos Apple* y *Apple Music* no instalan el servicio **Apple Mobile Device Service**, y sin él ningún programa ve el iPhone. En PowerShell **como administrador**:

```powershell
# Quita iTunes, Dispositivos Apple y Apple Music de Microsoft Store (no toca el iPhone)
Get-AppxPackage *AppleInc* | Remove-AppxPackage
# Instala iTunes de la web de Apple, que trae el servicio
winget install --id Apple.iTunes --source winget --exact --accept-package-agreements --accept-source-agreements
Start-Service "Apple Mobile Device Service" -ErrorAction SilentlyContinue
Get-Service "Apple Mobile Device Service"
```

Tiene que decir `Running`. Si `winget` falla, instala iTunes a mano desde <https://www.apple.com/itunes/download/win64> y repite las dos últimas líneas. Reinicia el PC.

### 3.2 Camino recomendado: SideStore (se renueva sola)

SideStore es una app que queda en el iPhone y vuelve a firmar tus apps por Wi-Fi, sin el PC. Se instala con **iloader**, un programa para Windows que además deja lista la "llave de emparejamiento" (*pairing file*) que SideStore necesita.

> **Estado a diciembre de 2026:** Apple retiró **LocalDevVPN** del App Store (9–10 de diciembre) y desde el 20 de noviembre rechaza el inicio de sesión de SideStore con su configuración de fábrica. En la prueba del 22 de diciembre (iloader 2.4.5, SideStore Stable) iloader instaló SideStore sin problemas, pero el inicio de sesión dentro de SideStore terminó en el error `-29004`. Mientras SideStore no lo corrija, lo que funciona es el **plan B** de más abajo: instalar SocialLite con iloader desde el PC.

**Una sola vez:**

1. **En el iPhone:** instala **WireGuard** desde el App Store. Reemplaza a LocalDevVPN, que ya no está: es la VPN que funciona solo dentro del teléfono y que SideStore usa para hablar con el propio iPhone. Tiene que estar encendida cada vez que SideStore instala o renueva algo. Si alguna vez descargaste LocalDevVPN, todavía puedes bajarla desde *App Store → tu perfil → Compras* y usarla en lugar de WireGuard.
2. **Si ya tenías SocialLite instalada con Sideloadly, bórrala** (mantén presionado el ícono → *Eliminar app*). Así no quedan dos copias ni se pasa del límite de 3 apps. Vas a tener que volver a iniciar sesión en Instagram, y los ajustes vuelven a los valores por defecto.
3. **En el PC:** revisa que *Apple Mobile Device Service* esté corriendo (sección 3.1) y descarga iloader desde <https://github.com/nab138/iloader/releases> (el `.msi`). Según su autor, ese repositorio y iloader.app son las únicas descargas oficiales. El `.msi` no trae firma de Windows, así que SmartScreen puede advertir: *Más información → Ejecutar de todas formas*. No funciona en Windows de 32 bits ni en Windows 10 para ARM.
4. Conecta el iPhone por cable y desbloquéalo. Si aparece **Confiar en este computador**, acéptalo. Si el iPhone ya confiaba en el PC, el aviso no aparece y no hace falta.
5. Abre iloader → **inicia sesión con tu Apple ID** (puede ser el mismo secundario de siempre). En *iDevice*, presiona **Refresh** hasta que aparezca tu iPhone y **haz clic sobre él** hasta que diga *Selected*: si no, iloader responde *You must select a device!*.
6. En *Installers* elige **SideStore (Stable)**. iloader descarga, firma e instala SideStore y deja puesta la llave de emparejamiento: espera las tres marcas verdes (*Download*, *Sign & Install*, *Place Pairing File*).
7. En el iPhone, si es la primera vez que instalas una app así, activa el **Modo de desarrollador** y **confía** en tu Apple ID (sección 3.3).
8. **Conecta SideStore con WireGuard:** en SideStore → *Settings → User Customizations* → **Export WireGuard Config** → ábrelo con WireGuard y enciende el túnel. De vuelta en *User Customizations*, activa **EMProxy (WireGuard) Server**, cierra SideStore del todo, ábrelo y entra a *Settings → Developer Options* → **Start EMProxy**. Sin esto, *Refresh All* responde *unable to reach the device endpoint… DeviceEndpointNotInitialized*.
9. **Inicia sesión en SideStore** (*My Apps* → **Refresh All** abre la pantalla de inicio de sesión) con el mismo Apple ID. Revisa que el correo lleve la **@**. Si falla, **no reintentes en seguida**: cada intento fallido deja otro registro colgado en Apple. Sigue los pasos de *Si el inicio de sesión falla*, más abajo.
10. **Instala SocialLite:** en Safari del iPhone abre el [enlace fijo](https://github.com/cifuentesf/Personal-Projects/releases/download/sociallite-ios/SocialLite.ipa) y descarga el archivo. En SideStore → **My Apps** → **+** → elige `SocialLite.ipa` en *Descargas*.

Si quieres que *Al día* también se renueve sola, instálala de la misma forma desde SideStore.

**Si el inicio de sesión en SideStore falla:**

Estos ajustes se hacen en *Settings → User Customizations*. Nunca toques **Reset to Defaults** en *Anisette Client Configuration*, y si SideStore ofrece **revocar certificados** después de un intento fallido, responde que no.

- **`ADI native error (-45063)`**: apaga **On-Device Anisette**, cierra SideStore del todo y ábrelo. En *Settings → Anisette Servers* elige **jkcoxson Mac Server** (`https://mac-ani.jkcoxson.com`). En *Anisette Client Configuration*, junto a *Remote Server Sync*, toca el botón chico **Fetch** y después **Save as Overrides** (no el botón grande *Save Overrides*). Luego **Reset adi.pb** con *Keep header customizations* marcado → **Reset & Sign Out**, cierra SideStore e inicia sesión una vez. Fuente: [SideStore #1765](https://github.com/SideStore/SideStore/issues/1765).
- **`503 Service Temporarily Unavailable`**: Apple rechaza la identificación que dice `macOS;`. En *Anisette Client Configuration → Client Info*, cambia `macOS;` por `Mac OS X;` (por ejemplo `<Mac15,7> <Mac OS X;27.0;26A5378j> <com.apple.AuthKit/1 (com.apple.akd/1.0)>`) → **Save Overrides** → **Reset adi.pb** con *Keep header customizations* → cierra e inicia sesión. Este cambio sí quitó el 503 en la prueba. Fuente: [SideStore #1745](https://github.com/SideStore/SideStore/issues/1745).
- **`environment mismatch (-29004)`**: sin solución confirmada. Una posible causa es que *Client Info* diga un Mac nuevo y *User Agent* uno de 2016 (`CFNetwork/808.1.4`). Un arreglo publicado en [SideStore #1765](https://github.com/SideStore/SideStore/issues/1765) usa los dos coherentes: *Client Info* `<MacBookPro17,1> <Mac OS X;27.2.1;26B131> <com.apple.AuthKit/1 (com.apple.akd/1.0)>` y *User Agent* `akd/1.0 CFNetwork/3896.200.61 Darwin/27.2.0`. No está probado aquí. Si sigue fallando, usa el plan B.

**Plan B: instalar SocialLite con iloader desde el PC.** iloader inicia sesión con tu Apple ID aunque SideStore no pueda. Con el iPhone conectado y seleccionado en iloader → **Import IPA** → elige `SocialLite.ipa` (descárgala antes en el PC desde el enlace fijo) → espera *Sign & Install App* en verde. La desventaja: no se renueva sola. Cada 7 días conecta el cable y repite **Import IPA** con el mismo archivo; los ajustes y la sesión de Instagram se mantienen. SideStore puede quedar instalada para reintentar cuando la corrijan, pero ocupa uno de los 3 espacios de apps; si no la usas, bórrala.

**Cada semana:** con WireGuard encendida y Wi-Fi, SideStore renueva en segundo plano. Para ir a la segura, ábrelo una vez por semana → **My Apps** → **Refresh All**. Ahí mismo se ven los días que le quedan a cada app.

**Para actualizar SocialLite** cuando haya una versión nueva: descarga de nuevo el enlace fijo e instálalo encima desde **My Apps → +** (o con **Import IPA** en iloader, si usas el plan B).

**Si la renovación falla:**

- Revisa que estén encendidos el Wi-Fi y el túnel de WireGuard (y *Start EMProxy* en SideStore), y apaga cualquier bloqueador de anuncios por DNS.
- Cierra y vuelve a abrir SideStore y WireGuard.
- Si sigue fallando, rehaz la llave con el cable: en iloader → **Delete Stored Pairing**, acepta *Confiar* en el iPhone → **Manage Pairing File** → **Place**. La llave puede vencer al actualizar o restablecer el iPhone, y a veces sin razón aparente.
- Hay un reporte abierto de un error de SideStore en iOS 26.4.1 (*could not determine the device's UDID*) que no se arregla rehaciendo la llave. Si te pasa, usa Sideloadly (sección 3.4) mientras lo corrigen.

### 3.3 Configurar el iPhone (después de la primera instalación)

1. *Ajustes → Privacidad y seguridad → **Modo de desarrollador*** → activar y reiniciar. Esta opción aparece recién después de instalar la primera app así.
2. *Ajustes → General → **VPN y gestión de dispositivos*** → tu Apple ID → **Confiar**.
3. Abre SocialLite e inicia sesión en Instagram. La sesión queda guardada solo dentro de la app.

### 3.4 Camino alternativo: Sideloadly

1. Además de iTunes, instala **iCloud** de la web de Apple (si ya lo tienes y no es de Microsoft Store, sirve) y **Sideloadly** desde <https://sideloadly.io>.
2. Conecta el iPhone por cable, desbloquéalo y acepta **Confiar en este computador**.
3. Abre Sideloadly. Arriba debe aparecer tu iPhone.
4. Arrastra `SocialLite.ipa` a la ventana.
5. Escribe tu **Apple ID** (se recomienda una cuenta secundaria, solo para esto) y presiona **Start**. Ingresa la contraseña y el código de verificación si te los pide.
6. La primera vez, configura el iPhone (sección 3.3).

**Renovar cada 7 días:**

- **A mano:** conecta el cable y vuelve a instalar el mismo `.ipa` con el mismo Apple ID. Los ajustes y la sesión se mantienen.
- **Automático:** en Sideloadly activa el *auto-refresh* y déjalo abierto en el PC, con el iPhone en la misma red Wi-Fi. En iTunes, con el iPhone conectado, activa *Sincronizar con este iPhone por Wi-Fi*.

---

## 4. Notificaciones de mensajes

La app no recibe notificaciones push: eso requiere una cuenta de desarrollador pagada. La solución es usar la app oficial solo como "timbre":

1. En la **app oficial de Instagram**: *Configuración → Notificaciones*. Deja activas solo las de **Mensajes**.
2. En **Atajos → Automatización → Nueva automatización → App** → elige **Instagram** → marca **Se abre** → **Ejecutar inmediatamente**. Como acción, agrega **Abrir URL** con `sociallite://inbox`.

Cuando toques una notificación, Instagram se abrirá un instante y saltará a SocialLite, directo a Mensajes.

## 5. Cerrar la puerta trasera de Safari (opcional, con advertencia)

*Ajustes → Tiempo en pantalla → Restricciones de contenido y privacidad → Restricciones de contenido → Contenido web → Limitar sitios web para adultos → Nunca permitir → agregar `instagram.com`*.

> **Ojo:** la restricción de Tiempo en pantalla se aplica a WebKit, el mismo motor que usa SocialLite. Es probable que también bloquee instagram.com **dentro de SocialLite**. Pruébalo justo después de activarla. Si SocialLite muestra una página de "restringido", quita instagram.com de la lista. En ese caso, cerrar la sesión de Instagram en Safari es la alternativa más débil. No pude comprobarlo sin un iPhone real.

---

## 6. La extensión (Firefox, Chrome, Edge y Brave)

Descárgala desde **Actions → sociallite-extension →** la ejecución más reciente con ✔ → **Artifacts**.

### Chrome, Edge y Brave

1. Descarga **sociallite-chromium** y descomprímelo en una carpeta que no vayas a borrar, por ejemplo `Documentos\SocialLite-extension`. Dentro debe estar `manifest.json`.
2. Abre `chrome://extensions` (o `edge://extensions` o `brave://extensions`).
3. Activa **Modo de desarrollador** (arriba a la derecha) → **Cargar descomprimida** → elige esa carpeta.
4. Fija el ícono en la barra para ver el tiempo del día y los ajustes.

Chrome puede mostrar una advertencia sobre la clave `browser_specific_settings`: es la configuración de Firefox y no afecta a Chrome. Si mueves o borras la carpeta, la extensión deja de funcionar.

### Firefox

- **De prueba (hasta cerrar Firefox):** descarga **sociallite-firefox** y descomprímelo para obtener `sociallite-firefox.xpi`. Luego ve a `about:debugging` → **Este Firefox** → **Cargar complemento temporal…** → elige el `.xpi`.
- **Permanente:** Firefox solo instala de forma permanente las extensiones firmadas por Mozilla. La firma es gratis y no publica nada. Entra a <https://addons.mozilla.org/developers/> → **Enviar un nuevo complemento** → **En tu propio sitio** (no listado) → sube el `.xpi`. Mozilla te devuelve un `.xpi` firmado, que se instala arrastrándolo a Firefox.
- **Permiso del sitio:** en Manifest V3, Firefox puede dejar el acceso a instagram.com como opcional. Si el filtro no actúa, ve a `about:addons` → SocialLite → **Permisos** y activa *www.instagram.com*.

### Borrar los datos de la extensión

Los datos de la extensión (preferencias y contadores del día) se borran al quitarla. La sesión de Instagram y la lista de publicaciones vistas hoy son datos del sitio: se borran desde el candado de la barra de direcciones → *Borrar datos del sitio* (o las *Cookies y datos del sitio* del navegador).

---

## 7. Privacidad

- La app y la extensión no hacen peticiones de red propias y no tienen analítica ni SDKs. Puedes comprobarlo buscando en el código: en `shared/`, `extension/` e `ios/` no aparecen `fetch`, `XMLHttpRequest`, `WebSocket`, `sendBeacon` ni `URLSession`. Una prueba automática ([tests/extension.test.mjs](tests/extension.test.mjs)) revisa lo mismo en la extensión.
  ```powershell
  Select-String -Path sociallite\shared\*.js, sociallite\extension\*.js, sociallite\ios\SocialLite\Sources\*.swift -Pattern "fetch\(|XMLHttpRequest|WebSocket|sendBeacon|URLSession"
  ```
  Desde la carpeta del repositorio, ese comando no debería mostrar nada.
- Nunca lee ni guarda contraseñas, cookies, mensajes ni nombres de contactos. Las estadísticas son solo números y fechas.
- No hace nada por ti en Instagram (ni "me gusta", ni seguir, ni enviar): solo **oculta** y **redirige**.
- **Micrófono y cámara** (iPhone): solo dentro de Mensajes, para grabar audios o adjuntar una foto. La primera vez iOS te pide permiso; fuera de Mensajes la app los niega siempre. Puedes quitarlos en *Ajustes → SocialLite*.
- Lo guardado es solo: preferencias, contadores del día y los IDs de las publicaciones vistas hoy (para el tope del inicio).
- En el iPhone, *Ajustes de SocialLite → Datos → **Cerrar sesión y borrar datos*** borra la sesión de Instagram y las publicaciones vistas. El tiempo usado hoy se mantiene hasta medianoche, para que borrar no sirva para saltarse el límite. Desinstalar la app borra todo.

---

## 8. Desarrollo (si Instagram cambia su web)

Necesitas [Node.js 22](https://nodejs.org) y [Python 3](https://www.python.org). En PowerShell:

```powershell
winget install OpenJS.NodeJS.LTS
winget install Python.Python.3.12
cd $HOME\Documents\Personal-Projects\sociallite
npm install
npm test
```

Si se cuela publicidad o una sugerencia, o si Reels vuelve a aparecer:

1. Abre [`shared/filter.js`](shared/filter.js). Arriba están las listas de textos (`AD_TEXTS`, `SUGGESTED_TEXTS`, `END_MARKERS`) y las rutas. El filtro nunca usa clases CSS de Instagram, porque cambian a cada rato: solo rutas, `href`, etiquetas como `article` o `main`, y textos visibles cortos.
2. Agrega el texto nuevo (en minúsculas) y un caso en [`tests/filter.test.mjs`](tests/filter.test.mjs) con el HTML que viste.
3. `npm test` debe quedar en verde.
4. Regenera el filtro de la app: `py scripts\embed_filter.py` (escribe `ios/SocialLite/Sources/FilterScript.swift`, que no se edita a mano).
5. `git add`, `git commit` y `git push`. La CI arma una `.ipa` y una extensión nuevas. La `.ipa` nueva queda en el enlace fijo (sección 2) y se instala encima de la anterior con SideStore o Sideloadly, sin perder nada.

Para probar la extensión en Chromium con un Instagram simulado (sin conectarse al real):

```powershell
py scripts\build_extension.py
npm install --no-save playwright
npx playwright install chromium
node tests\e2e\chromium.cjs dist\extension
```

### Qué hay en esta carpeta

```
sociallite/
├─ shared/filter.js          núcleo del filtro (único, sin dependencias, ES2019)
├─ extension/                manifest, content.js, habits.js, popup e íconos
├─ ios/project.yml           proyecto de Xcode descrito en texto (XcodeGen)
├─ ios/SocialLite/Sources/   app de iPhone en SwiftUI
├─ tests/                    pruebas (node:test + jsdom) y la prueba en Chromium
├─ scripts/                  embed_filter.py, build_extension.py y make_icons.py
├─ README.md
└─ DECISIONES.md             decisiones de diseño y diferencias con la especificación
```

---

## 9. Solución de problemas

| Problema | Qué hacer |
|---|---|
| La CI quedó en rojo en **Pruebas del filtro** | Falló una prueba: corre `npm test` en el PC y mira cuál. |
| Rojo en **FilterScript.swift igual a shared/filter.js** | Editaste `filter.js` sin regenerar: `py scripts\embed_filter.py`, commit y push. |
| Rojo en **Compilar** | Error de Swift: abre el paso y busca la línea `error:`. |
| Rojo en **Autoprueba del filtro en WebKit** | El filtro no corrió bien dentro del WebView del simulador. El registro lista qué revisión falló. |
| iloader o Sideloadly no ven el iPhone | Falta *Apple Mobile Device Service*: sección 3.1. Usa un cable de datos, desbloquea el iPhone y acepta *Confiar*. |
| No aparece *Modo de desarrollador* | Aparece recién después de instalar la primera app con iloader, SideStore o Sideloadly. |
| *"SocialLite ya no está disponible"* | Venció la firma de 7 días. Con SideStore: enciende el túnel de WireGuard → SideStore → **My Apps** → **Refresh All**. Con el plan B de iloader: cable → **Import IPA** (sección 3.2). Con Sideloadly: vuelve a instalar la `.ipa` (sección 3.4). |
| Te dice que llegaste al máximo de apps | Un Apple ID gratis permite 3 apps a la vez (SideStore cuenta como una) y 10 instalaciones nuevas por semana. Borra una o espera. |
| Se cerró la sesión de Instagram | Vuelve a iniciar sesión dentro de SocialLite. El login y la verificación en dos pasos nunca se bloquean, ni con el tiempo agotado. |
| Se cuela publicidad, una sugerencia o un reel | Instagram cambió un texto: sección 8. |
| Subí el límite y sigo bloqueado | Es a propósito: subirlo rige desde mañana. Bajarlo aplica de inmediato. |
| Instagram se ve como computador o dice "navegador no compatible" | Recarga desde *Ajustes → Datos → Recargar Instagram*. Si sigue, avisa: puede que haya que ajustar `applicationNameForUserAgent` en `InstagramWebView.swift`. |
| No puedo grabar audios en un chat | Necesitas la versión 1.0 (2) o posterior: reinstala la `.ipa` más reciente. La primera vez que grabes, acepta el permiso del micrófono. Si lo negaste: *Ajustes → SocialLite → Micrófono*. |
| La extensión no hace nada en Firefox | Activa el permiso de *www.instagram.com* (sección 6). |
