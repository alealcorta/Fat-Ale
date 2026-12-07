# Fat-Ale

App para seguir una semana estilo Scarsdale: menú con opciones, registro de comidas, "no cumplí" con estadísticas, agua, levotiroxina, peso (en libras o kilos, propio y de otra persona), período y lista de compras.

La app es una página HTML (`www/index.html`) empaquetada como APK de Android con [Capacitor](https://capacitorjs.com).

## Cómo se arma el APK

No hace falta instalar nada en la compu. Cada vez que subís un cambio a la rama `main`, GitHub Actions arma el APK solo:

1. Entrá a la pestaña **Actions** del repo y esperá a que termine **Armar APK** (tarda unos 5 minutos).
2. Andá a **Releases** → **Fat-Ale (última versión)** y descargá `Fat-Ale.apk` desde el celular.
3. Abrí el archivo. Android va a pedir permiso para instalar apps de origen desconocido: aceptalo para el navegador o el gestor de archivos que usaste.

También podés lanzarlo a mano desde **Actions → Armar APK → Run workflow**.

## Cambiar la app

Toda la app está en `www/index.html`. Editás ese archivo, hacés commit en `main` y sale un APK nuevo. Al instalarlo encima del anterior, los datos se conservan.

## Datos

En el APK los datos se guardan en el celular (almacenamiento local de la app). No se sincronizan con la versión web de Claude. Si desinstalás la app, se borran.

## Armarlo en la compu (opcional)

Requiere Node 22, JDK 21 y Android SDK.

```bash
npm install
npx cap add android
npm run build:apk
# APK en android/app/build/outputs/apk/debug/app-debug.apk
```
