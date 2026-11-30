# Diseño de Pantallas y Experiencia — Señal Vial

## Identidad visual
- **Colores:** Amarillo vial y negro/gris oscuro para alto contraste en terreno, con fondo claro para lectura fácil al sol.
- **Estilo:** Botones grandes y fáciles de tocar con una mano, avisos claros de carga, error y éxito.

## Flujo y estados de pantallas
1. **Login:** Campos de correo y contraseña, botón "Ingresar", mensaje claro si hay error y bloqueo de entrada si no hay sesión.
2. **Menú técnico:** Saludo con el correo del técnico y tres acciones claras: "Ver señales", "Escanear QR" y "Cerrar sesión".
3. **Listado de señales:** Lista con código (ej. `SIG-0001`), tipo y estado actual. Muestra ícono de carga mientras busca datos, mensaje si está vacío y botón para agregar señal nueva.
4. **Crear señal:** Formulario con validaciones de campos obligatorios y botón bloqueado mientras guarda para evitar duplicados.
5. **Escáner QR:** Vista de cámara en vivo, aviso si el permiso de cámara fue denegado (con opción para reintentar) y mensaje claro si el QR no existe.
6. **Ficha de señal:** Datos completos de la señal, botón "Registrar inspección" y sección de historial ordenado desde la revisión más reciente.
7. **Formulario de inspección:** Selector cerrado de estado (`Bueno`, `Regular`, `Malo`), campo de observación, campo de recomendación, botón para abrir cámara, vista previa de la foto y botón "Guardar inspección".