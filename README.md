# VG Boutique — 2 apps

- **cliente/** → "VG Boutique": catálogo para las clientas (pedido por WhatsApp).
- **admin/** → "VG Admin": solo para tu hermana (con contraseña). Sube prendas, fotos, precios y stock.

Todo se guarda en Firebase (plan gratuito), así que lo que cambie la admin aparece al instante en la app de las clientas.

## 1. Crear el proyecto Firebase (una sola vez)
1. Entra a https://console.firebase.google.com con una cuenta de Google → **Crear proyecto** (nombre: `vg-boutique`; puedes desactivar Google Analytics).
2. **Compilación → Firestore Database → Crear base de datos** → modo *producción* → elige una región (ej. `nam5`).
3. **Compilación → Authentication → Comenzar → Correo/contraseña → Habilitar**. En la pestaña *Usuarios* → **Agregar usuario**: el correo y contraseña de tu hermana.
4. **Configuración del proyecto (⚙️) → Tus apps → ícono Web `</>`** → registra la app (cualquier nombre) → copia los valores de `firebaseConfig` y pégalos en **`firebase-config.js`** (en la raíz de este proyecto).
5. **Firestore → pestaña Reglas**: pega el contenido de **`firestore.rules`**, cambiando `CORREO_DE_TU_HERMANA@gmail.com` por el correo del paso 3 → **Publicar**.

## 2. Generar los APK
1. Sube todo el proyecto a un repositorio de GitHub (rama `main`).
2. En **Actions → Construir APKs** espera unos 8 minutos.
3. En *Artifacts* descarga **vg-cliente-apk** y **vg-admin-apk**.
4. Instala `vg-admin-apk` en el celular de tu hermana y `vg-cliente-apk` en los de las clientas (o compártelo por WhatsApp).

## 3. Primer uso
Abre **VG Admin**, entra con el correo y contraseña, y toca **Cargar las 15 prendas iniciales**. Quedan ocultas; ponle precio y stock a cada una y activa *Mostrar en el catálogo*.

## Notas
- Las fotos se reducen a ~600 px y se guardan dentro de Firestore (así no hace falta el plan de pago de Firebase Storage). Alcanza de sobra para cientos de prendas.
- Para cambiar el número de WhatsApp, edita `WHATSAPP` en `firebase-config.js` y vuelve a compilar.
