# barrilete-rules

Las reglas que siguen los agentes de Barrilete, una por archivo. Es el almacén de [ADR-006 del kit](https://github.com/lautioliver/barrilete-kit/blob/main/docs/decisions/kit/ADR-006-rules-store-for-agents.md): reemplaza a docs/agents/lessons.md del kit y a las lecciones aprendidas que generaba el kit.

## Qué hay

- `rules/<id>.md`: una regla por archivo.
- `classes.yml`: las clases de hallazgo y de desvío. Este repo es su única fuente. Cada clase puede llevar `deviations: [<tipo>, …]`, los tipos de desvío que cuentan para ella al medir una regla ([ADR-007 D5 del kit](https://github.com/lautioliver/barrilete-kit/blob/main/docs/decisions/kit/ADR-007-per-project-learning.md)). Los tipos son los que los emisores del kit (por ejemplo, `guardrail-block`) escriben en el store de cada proyecto, y su lista vive en el kit ([ADR-007 D3](https://github.com/lautioliver/barrilete-kit/blob/main/docs/decisions/kit/ADR-007-per-project-learning.md), enmendada por [ADR-012](https://github.com/lautioliver/barrilete-kit/blob/main/docs/decisions/kit/ADR-012-agent-memory-and-learning-on-orca.md)); un tipo va en una sola clase como máximo, y uno sin clase no se mide. La línea se escribe exactamente `  deviations: [<tipo>, …]`: dos espacios de indentación, un espacio después de `:` y una lista en línea, sin comentario ni coma de más. Un tipo es un slug que empieza con una letra y no es una palabra que YAML 1.1 lee como booleano o null (`y`, `n`, `yes`, `no`, `true`, `false`, `on`, `off`, `null`). El validador lee el archivo entero con el criterio del lector del kit (`scripts/agents/check-docs.py`), que lo recibe tal cual por `sync-rules`: cada clase es `- id: <slug>` (empieza con una letra, no es una palabra YAML 1.1 ni `other`) con un solo `  description: <texto>` (texto plano: empieza con una letra o un número, sin comillas, sin `: ` ni ` #`) y la lista opcional; fuera de eso solo hay comentarios y líneas vacías, y cualquier otra línea es un error. En algunos puntos es más estricto que el kit (por ejemplo, un corte de línea que no es `\n`), nunca menos.
- `scripts/validate.py`: el validador que corre el CI.

No hay `checks/`: los checks se implementan en el kit (`scripts/agents/checks/<id>`); una regla solo declara `check: <id>` y su `fail_message`. Tampoco hay desvíos: quedan en el store de cada proyecto y nunca entran a este repo; acá solo está el nombre de su tipo, en `deviations`.

## Formato de una regla

Un archivo `rules/<id>.md`. Arriba, el frontmatter; abajo, en una línea la regla, después el porqué y la evidencia (de dónde viene).

| campo | valores |
|---|---|
| `id` | slug en minúsculas, igual al nombre del archivo; sin números secuenciales |
| `status` | `proposed`, `accepted` o `deprecated`. Solo `accepted` se inyecta |
| `origin` | `observed`, `human` o `general`. `general` solo con `classes` o `check` |
| `applies_to` | roles (`implementer`, `reviewer`, `coordinador`, `encargado`…) o `"*"`. `coordinador` y `encargado` son los bots de Orca (ADR-010 y ADR-009 del kit); sus instaladores copian las reglas de su rol a su `SOUL.md` (ADR-012 D7) |
| `scope` | `"*"` o repos (`barrilete-kit`) |
| `classes` | ids de `classes.yml` (puede ser `[]`) |
| `check` | opcional: id de un check del kit. Con `check` va `fail_message` |
| `severity` | `block`, `fix` o `suggestion`. `block` exige `check` |
| `accepted` | fecha ISO. Obligatoria si `status: accepted` |
| `examples` | opcional: casos `bad` y `good` |

## Cómo se acepta una regla

Mergeando el PR que la agrega o que la pasa a `accepted`: así una persona siempre la revisa. El CI corre el validador:

```bash
python3 scripts/validate.py          # valida el repo
python3 -m unittest discover tests   # tests del validador
```

El validador rechaza archivos fuera de `rules/`, `classes.yml`, la documentación y las herramientas (`scripts/`, `tests/`, `.github/`).
