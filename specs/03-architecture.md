# Arquitectura — Señal Vial

## Enfoque general
Aplicación Android desarrollada en Flutter y Dart, separada en capas sencillas para que la pantalla, la lógica y la comunicación con Firebase no queden mezcladas en un solo archivo.

## Organización de carpetas propuesta
- `lib/app/`: rutas/navegación y tema visual de la app.
- `lib/features/auth/`: inicio y cierre de sesión.
- `lib/features/senaleticas/`: listado, ficha de detalle y creación de señales.
- `lib/features/qr_scanner/`: lector de QR con cámara.
- `lib/features/inspecciones/`: formulario de inspección, captura de foto e historial.
- `lib/data/`: conexión con Firebase (autenticación, base de datos y almacenamiento de fotos).
- `lib/shared/`: componentes reutilizables y mensajes/validaciones comunes.

## Servicios utilizados
- **Firebase Authentication:** manejo de usuarios y sesión.
- **Cloud Firestore:** guardado de señales e inspecciones.
- **Firebase Storage:** guardado de fotografías tomadas con la cámara.
- **Cámara del dispositivo:** escaneo de QR y captura de fotos en prueba real.