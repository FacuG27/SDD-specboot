# 03 — Rondas

## Propósito
Definir el ciclo de vida completo de una ronda: creación, transiciones de estado y cierre.

## Estado
Pendiente de especificar.

## Reglas conocidas (preliminares)
- Una ronda pasa por los estados: `waiting → answering → voting → reveal → closed`.
- Solo puede haber una ronda activa por grupo a la vez.
- La ronda es creada por la Edge Function `create-round` (que también asigna el espía).
- `spy_user_id` nunca se expone mientras la ronda está en `waiting`, `answering` o `voting`.
- Cada estado tiene una transición definida (manual o por timer).

## Ver también
- `00-glosario.md` — Ronda, Espía, Tema
- `04-sorteo-espia.md` — selección del espía
- `07-reveal.md` — transición a reveal y cálculo de puntos
