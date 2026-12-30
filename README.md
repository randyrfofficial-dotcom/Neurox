# Neurox

Código fuente de Neurox v0.1.0 para compilar la APK Android debug arm64 en GitHub Actions.

La fuente completa va en `source-parts/` como ZIP codificado en base64 por partes, porque el conector usado para subirla limita tamaño y binarios. El workflow verifica el SHA-256, reconstruye el ZIP, lo descomprime y compila. El ZIP contiene la fuente completa verificada, sin secretos ni `node_modules`.

- Workflow: `.github/workflows/neurox-android.yml`
- Artefacto: `Neurox-v0.1.0-debug-arm64`
- APK debug instalable para probar; no es firma de publicación.
