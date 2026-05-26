# 08 — Monetización

## Propósito
Definir temas premium, anuncios recompensados y beneficios dentro de la ronda.

## Estado
Pendiente de especificar.

## Reglas conocidas (preliminares)
- Existe un sistema de "Ad Rewarded": el usuario ve un video publicitario completo y recibe un beneficio en la ronda activa.
- El beneficio se registra en la tabla `ad_events` con el campo `action`.
- No se pueden usar Ad Rewarded si la ronda ya está en estado `reveal` o `closed`.
- Existen temas premium disponibles solo para grupos con suscripción o que los desbloqueen.

## Ver también
- `00-glosario.md` — Ad Rewarded
- `03-rondas.md` — estados de ronda
