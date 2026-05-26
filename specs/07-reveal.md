# 07 — Reveal

## Propósito
Definir la transición al estado `reveal`, la exposición del espía y el cálculo de puntos.

## Estado
Pendiente de especificar.

## Reglas conocidas (preliminares)
- El reveal es ejecutado por la Edge Function `close-round`.
- Al hacer reveal: se expone el `spy_user_id`, se muestran todas las respuestas, se calculan puntos.
- Los puntos se acreditan en `season_points` y `total_points` de cada miembro.
- `season_points` se resetean al iniciar una nueva temporada.
- `total_points` nunca se resetean.
- La lógica de puntos incluye: detectar correctamente al espía, ser el espía y no ser detectado, etc.

## Ver también
- `00-glosario.md` — Reveal, Puntos
- `06-votos.md` — sistema de votación
- `02-temporadas.md` — acumulación de puntos en temporada
