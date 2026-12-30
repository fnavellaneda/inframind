# Simulacro: web caída

- **Falla provocada:** `docker compose stop web`.
- **Detección:** `probe_success` pasó a 0 y se disparó la alerta "Web Caida" en Discord.
- **Solución:** `docker compose start web`.
- **Verificación:** `probe_success` volvió a 1.
- **Aprendizaje:** en la primera versión la condición era "is above 1" y no
  detectaba la caída. Se corrigió a "is below 1" y se probó de nuevo.
