# Cortesuki Barber Shop

Página para reservar turnos: el cliente elige servicio, día y horario, transfiere por **Mercado Pago** y le avisa al dueño por WhatsApp o mail. El dueño administra todo desde un panel protegido con usuario y contraseña.

## Archivos

- `index.html`: la página completa.
- `firestore.rules`: reglas de seguridad de la base de datos.

## Qué puede hacer el administrador

Solo un usuario registrado como administrador puede: abrir o cerrar la barbería (se actualiza al instante para todos), cambiar los precios, cargar el alias de Mercado Pago y marcar turnos ocupados o libres. Los clientes solo pueden ver y reservar.

## Puesta en marcha

1. Creá un proyecto en [Firebase](https://console.firebase.google.com).
2. **Authentication** > Método de acceso: activá *Correo electrónico/contraseña*. En *Configuración > Acciones del usuario*, desactivá *Habilitar creación (registro)* para que nadie más pueda crear cuentas.
3. **Authentication** > Usuarios: agregá el usuario administrador (mail y contraseña) y copiá su **UID**.
4. **Firestore Database**: creá la base de datos. Creá una colección `admins` con un documento cuyo ID sea el UID del paso 3 (con cualquier campo, por ejemplo `admin: true`).
5. **Firestore Database** > Reglas: pegá el contenido de `firestore.rules` y publicá.
6. **Configuración del proyecto** > Tus apps > Web: copiá la configuración y pegala en `FB` al principio del script de `index.html`.
7. **Authentication** > Configuración > Dominios autorizados: agregá `TU-USUARIO.github.io`.
8. Subí los archivos a un repositorio de GitHub y activá **Settings > Pages** (rama `main`, carpeta raíz).

Entrá desde el menú (☰) > Administrador con el mail y la contraseña del paso 3.

## Modo de prueba

Si `FB` queda vacío, la página se abre igual pero no guarda nada y el acceso de administrador queda desactivado.
