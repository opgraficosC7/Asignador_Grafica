# Asignador de tareas (web, con cuenta de Google)

App web estática para alojar en **GitHub Pages**. Cada persona ingresa con su cuenta de Google y sus datos
(personas, tareas, reglas) se guardan en su cuenta, así que los ve igual desde cualquier computadora o celular.
También sigue guardando una copia en el navegador.

Archivos: `index.html` (la app), `firebase-config.js` (tus datos de Firebase), `firestore.rules` (reglas de seguridad),
`.github/workflows/pages.yml` (publicación automática).

## 1. Crear el proyecto en Firebase (gratis)
1. Entrá a https://console.firebase.google.com con tu cuenta de Google y elegí **Agregar proyecto**. Podés desactivar Google Analytics.
2. **Build > Authentication > Comenzar > Google > Habilitar**. Elegí un correo de asistencia y guardá.
3. **Build > Firestore Database > Crear base de datos** (modo producción; elegí una región, por ejemplo `southamerica-east1`).
4. En Firestore, pestaña **Reglas**: pegá el contenido de `firestore.rules` y **Publicar**.

## 2. Obtener los datos de la app web
1. En **Configuración del proyecto** (engranaje) > **General** > **Tus apps** > icono `</>` (Web). Registrá la app con cualquier nombre.
2. Copiá los valores de `firebaseConfig` y pegalos en `firebase-config.js`.

## 3. Subir a GitHub y publicar
1. Creá un repositorio en GitHub y subí todos estos archivos a la rama `main` (incluida la carpeta `.github`).
2. En el repositorio: **Settings > Pages > Build and deployment > Source: GitHub Actions**.
3. Al terminar el workflow (pestaña **Actions**), la app queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## 4. Autorizar el dominio (imprescindible)
En Firebase: **Authentication > Settings > Authorized domains > Add domain** y agregá `TU-USUARIO.github.io`.
Sin esto, el botón de Google muestra un error de dominio no autorizado.

## Notas
- Las claves de `firebase-config.js` pueden ser públicas. Lo que protege los datos son las reglas de Firestore: cada cuenta solo accede a su documento `users/<su uid>`.
- Quien ingrese con otra cuenta de Google verá su propio espacio vacío (no los datos de otra persona). Si querés que varias personas compartan los mismos datos, hay que cambiar el modelo (decímelo y lo armo).
- Para limitar quién puede entrar, en Authentication podés usar *bloqueo de registro* o ajustar las reglas con una lista de correos.
- Si editás desde dos dispositivos a la vez, gana el último cambio guardado.
- Plan gratuito de Firebase (Spark): sobra para este uso.
