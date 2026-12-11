# Мониторинг учебной Ubuntu VM

Используется обычный Docker Engine и Docker Compose. В каталоге рядом с compose.yml создайте локальный .env с уникальным GF_SECURITY_ADMIN_PASSWORD. Запустите docker compose config -q и docker compose up -d. Prometheus, Grafana и оба экспортёра слушают loopback ВМ. Для доступа пробросьте порты 9090 и 3000 через SSH.

В dashboard.json пять панелей DevOps VM. При импорте проверьте источник Prometheus с UID prometheus-lab. docker compose down сохраняет два именованных тома. Перед демонстрацией историю эксперимента можно найти по абсолютному диапазону из отчёта.
