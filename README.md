# Actualizaciones de PROYECTO RESURTIR

Este repositorio público aloja únicamente los instaladores de PROYECTO RESURTIR mediante GitHub Releases. No subas aquí archivos de BD, LOCALIZACION, pedidos de tiendas ni datos operativos.

## Publicar una versión

1. Genera el instalador con Inno Setup usando una versión nueva, por ejemplo `1.1.1`.
2. En GitHub, abre **Releases** y crea una publicación nueva con la etiqueta `v1.1.1`.
3. Adjunta el archivo con el nombre exacto `Instalador_PROYECTO_RESURTIR_1.1.1.exe`.
4. Escribe las notas del cambio y publica la versión.

La aplicación consulta la última versión publicada y descarga el instalador desde sus assets. El actualizador solicita permiso de administrador para instalar en Program Files y después reinicia la app.
