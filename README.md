# LanzAct

Launcher para abrir de una sola vez el editor, la terminal y el navegador de un proyecto. Lo hice porque estaba abriendo siempre las mismas aplicaciones al empezar a trabajar.

## Uso

Python 3.7 o superior, sin dependencias externas.

```bash
python LanzAct.py --list
```

La primera ejecución crea `~/.config/proyecto_lanzact/proyecto.json`. Editá ese archivo con tus proyectos y rutas. Por ejemplo:

```json
{
  "web": {
    "editor": "code ~/web",
    "terminal": "~/web",
    "browser": ["http://localhost:3000"]
  }
}
```

```bash
python LanzAct.py web
python LanzAct.py --list
python LanzAct.py --config
```

Cada clave es opcional. El launcher usa el editor y emulador de terminal disponibles en el sistema; algunos comandos dependen de tu configuración. Usá solo comandos que conozcas.
