# Fat-Ale

App para seguir una semana estilo Scarsdale: menú con opciones, registro de comidas, "no cumplí" con estadísticas, agua, levotiroxina, peso (en libras o kilos, propio y de otra persona) y período.

La app es una página HTML (`www/index.html`) empaquetada como APK de Android con [Capacitor](https://capacitorjs.com).

## Cómo se arma el APK

No hace falta instalar nada en la compu. Cada vez que subís un cambio a la rama `main`, GitHub Actions arma el APK solo:

1. Entrá a la pestaña **Actions** del repo y esperá a que termine **Armar APK** (tarda unos 5 minutos).
2. Andá a **Releases** → **Fat-Ale (última versión)** y descargá `Fat-Ale.apk` desde el celular.
3. Abrí el archivo. Android va a pedir permiso para instalar apps de origen desconocido: aceptalo para el navegador o el gestor de archivos que usaste.

También podés lanzarlo a mano desde **Actions → Armar APK → Run workflow**.

## Cambiar la app

Toda la app está en `www/index.html`. Editás ese archivo, hacés commit en `main` y sale un APK nuevo. Al instalarlo encima del anterior, los datos se conservan.

## Actualizaciones desde la app

Al abrir el APK, la app se fija si hay una versión más nueva publicada y te pregunta si querés actualizar:

- **Si solo cambió `www/index.html`** (lo más común), baja la página nueva y se recarga sola, sin reinstalar.
- **Si cambió algo nativo** (plugins, ícono, firma, workflow), baja el APK dentro de la app y abre el instalador de Android: hay que tocar **Instalar** y después **Abrir**. Android no deja que una app se instale sola.

El workflow anota en la app el número de versión y una huella de la parte nativa, y publica el `index.html` junto al APK en el release.

## Firma del APK

Android solo deja instalar una versión nueva encima de la anterior si las dos están firmadas con la misma llave. La llave está en `firma/debug.keystore` y el workflow la usa siempre. **No la borres ni la cambies**: si cambia, el celu va a decir "No se instaló la app debido a un conflicto con un paquete" y habría que desinstalar (perdiendo los datos). El repositorio es público, así que la llave también se puede ver: instalá la app solo desde el link de siempre. Cada APK lleva además un número de versión mayor que el anterior (`1.N`, donde N es el número de ejecución del workflow).

## Datos

En el APK los datos se guardan en el celular (almacenamiento local de la app). No hay versión web. Si desinstalás la app, se borran.

**Ajustes** (en el menú de abajo) junta los avisos, la fecha de inicio, la copia de seguridad y **Empezar de cero**, que borra todo lo cargado y deja la app como recién instalada. Antes pregunta y ofrece guardar una copia. Si pasan dos semanas sin guardar una copia, aparece un punto sobre Ajustes y sobre Copia de seguridad, hasta que se guarda una.

En almuerzo y cena, elegir una opción para hoy o más adelante no cuenta como cumplido: queda "elegida" hasta tocar "Cumplí", "Con cambios" o "No cumplí". En un día que ya pasó cuenta directo.

## Armarlo en la compu (opcional)

Requiere Node 22, JDK 21 y Android SDK.

```bash
npm install
npx cap add android
npm run build:apk
# APK en android/app/build/outputs/apk/debug/app-debug.apk
```

## Ícono

El ícono (un plato balanceado con tenedor sobre fondo berenjena) está en `icono/`. Los SVG son los originales (`fg.svg` es el frente, `bg.svg` el fondo y `c.svg` el ícono completo) y `icono/res` tiene los PNG para Android en todos los tamaños. El workflow los copia al proyecto Android antes de compilar.

## Consultas

En **Hoy**, la tarjeta "¿Dudas con una comida?" abre el chat de consultas (una página de Claude con el contexto del plan: reglas, prohibidos, límites, levotiroxina y el menú). En el APK se abre en una ventana dentro de la app con `@capacitor/browser`, que usa la sesión de Claude iniciada en Chrome del celu. No usa claves de API.
