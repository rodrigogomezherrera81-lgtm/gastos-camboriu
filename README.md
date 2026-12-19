# Gastos del viaje a Camboriú

Aplicación estática para registrar gastos en pesos argentinos y reales. El presupuesto convierte directamente ARS ↔ BRL con una cotización editable de referencia del Banco Nación.

## Publicar en GitHub Pages

1. Subí todos los archivos de esta carpeta a la raíz de un repositorio público.
2. En GitHub, abrí **Settings → Pages**.
3. En **Build and deployment**, elegí **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. En Supabase, agregá la URL de GitHub Pages del repositorio en **Authentication → URL Configuration → Redirect URLs** y establecela también como **Site URL**. La app usa la URL actual automáticamente para confirmaciones de cuenta y recuperación de contraseña.

La URL de un repositorio de proyecto tiene esta forma: `https://USUARIO.github.io/REPOSITORIO/`.

La aplicación usa Supabase para cuentas y gastos. GitHub Pages solo aloja los archivos estáticos.
