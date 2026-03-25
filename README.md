# .cursor — Configuración compartida de Tailored

Repositorio centralizado con reglas y configuraciones de Cursor AI para todos los proyectos de Tailored. Al clonar o sincronizar esta carpeta dentro de un proyecto, el agente de IA adoptará automáticamente las convenciones definidas aquí.

---

## ¿Cómo usarlo?

Colocar la carpeta `.cursor` en la raíz del proyecto. Cursor la detecta automáticamente al abrir el workspace.

```
mi-proyecto/
├── .cursor/          ← clonar o copiar este repo aquí
│   └── rules/
├── src/
└── ...
```

Para mantenerlo actualizado, se puede referenciar como submódulo de Git:

```bash
git submodule add <url-del-repo> .cursor
```

---

## Contenido actual

### `rules/`

Reglas que el agente de IA aplica automáticamente cuando trabaja en archivos que coinciden con el patrón definido en cada regla.

| Archivo | Aplica a | Descripción |
|---|---|---|
| `scss-extended-pattern.mdc` | `**/*.scss` | Define la convención para modificar estilos SCSS en componentes: siempre usar el archivo `*Extended.scss`, respetar la especificidad del archivo base y prohibir el uso de `::ng-deep`. |

---

## Agregar nuevas reglas

1. Crear un archivo `.mdc` dentro de `rules/`.
2. Definir el frontmatter con `description`, `globs` y `alwaysApply`.
3. Documentar la regla en este README.
