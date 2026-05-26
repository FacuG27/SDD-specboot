# 02 — Temporadas

## Propósito
Definir el ciclo de vida de temporadas: inicio, avance, finalización y determinación del campeón.

## Estado
Pendiente de especificar.

## Reglas conocidas (preliminares)
- Una temporada tiene exactamente 21 rondas (1 por día).
- Solo puede haber una temporada activa por grupo a la vez.
- Al completarse, se determina el campeón (miembro con más `total_points`).
- En caso de empate, ambos son campeones.
- Una nueva temporada la inicia el creador, o arranca automáticamente 24 horas después de la anterior.
- Al iniciar una nueva temporada, `season_points` de todos los miembros se resetean a 0.
- `total_points` nunca se resetean.
- Se requieren mínimo 3 miembros para iniciar una temporada.

## Ver también
- `00-glosario.md` — Temporada, Campeón, Puntos
- `03-rondas.md` — ciclo de vida de rondas individuales
