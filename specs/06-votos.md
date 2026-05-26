# 06 — Votos

## Propósito
Definir el sistema de votación para identificar al espía durante el estado `voting`.

## Estado
Pendiente de especificar.

## Reglas conocidas (preliminares)
- Cada miembro emite exactamente un voto por ronda.
- Los votos solo se pueden emitir durante el estado `voting`.
- Un miembro no puede votarse a sí mismo.
- Los votos son la acusación hacia quien el miembro cree que es el espía.
- Cuando todos votan (o vence el timer), la ronda avanza a `reveal`.

## Ver también
- `00-glosario.md` — Voto
- `03-rondas.md` — estados de ronda
- `07-reveal.md` — uso de votos para calcular puntos
