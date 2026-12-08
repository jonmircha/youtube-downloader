# MEMORY.md — dónde nos quedamos

Estado, pendientes y decisiones del descargador, cada decisión con su fecha y su porqué. La regla vive en `CLAUDE.md`; aquí, la razón por la que existe. Lo que se lee en el código no se copia aquí.

---

## Estado a 2026-12-08

- **El código no cambia desde el 2026-10-02**; desde entonces solo se ha tocado la documentación. El repositorio es público, [jonmircha/youtube-downloader](https://github.com/jonmircha/youtube-downloader), con `main` como única rama.
- **La carpeta vive en `~/Sync/My/Taller/japps/youtube-downloader`.** Es su tercera ubicación: nació en `~/Sync/My/Taller/youtube-downloader` (2026-07-31) y el 2026-11-17 ya estaba en `~/Sync/My/Taller/github/youtube-downloader`.
- **El `.venv` está roto por la última mudanza**: sus ejecutables apuntan a `Taller/github/youtube-downloader/.venv/bin/python3.14`. No hay que arreglarlo a mano: al primer doble clic, el launcher lo detecta y corre `setup.command` para rehacerlo.
- **`yt-dlp` se actualizó por última vez el 2026-11-17**, la fecha de `.venv/.ultima_actualizacion`. El `.venv` usa Python 3.14.

---

## Pendientes

- [ ] **Probar el flujo completo tras la mudanza**: doble clic en `youtube_downloader.command`, que repare el `.venv` y que baje un MP3 y un MP4.
- [ ] **El repositorio no tiene descripción en GitHub.**

---

## Decisiones

### `2026-07-31` · Una herramienta de doble clic, no un comando

El primer commit ya traía los dos `.command`: quien lo usa no abre la terminal. Por eso todo el diseño gira alrededor de la ventana de Terminal que abre macOS: cuándo se cierra sola, cuándo espera y cómo se repara el entorno sin pedir nada.

### `2026-10-02` · Si algo falla, la ventana se queda abierta

El script salía con código 0 aunque la descarga fallara, y la ventana se cerraba antes de poder leer el error. Desde entonces `descargar_mp3()` y `descargar_mp4()` devuelven `bool` y `main()` sale con 1 si fallan. La regla está en `CLAUDE.md`, en «Contrato de exit code».

### `2026-10-02` · Las advertencias de `yt-dlp` se quedan a la vista

Se quitó `no_warnings`. Cuando YouTube deja de funcionar, las advertencias («versión con más de 90 días», «no se encontró runtime de JavaScript») son lo único que dice por qué.

### `2026-10-02` · Deno se instala con pip, dentro del `.venv`

Desde noviembre de 2025, YouTube exige `yt-dlp-ejs` y un runtime de JavaScript. Se eligió el extra `[deno]` de `yt-dlp` porque trae Deno como paquete de pip: no depende de Homebrew ni de que el usuario instale algo más.

### `2026-10-02` · `yt-dlp` se actualiza solo, una vez al día

YouTube cambia seguido y las versiones viejas dejan de funcionar, pero `setup.command` instalaba sin `--upgrade` y nunca actualizaba. Ahora el launcher actualiza una vez al día. Antes comprueba que PyPI responda: sin conexión, `pip install --upgrade` termina con código 0 sin actualizar nada, y la marca del día quedaría puesta en falso.

### `2026-10-02` · `setup.command` no cierra la ventana cuando lo llama el launcher

Al reparar un `.venv` roto, `setup.command` cerraba con `osascript` la ventana de Terminal, que es la misma del launcher, y el descargador nunca corría. El launcher lo llama con `DESDE_LAUNCHER=1` y, en ese caso, termina sin pausar ni cerrar. Con doble clic se comporta como siempre.

### `2026-10-02` · Directo en `main`, sin ramas ni PRs

Es un proyecto pequeño y solo lo toca Jonathan.

### `2026-12-08` · El push lo hace Jonathan

`CLAUDE.md` decía «haz commit y push directamente en `main`», y eso chocaba con su regla general: el commit, solo cuando él lo pide, y el push lo hace siempre él. Se corrigió esa línea.

### `2026-12-08` · Los enlaces del README, relativos

Los cinco enlaces a los archivos del proyecto apuntaban con `file:///` a su primera ubicación (`~/Sync/My/Taller/youtube-downloader/`): no abrían en GitHub y se rompieron en la Mac con la primera mudanza. Como rutas relativas funcionan en los dos lados y sobreviven a cualquier mudanza.
