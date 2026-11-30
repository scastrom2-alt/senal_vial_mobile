# Historias de Usuario — Señal Vial

- **HU-01 (RF-28):** Como técnico, quiero iniciar y cerrar sesión con mi cuenta para acceder de forma segura a mis tareas.
  - *Criterio:* Dado que tengo cuenta válida, cuando ingreso correo y contraseña correctos, entro al menú; si me equivoco, veo un mensaje de error y no entro.
- **HU-02 (RF-29):** Como técnico, quiero ver la lista de señales y abrir su ficha para revisar sus datos antes o durante una inspección.
  - *Criterio:* Al abrir el listado, veo las señales cargadas (o aviso si no hay) y al tocar una veo su ficha.
- **HU-03 (RF-30):** Como técnico, quiero registrar una señal nueva desde el formulario para sumar activos que no estaban listados.
  - *Criterio:* Si completo los campos obligatorios válidos y guardo, la señal queda registrada y visible.
- **HU-04 (RF-33 / RF-43):** Como técnico, quiero escanear el QR de una señal con la cámara para ir directo a su ficha.
  - *Criterio:* Al leer un QR registrado se abre la ficha de esa señal; si el QR no existe, se avisa sin colgar la app.
- **HU-05 (RF-34, RF-35, RF-37, RF-31/32):** Como técnico, quiero guardar una inspección con estado, comentario, recomendación y foto para dejar respaldo real del estado de la señal.
  - *Criterio:* Al sacar foto, elegir estado (Bueno, Regular o Malo) y guardar, se crea la inspección con la foto asociada; si falla la red, se avisa el error.
- **HU-06 (RF-45):** Como técnico, quiero ver las inspecciones anteriores de una señal ordenadas de la más nueva a la más vieja para saber cómo ha cambiado.
  - *Criterio:* Al entrar al historial de una señal, veo sus inspecciones ordenadas de más reciente a más antigua.