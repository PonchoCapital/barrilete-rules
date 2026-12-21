---
id: handoff-con-bk-handoff
status: deprecated
origin: observed
applies_to: "*"
scope: "*"
classes: []
severity: fix
accepted: 2026-11-05
---
Para dejar un resumen para seguir en otra sesión, corré `bk handoff` y seguí su plantilla y su archivo; no armes uno a mano con otro formato.

## Por qué
Salió de desvíos reales de agentes y la persona la aprobó (lección aceptada del aprendizaje de los agentes).

Deprecada el 2026-12-21: [ADR-012 del kit](https://github.com/lautioliver/barrilete-kit/blob/main/docs/decisions/kit/ADR-012-agent-memory-and-learning-on-orca.md) (D1) deprecó bk-shell y `bk handoff` no tiene sucesor. La persona decidió deprecarla y no reescribirla para Orca (lautioliver/barrilete-rules#12). No se inyecta y queda acá para que no se vuelva a proponer.

## Evidencia
- 2026-11-05: el resumen de #262 que se pegó para abrir esta sesión no tenía sesión, rama ni cuenta, y no quedó en ningún archivo.
- `~/.local/state/bk/handoffs/` no existía: el formato no se había usado nunca.

Origen: lección `lessons/resumen-para-seguir-con-handoff.md` del vault de lecciones de los agentes, aceptada el 2026-11-05.
