# Contexto del Proyecto — Señal Vial

## Problema
Los técnicos que revisan señales viales en terreno suelen anotar datos o sacar fotos por separado, lo que hace que la información quede dispersa y sea difícil revisar el historial de cada señal.

## Objetivo
Crear una aplicación móvil Android para que un técnico autenticado consulte señales, las identifique mediante código QR o listado, cree señales nuevas, registre revisiones con foto y consulte su historial, guardando los datos en Firebase.

## Usuario principal
Técnico de terreno de Señal Vial (inicia sesión con su cuenta y realiza consultas y revisiones en campo).

## Alcance incluido
- Inicio y cierre de sesión con correo y contraseña.
- Listado y detalle de señales desde la nube, más creación de señales nuevas.
- Escaneo de código QR con cámara real.
- Registro de inspección (estado controlado: Bueno, Regular o Malo; observación; recomendación; foto con cámara real).
- Historial de inspecciones ordenado de la más reciente a la más antigua.
- Mensajes de error claros y material gráfico/comercial base.

## Exclusiones
- Trabajo sin conexión con cola de envíos pendientes o sincronización automática compleja.
- Generación o impresión de códigos QR dentro de la app (se usan códigos ya existentes/de prueba).
- Administración de ciclo de vida o baja de códigos QR dentro de la app.
- Pago o publicación real en Google Play Store.

## Supuestos y restricciones
- Se requiere conexión a internet para trabajar con Firebase.
- El código QR apunta al identificador de la señal y no contiene datos personales.
- Claves, contraseñas y archivos de firma nunca se suben al repositorio.