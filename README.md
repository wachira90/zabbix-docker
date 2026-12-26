# Zabbix Docker Compose Project

ประกอบด้วย Zabbix Server 8.0 LTS, Zabbix Web (Nginx), PostgreSQL 16

## เริ่มต้น

```bash
sudo mkdir -p /opt/zabbix
cd /opt/zabbix
# แตกไฟล์ ZIP และนำไฟล์ในโฟลเดอร์ zabbix-docker/ มาวางที่นี่
cp .env.example .env
openssl rand -hex 24
nano .env  # เปลี่ยน POSTGRES_PASSWORD ให้เป็นค่าที่สุ่มได้
chmod 600 .env
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f --tail=100 zabbix-server
```

เข้า Web UI: `http://<SERVER_IP>:8080`  (ค่าเริ่มต้น Admin / zabbix; เปลี่ยนทันที)

Agent: Passive TCP 10050 บนเครื่อง Agent, Active TCP 10051 บน Zabbix Server

**Production:** จำกัดการเข้าถึง Port, ใช้ HTTPS/TLS PSK, backup database และ pin image patch version ก่อนอัปเกรด

## จัดการ

```bash
sudo docker compose stop
sudo docker compose up -d
sudo docker compose restart
sudo docker compose logs --tail=100
```
