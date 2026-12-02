# VIctory xmem — fork

Fork de [VIctory-xmem](https://github.com/lobomfz/VIctory-xmem).

Este repositorio mantiene una copia del proyecto con estos ajustes:

- Lanzador AppImage para Linux x86_64.
- VRAM de la GPU mostrada con redondeo correcto.
- Peso del conjunto de datos calculado de forma recursiva (incluye subdirectorios).
- Perfil Series S: selección de upscaler corregida.
- Instalación desde cero: si la carpeta de destino existe, se elimina antes de clonar.
- El instalador descarga este fork.

> La instalación desde cero elimina la carpeta de destino completa.

## Aplicación

El AppImage se publica en **Releases**:

- `Victory-Launcher-x86_64.AppImage`

```sh
chmod +x Victory-Launcher-x86_64.AppImage
./Victory-Launcher-x86_64.AppImage
```

Si el sistema no tiene FUSE:

```sh
./Victory-Launcher-x86_64.AppImage --appimage-extract-and-run
```

## Documentación

La documentación, el proceso de compilación y las instrucciones del proyecto original están en el repositorio oficial:

<https://github.com/lobomfz/VIctory-xmem>

## Licencia

GPL-3.0. Consulta [LICENSE](LICENSE).
