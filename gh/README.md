# Control de gastos (con cuentas y APK)

App web que se empaqueta como APK de Android. Cada persona entra con su correo y contraseña y solo ve sus propios datos.

## Puesta en marcha
1. **Supabase** (gratis, supabase.com): crea un proyecto. En *SQL Editor* ejecuta `supabase.sql`.
   En *Authentication > Providers > Email* desactiva «Confirm email» (así no hace falta enlace de confirmación).
2. En *Project Settings > API* copia la **URL** y la clave **anon public** y pégalas en `www/config.js`.
3. **GitHub**: crea un repositorio y sube todo el contenido de esta carpeta (incluida `.github`).
4. En la pestaña **Actions** se ejecuta «Compilar APK» (o lánzalo con *Run workflow*). Al terminar, descarga el archivo `control-gastos-apk` de la sección *Artifacts*.
5. Pasa el `app-debug.apk` al móvil Android e instálalo (hay que permitir «instalar apps de origen desconocido»).
6. Cada persona abre la app, pulsa **Crear cuenta** con su propio correo y contraseña.

## PC y iPhone
Publica la carpeta `www` con GitHub Pages (Settings > Pages) o Netlify y abre la web desde el navegador. En iPhone: Safari > Compartir > *Añadir a pantalla de inicio*. (Un APK no se puede instalar en iPhone.)

## Pasar tus datos desde la versión de Claude
En la versión anterior: sección 1 > «Copia de seguridad» > «Mostrar copia», copia el texto. En esta app, tras entrar: sección 1 > pega el texto > «Importar».

## Privacidad
Las reglas de `supabase.sql` impiden que una cuenta lea datos de otra desde la app. Ojo: quien administra el proyecto de Supabase puede ver las tablas desde su panel. Si queréis privacidad total entre vosotros, que cada uno cree su propio proyecto de Supabase (gratis) y use su propia APK con su `config.js`.

## Notas
- Hace falta conexión a internet (inicio de sesión y librerías).
- La APK es «debug» (firmada con clave de pruebas): sirve para uso personal. Para publicarla en Google Play habría que firmarla como «release».
