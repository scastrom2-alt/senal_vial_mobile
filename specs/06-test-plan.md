# Plan de Pruebas — Señal Vial

| ID | Qué se prueba | Qué debe pasar | Estado |
| :--- | :--- | :--- | :--- |
| **TC-01** | Ingreso con cuenta válida | Entra al menú principal y mantiene la sesión activa. | Pendiente |
| **TC-02** | Ingreso con clave mala | Muestra mensaje de error y no deja entrar. | Pendiente |
| **TC-03** | Abrir pantalla interna sin sesión | Redirige al login o bloquea el acceso. | Pendiente |
| **TC-04** | Ver lista de señales | Carga las señales reales guardadas en Firestore. | Pendiente |
| **TC-05** | Escanear QR válido | Abre la ficha de la señal que corresponde a ese QR. | Pendiente |
| **TC-06** | Escanear QR desconocido | Avisa que el código no existe sin cerrar ni pegar la app. | Pendiente |
| **TC-07** | Negar permiso de cámara | Explica que falta permiso y permite volver atrás o reintentar. | Pendiente |
| **TC-08** | Sacar foto con la cámara | Abre la cámara real, toma la foto y muestra vista previa. | Pendiente |
| **TC-09** | Guardar inspección con foto | Guarda los datos en Firestore y sube la foto a Storage. | Pendiente |
| **TC-10** | Ver historial de una señal | Muestra las inspecciones de esa señal de más nueva a más vieja. | Pendiente |
| **TC-11** | Guardar sin internet | Muestra error de conexión y no dice que se guardó. | Pendiente |
| **TC-12** | Instalar APK release | Se instala en celular Android y funciona el flujo completo. | Pendiente |