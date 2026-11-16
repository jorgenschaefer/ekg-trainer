---
effort: XS
value: S
---

# Healthcheck für die App

Der Container `app` hat keinen Healthcheck, weder in `compose.prod.yaml` noch
im `Dockerfile` (Port 3000, Zeile 59). Docker weiß daher nur, dass der Prozess
läuft, nicht, dass die App antwortet.
