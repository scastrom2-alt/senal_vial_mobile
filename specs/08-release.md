# Notas de Versión y Entrega — Señal Vial

## Versión actual
- **Versión:** `v1.0.0`
- **Plataforma:** Android

## Cómo compilar (sin exponer claves)
1. Configurar proyecto Firebase propio y colocar las credenciales locales (excluidas en `.gitignore`).
2. Configurar propiedades locales de firma (`key.properties` fuera del repositorio).
3. Generar APK de distribución: `flutter build apk --release`
4. Generar AAB firmado: `flutter build appbundle --release`

## Entregables asociados
- **APK Release:** Adjunto en GitHub Releases bajo el tag `v1.0.0`.
- **AAB Firmado:** Entregado en la plataforma del curso (sin subir la llave privada al repositorio).