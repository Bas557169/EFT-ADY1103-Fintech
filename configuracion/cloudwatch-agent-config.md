# Configuracion comentada de Amazon CloudWatch Agent

El formato JSON nativo de AWS (`amazon-cloudwatch-agent.json`) no admite comentarios en linea sin invalidar su sintaxis. A continuacion se presenta la configuracion exacta aplicada en `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json` seguida de la explicacion tecnica de cada bloque y parametro.

## Archivo JSON desplegado en la instancia EC2

```json
{
  "agent": {
    "metrics_collection_interval": 60,
    "run_as_user": "root"
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/sre_transactions.log",
            "log_group_name": "/eft-ady1103/fintech/transacciones",
            "log_stream_name": "{instance_id}-sre-transactions",
            "retention_in_days": 14
          }
        ]
      }
    }
  },
  "metrics": {
    "namespace": "CWAgent",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "mem": {
        "measurement": [
          "mem_used_percent"
        ],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": [
          "used_percent"
        ],
        "metrics_collection_interval": 60,
        "resources": [
          "/"
        ]
      }
    }
  }
}
