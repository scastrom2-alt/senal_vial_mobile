# Requerimientos — Señal Vial

## Requerimientos funcionales
- **RF-28 (Alta):** Permitir iniciar y cerrar sesión con correo y contraseña; bloquear pantallas internas si no hay sesión activa.
- **RF-29 (Alta):** Mostrar la lista de señales desde la base de datos y abrir el detalle de cualquiera de ellas.
- **RF-30 (Media):** Permitir crear una señal nueva desde un formulario con validación y guardarla en la nube.
- **RF-31 / RF-32 (Alta):** Abrir la cámara real, tomar una foto, mostrar vista previa y asociarla a la señal o inspección.
- **RF-33 / RF-43 (Alta):** Escanear un código QR con la cámara para encontrar la señal correspondiente.
- **RF-34 (Alta):** Guardar una inspección vinculada a una señal, registrando fecha/hora, técnico y campos obligatorios.
- **RF-35 (Alta):** Seleccionar el estado de conservación desde opciones controladas (Bueno, Regular, Malo).
- **RF-37 (Media):** Guardar observaciones técnicas y recomendaciones en la inspección.
- **RF-45 (Media):** Mostrar el historial de inspecciones de una señal, ordenadas de la más reciente a la más antigua.

## Requerimientos no funcionales
- **RNF-01:** Mostrar mensajes entendibles ante error de clave, QR desconocido, cámara sin permiso, falla de red o falta de conexión.
- **RNF-02:** Evitar envíos duplicados al presionar varias veces el botón guardar y validar campos obligatorios.
- **RNF-03:** Mantener credenciales, claves privadas y archivos de firma fuera del control de versiones.