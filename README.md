# InfraMind

Laboratorio de servicios, monitoreo e incidentes sobre una VM Debian 13.

## Arquitectura

| Servicio | Función | Puerto |
|---|---|---|
| Apache | Web de prueba | 8080 |
| MariaDB | Base de datos | interno |
| Prometheus | Métricas | interno |
| node-exporter | Métricas de la VM | interno |
| Blackbox Exporter | Chequeo HTTP de la web | interno |
| Loki + Alloy | Logs de los contenedores | interno |
| Grafana | Paneles y alertas a Discord | 3000 |

## Cómo levantarlo

```bash
sudo apt install -y git ansible
git clone https://github.com/fnavellaneda/inframind.git
cd inframind
ansible-playbook ansible/site.yml -K
```

Las contraseñas se generan en `.env`, que no se sube al repo.
El panel de Grafana (ID 1860) y la alerta se configuran a mano.

## Incidentes

- [Puerto 8080 ocupado](docs/incidente-puerto-8080.md)
- [Simulacro de web caída](docs/incidente-web-caida.md)

## Consideraciones

Alloy accede al socket de Docker.

## Pendiente

- Agente de IA

## Agente

`python3 agent/agent.py` lee Prometheus y Loki, consulta a Gemini y propone una acción
de una lista cerrada. Solo la ejecuta si se aprueba.
