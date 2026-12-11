# ede-applet-taskbar

Barra de tareas con wlr-foreign-toplevel: todas las ventanas, nativas y XWayland.

Componente de EDE Desktop 3.0 (Wayland nativo sobre labwc, FLTK 1.4 parcheada, C++23).
Las normas comunes (directrices, lista de repositorios, orden de pruebas) están en el repo
`jreinaleon/ede`, carpeta `docs/`. Para trabajar en este componente basta con este fichero y
el código de este repo; consulta `docs/` solo si la tarea cruza componentes.

## Depende de

- ede-core (edelib y reglas CMake: find_package(ede-core 3.0))
- ede-panel instalado, por su SDK (find_package(ede-panel-sdk 3.0))

## Compilar

```sh
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=$PREFIX -DCMAKE_INSTALL_PREFIX=$PREFIX
cmake --build build && cmake --install build
```

Con `$PREFIX` donde están instalados FLTK parcheada y ede-core (en la VM `~/ede-work/install`, en el paquete `/opt/ede`).

## Especificación

- Excluye ede-panel, ede-desktop y ede-notify-daemon. Icono del .desktop del app_id (con caché), si no el app_id, si no el genérico.
- Botones de 175 px como máximo y títulos con «…».
- Muestra las ventanas de todos los escritorios (decisión de Jose).

## Pendiente

- Opción «solo el escritorio actual» cuando un protocolo lo permita.
- Agrupar por app_id; filtrar por salida.

## Pruebas en la VM

- ✅ Botones, activar, minimizar, restaurar, cerrar, iconos de EDE.
- 🔶 Anchura máxima de 175 px y «…».
- ⬜ Menú del clic derecho.
- ⬜ Ventana de otro escritorio: ¿cambia de escritorio?
- ⬜ xterm (XWayland).

## Normas

- Comentarios del código y mensajes de commit en inglés.
- Solo Wayland: nada de X11. Plataforma mínima: Debian 13.
- Si se cambia algo de este fichero (estado, pendientes), actualizarlo en el mismo commit.
