# Repositorio de instancias

Una carpeta por instancia dentro de `instancias/`:

    instancias/mi-instancia/
      instance.json   (obligatorio)
      fondo.png       (fondo de la ventana; png, jpg, webp o gif)
      icono.png       (icono de la barra lateral)
      mods/           (los .jar)
      config/         (opcional; tambien resourcepacks/, shaderpacks/...)

## instance.json
- `nombre`: el que se muestra
- `minecraft`: version del juego, ej. `1.20.1`
- `loader`: `forge` o `fabric`
- `version_loader`: ej. `47.4.0` (Forge) o `0.16.14` (Fabric)
- `ram_gb`: memoria para el juego

## Notas
- La carpeta mods del jugador queda igual a la del repo: lo que borres aqui se borra alli.
- GitHub no acepta por la web archivos de mas de 25 MB (usa git o GitHub Desktop, hasta 100 MB). No uses Git LFS.
- Publica solo mods cuya licencia permita redistribuirlos.
- Forge: usa Minecraft 1.13 o superior.
