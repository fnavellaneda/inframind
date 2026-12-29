# Puerto 8080 ocupado

- **Síntoma:** `web` no arrancaba: "port is already allocated".
- **Diagnóstico:** `docker ps -a` mostraba `web` y `grafana` en Exited, y
  `ss -ltnp` mostraba `docker-proxy` escuchando en 8080.
- **Solución:** `systemctl restart docker` y volver a correr el playbook.
- **Causa raíz:** sin determinar.
