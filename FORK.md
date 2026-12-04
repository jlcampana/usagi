# Fork jlcampana/usagi

Usagi ([codeberg.org/brettchalupa/usagi](https://codeberg.org/brettchalupa/usagi)) con parches propios, para [usagi-core](https://github.com/jlcampana/usagi-core) y [gamefroot.clon](https://github.com/jlcampana/gamefroot.clon).

## Ramas y versiones

- `main`: copia sin cambios del `main` de Usagi.
- `parches/v<versión>`: la versión oficial más los parches, un commit cada uno:
  1. música de tracker `.xm` y `.mod` (`src/vfs.rs`);
  2. un jugador por mando: `input.held/pressed/released(acción, mando)` e `input.gamepads()`;
  3. la versión del fork (`<versión>-pN`) y las plantillas de exportación descargadas de **estas** releases (`DEFAULT_TEMPLATE_BASE` en `src/templates.rs`);
  4. cambiar los controles desde Lua (para un menú de pausa propio, con `pause_menu = false`): `input.bindings()`, `input.set_key_overrides()`, `input.set_pad_overrides()`, `input.captured_key()`, `input.captured_button()` e `input.start_pressed()` (`src/session.rs`, `register_remap_api`).

Al llevar guion, la versión se trata como *prerelease*: `usagi update` no se ejecuta, así que no sustituye el binario con parches por el oficial.

## Sacar una release

Se sube una etiqueta `v<versión>-pN` y `.github/workflows/release.yml` compila Linux (x86_64, aarch64), Windows, macOS y web (wasm), y lo publica en Releases. `usagi export` descarga de ahí sus plantillas, así que los juegos exportados (también la web que va dentro del APK de Android) llevan los parches.

```sh
git switch parches/v1.3.3
git tag v1.3.3-p2 && git push origin v1.3.3-p2
```

## Pasar a una versión nueva de Usagi

```sh
git fetch upstream --tags
git switch -c parches/v1.4.0 parches/v1.3.3
git rebase --onto v1.4.0 v1.3.3     # resolver conflictos si los hay
# poner version = "1.4.0-p1" en Cargo.toml y Cargo.lock
git push -u origin parches/v1.4.0
git tag v1.4.0-p1 && git push origin v1.4.0-p1
git push origin upstream/main:main  # opcional: poner al día el main del fork
```
