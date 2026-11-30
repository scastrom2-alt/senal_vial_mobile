# Modelo de Datos — Señal Vial

## Colección `senaleticas`
- `id` (texto): identificador único de la señal (ej. `SIG-0001`).
- `codigoQR` (texto): valor leído en el QR que resuelve el identificador de la señal (sin datos personales).
- `nombreTipo` (texto): nombre o tipo de señal.
- `descripcion` (texto): detalle de la señal.
- `ubicacionTexto` (texto): referencia de ubicación en terreno.
- `estadoActual` (texto): `Bueno`, `Regular` o `Malo`.
- `fechaInstalacion` (fecha/texto opcional): fecha de instalación si aplica.
- `activa` (booleano): indica si la señal está activa.

## Colección `inspecciones`
- `id` (texto): identificador de la inspección.
- `senaleticaId` (texto): ID de la señal inspeccionada.
- `tecnicoUid` (texto): ID del técnico autenticado.
- `tecnicoEmail` (texto): correo del técnico autenticado.
- `fechaHora` (fecha/hora): momento en que se registra la inspección.
- `estadoConservacion` (texto): `Bueno`, `Regular` o `Malo`.
- `observacion` (texto): observación registrada.
- `recomendacion` (texto): recomendación registrada.
- `fotoUrl` o `fotoPath` (texto): referencia de la fotografía en Firebase Storage.
- `latitud` / `longitud` (número opcional): coordenadas si se capturan.

## Reglas de seguridad
- Solo usuarios autenticados pueden leer y escribir según corresponda.
- No se guardan contraseñas en la base de datos ni archivos secretos en el repositorio.