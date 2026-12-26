# คู่มือติดตั้ง Zabbix Monitoring Server บน Ubuntu 24.04 ด้วย Docker และติดตั้ง Zabbix Agent บน Windows Server 2019 / Ubuntu 24.04

คู่มือนี้จะติดตั้งระบบ **Zabbix Monitoring แบบ Centralized** โดยใช้ Ubuntu 24.04 เป็น Monitoring Server และติดตั้ง Zabbix Agent 2 บน Windows Server 2019 Standard และ Ubuntu 24.04 เพื่อเก็บข้อมูล CPU, Memory, Disk, Network, Services และ System Performance

ผมแนะนำใช้ **Zabbix 8.0 LTS + PostgreSQL + Docker Compose + Zabbix Agent 2** สำหรับระบบใหม่ โดย Zabbix 8.0 เป็น LTS รุ่นใหม่ที่เปิดตัวในปี 2026 และรองรับการติดตั้งผ่าน Docker อย่างเป็นทางการ

## 1. ภาพรวมระบบที่จะติดตั้ง

### 1.1 Architecture

ตัวอย่าง IP Address ที่ใช้ในคู่มือนี้:

| Server | Operating System | IP Address | Component |
|---|---|---|---|
| Zabbix Server | Ubuntu 24.04 | `192.168.1.100` | Docker, Zabbix Server, PostgreSQL, Web UI |
| Windows Server | Windows Server 2019 Std | `192.168.1.101` | Zabbix Agent 2 |
| Linux Server | Ubuntu 24.04 | `192.168.1.102` | Zabbix Agent 2 |

การเชื่อมต่อ:

```mermaid
flowchart TB
    admin[Administrator]
    web[Zabbix Web UI<br/>Port 8080]

    subgraph zabbix_host["Ubuntu 24.04 - 192.168.1.100"]
        server[Zabbix Server<br/>Port 10051]
        db[(PostgreSQL<br/>Port 5432 - Docker only)]
        server --> db
    end

    windows[Windows Server 2019 Standard<br/>192.168.1.101<br/>Zabbix Agent 2<br/>TCP 10050]
    linux[Ubuntu Server 24.04<br/>192.168.1.102<br/>Zabbix Agent 2<br/>TCP 10050]

    admin -->|HTTP / HTTPS| web
    web --> server
    windows -->|Active checks - TCP 10051| server
    server -->|Passive checks - TCP 10050| windows
    linux -->|Active checks - TCP 10051| server
    server -->|Passive checks - TCP 10050| linux
```

### 1.2 Network Ports

| Port | Protocol | Source | Destination | Purpose |
|---|---|---|---|---|
| 8080 | TCP | Administrator | Zabbix Server | Web UI |
| 10051 | TCP | Zabbix Agents | Zabbix Server | Active checks |
| 10050 | TCP | Zabbix Server | Agents | Passive checks |
| 5432 | TCP | Zabbix Server containers | PostgreSQL container | Database |

**สำคัญ:** PostgreSQL ไม่จำเป็นต้องเปิด Port 5432 ออกภายนอก Docker Network

Zabbix รองรับทั้ง Active และ Passive checks โดยมีทิศทางการเชื่อมต่อแตกต่างกัน

### 1.3 Server Requirements

สำหรับระบบ Monitoring ขนาดเล็กถึงกลาง แนะนำเริ่มต้นดังนี้

| Resource | Recommended |
|---|---|
| CPU | 4 vCPU |
| RAM | 8 GB |
| Storage | 100 GB SSD |
| OS | Ubuntu Server 24.04 LTS |
| Docker | Docker Engine |
| Docker Compose | Compose Plugin v2 |
| Database | PostgreSQL 16 |
| Zabbix | 8.0 LTS |

ขนาดเครื่องเป็นคำแนะนำสำหรับเริ่มต้น ไม่ใช่ข้อกำหนดตายตัว ต้องปรับตามจำนวน Hosts, Items, Polling Interval และ History Retention

---

# PART 1: ติดตั้ง Zabbix Server บน Ubuntu 24.04 ด้วย Docker

## Step 1: Update Ubuntu Server

SSH เข้าเครื่อง Zabbix Server

```bash
ssh administrator@192.168.1.100
```

ตรวจสอบ OS

```bash
cat /etc/os-release
```

ตรวจสอบ CPU และ RAM

```bash
lscpu
free -h
```

ตรวจสอบ Disk

```bash
df -h
```

Update ระบบ

```bash
sudo apt update
sudo apt upgrade -y
```

ติดตั้ง Utilities

```bash
sudo apt install -y \
curl \
wget \
git \
vim \
nano \
ca-certificates \
gnupg \
lsb-release \
openssl
```

---

## Step 2: Install Docker Engine

ใช้ Docker Official Repository สำหรับ Ubuntu 24.04

ลบ Package ที่อาจขัดแย้งกันก่อน หากเครื่องนี้ยังไม่ได้ใช้ Docker สำหรับ Production

```bash
sudo apt remove -y \
docker.io \
docker-compose \
docker-compose-v2 \
docker-doc \
podman-docker \
containerd \
runc
```

> หากเครื่องมี Docker และ Containers ทำงานอยู่แล้ว ให้ข้ามขั้นตอนลบ Package และตรวจสอบ Version ก่อน เพื่อหลีกเลี่ยงผลกระทบต่อ Workloads เดิม

เพิ่ม Docker GPG Key

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

เพิ่ม Docker Repository

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

ติดตั้ง Docker

```bash
sudo apt update

sudo apt install -y \
docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin
```

Start Docker

```bash
sudo systemctl enable --now docker
```

ตรวจสอบสถานะ

```bash
sudo systemctl status docker
```

ตรวจสอบ Version

```bash
sudo docker version
```

```bash
sudo docker compose version
```

ทดสอบ Docker

```bash
sudo docker run --rm hello-world
```

หากสำเร็จจะปรากฏข้อความ

```text
Hello from Docker!
```

---

## Step 3: Create Zabbix Directory

สร้าง Directory สำหรับ Docker Compose

```bash
sudo mkdir -p /opt/zabbix
```

กำหนดสิทธิ์ให้ User ปัจจุบัน

```bash
sudo chown "$USER":"$USER" /opt/zabbix
```

เข้า Directory

```bash
cd /opt/zabbix
```

โครงสร้างที่จะได้

```text
/opt/zabbix/
|
+-- docker-compose.yml
|
+-- .env
|
+-- Docker Volumes
    |
    +-- PostgreSQL Data
```

เราจะใช้ Docker Named Volume สำหรับ Database เพื่อให้ข้อมูลยังอยู่หลัง Restart หรือ Recreate Containers

---

## Step 4: Create Environment File

สร้างไฟล์ `.env`

```bash
nano /opt/zabbix/.env
```

ใส่ Configuration

```dotenv
# PostgreSQL Configuration

POSTGRES_USER=zabbix
POSTGRES_DB=zabbix

# Replace with a strong password
POSTGRES_PASSWORD=CHANGE_ME_STRONG_PASSWORD

# Zabbix Configuration
ZABBIX_VERSION=alpine-8.0-latest

# Timezone
TZ=Asia/Bangkok

# Web UI Host Port
ZABBIX_WEB_PORT=8080
```

สร้าง Password ที่ปลอดภัยด้วยคำสั่ง

```bash
openssl rand -hex 24
```

นำ Password ที่ได้ไปแทนที่ `CHANGE_ME_STRONG_PASSWORD`

ตัวอย่าง:

```dotenv
POSTGRES_PASSWORD=YOUR_GENERATED_PASSWORD
```

บันทึกไฟล์

กำหนด Permission

```bash
chmod 600 /opt/zabbix/.env
```

**ข้อควรระวัง:** อย่านำ `.env` ที่มี Password ขึ้น Git Repository และควรใช้ Docker Secrets หรือ Secret Manager สำหรับระบบ Production ที่ต้องการควบคุม Credentials เข้มงวด

---

## Step 5: Create Docker Compose

สร้างไฟล์

```bash
nano /opt/zabbix/docker-compose.yml
```

ใส่ Configuration ดังนี้

```yaml
services:

  postgres:
    image: postgres:16-alpine
    container_name: zabbix-postgres
    restart: unless-stopped

    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      TZ: ${TZ}

    volumes:
      - postgres_data:/var/lib/postgresql/data

    networks:
      - zabbix-network

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s


  zabbix-server:
    image: zabbix/zabbix-server-pgsql:${ZABBIX_VERSION}
    container_name: zabbix-server
    restart: unless-stopped

    environment:
      DB_SERVER_HOST: postgres
      DB_SERVER_PORT: 5432

      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

      ZBX_CACHESIZE: 128M
      ZBX_HISTORYCACHESIZE: 64M
      ZBX_HISTORYINDEXCACHESIZE: 32M
      ZBX_VALUECACHESIZE: 128M

      TZ: ${TZ}

    ports:
      - "10051:10051"

    depends_on:
      postgres:
        condition: service_healthy

    networks:
      - zabbix-network


  zabbix-web:
    image: zabbix/zabbix-web-nginx-pgsql:${ZABBIX_VERSION}
    container_name: zabbix-web
    restart: unless-stopped

    environment:
      DB_SERVER_HOST: postgres
      DB_SERVER_PORT: 5432

      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

      ZBX_SERVER_HOST: zabbix-server
      ZBX_SERVER_PORT: 10051

      ZBX_SERVER_NAME: Zabbix Monitoring

      PHP_TZ: ${TZ}
      TZ: ${TZ}

    ports:
      - "${ZABBIX_WEB_PORT}:8080"

    depends_on:
      postgres:
        condition: service_healthy
      zabbix-server:
        condition: service_started

    networks:
      - zabbix-network


networks:
  zabbix-network:
    driver: bridge


volumes:
  postgres_data:
    driver: local
```

### อธิบาย Containers

| Container | Image | หน้าที่ |
|---|---|---|
| zabbix-postgres | postgres:16-alpine | จัดเก็บ Monitoring Data |
| zabbix-server | zabbix/zabbix-server-pgsql | Monitoring Engine |
| zabbix-web | zabbix/zabbix-web-nginx-pgsql | Web Interface |

ใช้ Official Zabbix Docker Images ซึ่งรองรับ PostgreSQL และ Nginx Frontend

**หมายเหตุ:** Configuration นี้เป็นแบบ Single-node ไม่ใช่ High Availability และไม่ได้ติดตั้ง Zabbix Agent ภายในเครื่อง Docker Host โดยตรง

---

## Step 6: Validate Docker Compose

ตรวจสอบ YAML

```bash
cd /opt/zabbix

sudo docker compose config --quiet
```

หากไม่มี Error แสดงว่า Compose Configuration ผ่านการตรวจสอบ Syntax และการแทนค่า Variables เบื้องต้น

ตรวจสอบ Images

```bash
sudo docker compose config --images
```

ควรเห็น Images ทั้งสามรายการ

---

## Step 7: Start Zabbix Containers

Download Images

```bash
sudo docker compose pull
```

Start Containers

```bash
sudo docker compose up -d
```

ตรวจสอบสถานะ

```bash
sudo docker compose ps
```

ตัวอย่างผลลัพธ์

```text
NAME              STATUS
zabbix-postgres   Up (healthy)
zabbix-server     Up
zabbix-web        Up
```

ครั้งแรกอาจต้องรอ Database Initialization หลายนาที

ตรวจสอบ Logs

```bash
sudo docker compose logs -f zabbix-server
```

ตรวจสอบ PostgreSQL

```bash
sudo docker compose logs --tail=100 postgres
```

ตรวจสอบ Web UI

```bash
sudo docker compose logs --tail=100 zabbix-web
```

ตรวจสอบ Port

```bash
sudo ss -lntp | grep -E '8080|10051'
```

ทดสอบ Web UI จากเครื่อง Server

```bash
curl -I http://127.0.0.1:8080
```

หาก Containers เริ่มทำงานครบแล้ว สามารถไปขั้นตอนถัดไปได้

---

## Step 8: Configure Ubuntu Firewall

ก่อนเปิด UFW ให้ตรวจสอบ SSH

```bash
sudo ufw allow 22/tcp
```

อนุญาต Web UI

```bash
sudo ufw allow from 192.168.1.0/24 to any port 8080 proto tcp
```

อนุญาต Active Agent Connections

```bash
sudo ufw allow from 192.168.1.0/24 to any port 10051 proto tcp
```

เปิด Firewall หากยังไม่ได้เปิด

```bash
sudo ufw enable
```

ตรวจสอบ

```bash
sudo ufw status numbered
```

**สำคัญ:** Docker Published Ports อาจ bypass กฎ UFW บางส่วนได้ จึงไม่ควรใช้ UFW เพียงอย่างเดียวเพื่อจำกัดการเข้าถึง Docker Ports ใน Production ควรใช้ Network Firewall, Docker `DOCKER-USER` chain หรือ Bind Port กับ Private IP ร่วมด้วย

---

## Step 9: Access Zabbix Web UI

เปิด Browser

```text
http://192.168.1.100:8080
```

หน้า Login จะปรากฏเมื่อ Zabbix Server และ Database พร้อมใช้งาน

Default Credentials:

```text
Username: Admin
Password: zabbix
```

หลัง Login สำเร็จให้เปลี่ยน Password ทันที

> Default Login นี้เป็นของ Zabbix Frontend ไม่ใช่ PostgreSQL Password ที่ตั้งใน `.env`

สำหรับ Production ควรติดตั้ง HTTPS ผ่าน Reverse Proxy เช่น Nginx, Traefik หรือ Caddy และจำกัดการเข้าถึง Web UI ผ่าน VPN หรือ Management Network

---

# PART 2: ติดตั้ง Zabbix Agent 2 บน Windows Server 2019 Standard

เครื่องตัวอย่าง:

```text
Hostname: WIN-SRV2019
IP Address: 192.168.1.101

Zabbix Server:
192.168.1.100
```

Zabbix Agent 2 รองรับ Windows Server 2019 เนื่องจากข้อกำหนดขั้นต่ำของ Agent 2 ครอบคลุม Windows Server 2016 เป็นต้นไป

## Step 1: Download Zabbix Agent 2

เปิดเว็บไซต์

https://www.zabbix.com/download_agents

เลือก

| Option | Value |
|---|---|
| Zabbix Version | 8.0 LTS |
| OS | Windows |
| OS Distribution | Windows |
| Architecture | amd64 |
| Package | MSI |
| Encryption | OpenSSL |

Download Zabbix Agent 2 รุ่น 8.0.x สำหรับ Windows amd64

ควรเลือก Agent Version Major ให้ตรงกับ Zabbix Server

---

## Step 2: Install Agent ผ่าน MSI

Run Installer ด้วยสิทธิ์ Administrator

ระหว่างติดตั้งจะมีหน้าจอ Configuration

กำหนดค่าดังนี้

**Host name**

```text
WIN-SRV2019
```

**Zabbix server IP/DNS**

```text
192.168.1.100
```

**Agent listen port**

```text
10050
```

**Server or Proxy for active checks**

```text
192.168.1.100
```

เลือกติดตั้ง

- Zabbix Agent 2
- Zabbix Sender
- Zabbix Get

จากนั้นกด Install

MSI Installer รองรับการกำหนด Server, ServerActive, Hostname และ ListenPort โดยตรง

---

## Step 3: Verify Windows Service

เปิด PowerShell แบบ Administrator

ตรวจสอบ Service

```powershell
Get-Service -Name "Zabbix Agent 2"
```

ตัวอย่าง

```text
Status   Name             DisplayName
------   ----             -----------
Running  Zabbix Agent 2   Zabbix Agent 2
```

หาก Service ยังไม่ทำงาน

```powershell
Start-Service -Name "Zabbix Agent 2"
```

ตั้ง Startup Type

```powershell
Set-Service -Name "Zabbix Agent 2" -StartupType Automatic
```

Restart Service

```powershell
Restart-Service -Name "Zabbix Agent 2"
```

---

## Step 4: Configure Windows Firewall

เปิด PowerShell แบบ Administrator

สร้าง Firewall Rule สำหรับ Passive Checks

```powershell
New-NetFirewallRule `
  -DisplayName "Zabbix Agent 2 TCP 10050" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 10050 `
  -RemoteAddress 192.168.1.100 `
  -Action Allow `
  -Profile Any
```

ตรวจสอบ Rule

```powershell
Get-NetFirewallRule -DisplayName "Zabbix Agent 2 TCP 10050"
```

ตรวจสอบ Port

```powershell
Get-NetTCPConnection -LocalPort 10050 -State Listen
```

หากมี MSI Installer สร้าง Firewall Rule ไว้แล้ว ให้ตรวจสอบและจำกัด RemoteAddress แทนการสร้าง Rule ซ้ำ

---

## Step 5: Verify Agent Configuration

ตำแหน่ง Configuration โดยทั่วไป

```text
C:\Program Files\Zabbix Agent 2\zabbix_agent2.conf
```

เปิดด้วย Notepad แบบ Administrator

ตรวจสอบ

```ini
Server=192.168.1.100

ServerActive=192.168.1.100

Hostname=WIN-SRV2019

ListenPort=10050
```

ความหมาย:

| Parameter | Description |
|---|---|
| Server | Zabbix Server ที่อนุญาตให้เชื่อมต่อแบบ Passive |
| ServerActive | Zabbix Server สำหรับ Active Checks |
| Hostname | ชื่อ Host ที่ต้องตรงกับ Zabbix Frontend |
| ListenPort | Port สำหรับ Passive Checks |

**Hostname ต้องตรงกันทุกตัวอักษร** โดยเฉพาะเมื่อใช้ Active Checks

Restart Agent หลังแก้ไข

```powershell
Restart-Service "Zabbix Agent 2"
```

---

## Step 6: Test Network Connectivity

จาก Windows Server ทดสอบการเชื่อมต่อไป Zabbix Server

```powershell
Test-NetConnection 192.168.1.100 -Port 10051
```

หากสำเร็จ

```text
TcpTestSucceeded : True
```

หมายความว่า Windows Server สามารถเชื่อมต่อ Zabbix Server Port 10051 ได้

ตรวจสอบ Local Agent Port

```powershell
Test-NetConnection 127.0.0.1 -Port 10050
```

หากสำเร็จ

```text
TcpTestSucceeded : True
```

---

# PART 3: ติดตั้ง Zabbix Agent 2 บน Ubuntu 24.04

เครื่องตัวอย่าง

```text
Hostname: ubuntu-agent01
IP Address: 192.168.1.102

Zabbix Server:
192.168.1.100
```

## Step 1: Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

ติดตั้ง Dependencies

```bash
sudo apt install -y wget curl
```

---

## Step 2: Add Zabbix Repository

สำหรับ Zabbix 8.0 LTS บน Ubuntu 24.04

```bash
cd /tmp
```

Download Repository Package

```bash
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu24.04_all.deb
```

Install Repository

```bash
sudo dpkg -i zabbix-release_latest_8.0+ubuntu24.04_all.deb
```

Update Package List

```bash
sudo apt update
```

ตรวจสอบ Repository

```bash
apt-cache policy zabbix-agent2
```

ตรวจสอบว่า Candidate Version เป็น 8.0.x จาก Official Zabbix Repository

วิธีเพิ่ม Repository และติดตั้ง Agent 2 สำหรับ Ubuntu 24.04 นี้สอดคล้องกับคู่มือการติดตั้ง Zabbix 8.0

---

## Step 3: Install Zabbix Agent 2

```bash
sudo apt install -y zabbix-agent2
```

ตรวจสอบ Version

```bash
zabbix_agent2 -V
```

ตรวจสอบ Service

```bash
sudo systemctl status zabbix-agent2
```

Enable Service

```bash
sudo systemctl enable --now zabbix-agent2
```

---

## Step 4: Configure Zabbix Agent 2

Backup Configuration ก่อนแก้ไข

```bash
sudo cp \
/etc/zabbix/zabbix_agent2.conf \
/etc/zabbix/zabbix_agent2.conf.bak
```

เปิด Configuration

```bash
sudo nano /etc/zabbix/zabbix_agent2.conf
```

ค้นหาและแก้ไข Parameters

```ini
Server=192.168.1.100

ServerActive=192.168.1.100

Hostname=ubuntu-agent01

ListenPort=10050
```

ตรวจสอบไม่ให้มี Active Parameter ซ้ำกันใน Configuration

จากนั้น Restart Service

```bash
sudo systemctl restart zabbix-agent2
```

ตรวจสอบ

```bash
sudo systemctl status zabbix-agent2
```

ตรวจสอบ Port

```bash
sudo ss -lntp | grep 10050
```

---

## Step 5: Configure Ubuntu Firewall

หากใช้ UFW

```bash
sudo ufw allow from 192.168.1.100 to any port 10050 proto tcp
```

ตรวจสอบ

```bash
sudo ufw status
```

สำหรับ Active-only Monitoring ไม่จำเป็นต้องเปิด Inbound Port 10050 แต่ต้องอนุญาต Outbound TCP 10051 ไปยัง Zabbix Server

---

## Step 6: Test Zabbix Agent

ทดสอบ Local Agent

```bash
zabbix_agent2 -t agent.ping
```

ตัวอย่างผลลัพธ์

```text
agent.ping [u|1]
```

ทดสอบ Hostname

```bash
zabbix_agent2 -t system.hostname
```

ทดสอบ CPU

```bash
zabbix_agent2 -t system.cpu.load
```

ทดสอบ Memory

```bash
zabbix_agent2 -t vm.memory.size[total]
```

ตรวจสอบ Logs

```bash
sudo journalctl -u zabbix-agent2 -n 100 --no-pager
```

ดู Logs แบบ Real-time

```bash
sudo journalctl -u zabbix-agent2 -f
```

---

# PART 4: Add Windows และ Linux Hosts เข้า Zabbix Web UI

หลังติดตั้ง Agents ทั้งสองเครื่องแล้ว ต้อง Register Hosts ใน Zabbix Frontend

## Step 1: Login Zabbix

เปิด

```text
http://192.168.1.100:8080
```

Login ด้วย Administrator Account

ไปที่

**Data collection → Hosts → Create host**

---

## Step 2: Add Windows Server 2019

กำหนดข้อมูล

| Field | Value |
|---|---|
| Host name | WIN-SRV2019 |
| Visible name | Windows Server 2019 |
| Host groups | Windows servers |
| Templates | Windows by Zabbix agent |
| Interface | Agent |
| IP address | 192.168.1.101 |
| Port | 10050 |

เลือก Template

```text
Windows by Zabbix agent
```

กด Add

Zabbix จะเริ่มเก็บข้อมูลตาม Items และ Triggers ที่อยู่ใน Template

ตัวอย่างข้อมูลที่สามารถ Monitor:

- CPU Utilization
- Memory Usage
- Disk Usage
- Network Traffic
- Windows Services
- System Uptime
- Windows Performance Counters

---

## Step 3: Add Ubuntu 24.04

ไปที่

**Data collection → Hosts → Create host**

กำหนดข้อมูล

| Field | Value |
|---|---|
| Host name | ubuntu-agent01 |
| Visible name | Ubuntu Server 24.04 |
| Host groups | Linux servers |
| Templates | Linux by Zabbix agent |
| Interface | Agent |
| IP address | 192.168.1.102 |
| Port | 10050 |

เลือก Template

```text
Linux by Zabbix agent
```

กด Add

ข้อมูลที่สามารถ Monitor:

- CPU Usage
- CPU Load
- RAM Usage
- Swap Usage
- Disk Usage
- Disk I/O
- Network Traffic
- Network Interface Status
- System Uptime
- Filesystem Usage

---

# PART 5: Verify Monitoring Data

## Step 1: ตรวจสอบ Host Availability

เข้า Zabbix Web UI

```text
Monitoring → Hosts
```

ตรวจสอบสถานะ Agent Availability

เมื่อ Passive Checks ทำงานปกติ สถานะ ZBX ควรแสดงเป็นสีเขียว

หากใช้ Active-only Checks สถานะ Availability อาจแสดงแตกต่างออกไปตามชนิด Items และการตั้งค่าของ Zabbix

---

## Step 2: ตรวจสอบ Latest Data

ไปที่

```text
Monitoring → Latest data
```

เลือก Host

```text
WIN-SRV2019
```

หรือ

```text
ubuntu-agent01
```

ตรวจสอบ Metrics เช่น

```text
CPU utilization
Memory utilization
Available memory
Disk space usage
Network traffic
System uptime
```

หากมีค่าข้อมูลพร้อม Timestamp ล่าสุด แสดงว่าการเก็บข้อมูลเริ่มทำงานแล้ว

---

## Step 3: Test Agent จาก Zabbix Server

เนื่องจาก Zabbix Server ทำงานอยู่ใน Docker การทดสอบด้วย `127.0.0.1` จากภายใน Container จะอ้างถึง Container เอง ไม่ใช่ Windows หรือ Ubuntu Agent

สามารถติดตั้ง `zabbix-get` บน Ubuntu Docker Host เพื่อทดสอบ Passive Checks ได้

ตัวอย่าง:

```bash
sudo apt install -y zabbix-get
```

หาก Ubuntu Host ยังไม่มี Zabbix Repository ให้เพิ่ม Repository ตาม PART 3 ก่อน

ทดสอบ Windows Agent

```bash
zabbix_get \
-s 192.168.1.101 \
-p 10050 \
-k agent.ping
```

ผลลัพธ์ที่คาดหวัง

```text
1
```

ทดสอบ Ubuntu Agent

```bash
zabbix_get \
-s 192.168.1.102 \
-p 10050 \
-k agent.ping
```

ผลลัพธ์

```text
1
```

**หมายเหตุ:** การทดสอบจาก Docker Host ยังไม่ยืนยันว่า Zabbix Server Container สามารถเชื่อมต่อ Agent ได้จริง เพราะ Docker Network และ Firewall Rules อาจแตกต่างกัน หากหน้า Zabbix ยังแสดง Unavailable ต้องตรวจสอบ Connectivity จาก Container Network เพิ่มเติม

---

# PART 6: Monitoring Windows Services

Zabbix สามารถ Monitor Windows Services เช่น

```text
MSSQLSERVER
W3SVC
Spooler
WinRM
TermService
```

ตัวอย่าง Monitoring SQL Server Service

ไปที่

```text
Data collection → Hosts
```

เลือก

```text
WIN-SRV2019
```

เลือก

```text
Items → Create item
```

กำหนด

| Field | Value |
|---|---|
| Name | SQL Server Service Status |
| Type | Zabbix agent |
| Key | service.info[MSSQLSERVER,state] |
| Type of information | Numeric unsigned |
| Update interval | 30s |

ค่าที่ได้:

```text
0 = Running
1 = Paused
2 = Start pending
3 = Pause pending
4 = Continue pending
5 = Stop pending
6 = Stopped
7 = Unknown
```

สร้าง Trigger สำหรับ Service หยุดทำงาน

```text
last(/WIN-SRV2019/service.info[MSSQLSERVER,state])<>0
```

ตั้งชื่อ Trigger

```text
SQL Server Service is not running
```

Severity

```text
High
```

หาก SQL Server Service หยุด Zabbix จะสร้าง Problem Event

ควรตรวจสอบ Service Name จริงด้วย PowerShell ก่อน:

```powershell
Get-Service | Where-Object {
    $_.Name -like "*SQL*"
}
```

สำหรับ SQL Server Named Instance ชื่อ Service อาจเป็น `MSSQL$INSTANCE` แทน `MSSQLSERVER`

---

# PART 7: Monitoring Linux Services

ตัวอย่าง Monitoring Nginx Service บน Ubuntu

ตรวจสอบ Service

```bash
systemctl status nginx
```

สามารถสร้าง Item แบบ Agent Check เพื่อ Monitor Process ได้ เช่น

```text
proc.num[nginx]
```

กำหนด

| Field | Value |
|---|---|
| Name | Nginx Process Count |
| Type | Zabbix agent |
| Key | proc.num[nginx] |
| Update interval | 30s |

Trigger:

```text
last(/ubuntu-agent01/proc.num[nginx])=0
```

หากไม่มี Nginx Process จะเกิด Problem Event

**ข้อจำกัด:** การตรวจสอบ Process Count ไม่เท่ากับการตรวจสอบ `systemd` Service State โดยตรง หากต้องการ Monitor ว่า Service อยู่ในสถานะ `active`, `failed` หรือ `inactive` ควรใช้ Systemd Monitoring Template หรือ Agent 2 Systemd Plugin ที่เหมาะสม

---

# PART 8: Docker Management Commands

คำสั่งต่อไปนี้ให้รันบน Zabbix Server

เข้า Directory

```bash
cd /opt/zabbix
```

### Start Zabbix

```bash
sudo docker compose up -d
```

### Stop Zabbix

```bash
sudo docker compose stop
```

### Restart Zabbix

```bash
sudo docker compose restart
```

### Restart เฉพาะ Zabbix Server

```bash
sudo docker compose restart zabbix-server
```

### Restart Web UI

```bash
sudo docker compose restart zabbix-web
```

### ตรวจสอบ Containers

```bash
sudo docker compose ps
```

### ดู Logs

```bash
sudo docker compose logs -f --tail=100
```

### ตรวจสอบ Resource Usage

```bash
sudo docker stats
```

### ตรวจสอบ Database Volume

```bash
sudo docker volume ls
```

### Stop และ Remove Containers

```bash
sudo docker compose down
```

คำสั่งนี้จะลบ Containers และ Network ของ Compose Project แต่ไม่ลบ Named Volume

**ห้ามใช้คำสั่งต่อไปนี้โดยไม่มี Backup:**

```bash
sudo docker compose down -v
```

เพราะจะลบ Named Volumes รวมถึง PostgreSQL Database Volume และอาจทำให้ Monitoring History และ Configuration สูญหาย

---

# PART 9: Backup Zabbix PostgreSQL Database

ควร Backup Database ก่อน Upgrade Zabbix, PostgreSQL หรือเปลี่ยน Configuration สำคัญ

## Step 1: Create Backup Directory

```bash
sudo mkdir -p /backup/zabbix
```

## Step 2: Backup PostgreSQL

```bash
cd /opt/zabbix

sudo docker compose exec -T postgres \
  sh -c 'exec pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  | sudo tee /backup/zabbix/zabbix_backup.dump > /dev/null
```

ตรวจสอบ Backup

```bash
sudo ls -lh /backup/zabbix/
```

ตรวจสอบว่า Backup อ่านได้

```bash
sudo docker compose exec -T postgres \
  pg_restore --version
```

สามารถตรวจสอบรายการภายใน Dump โดยใช้ `pg_restore -l` กับไฟล์ Backup ที่สร้างขึ้น

ควรเก็บ Backup อีกชุดนอกเครื่อง Zabbix Server และทดสอบ Restore บน Environment แยกต่างหากเป็นระยะ

---

# PART 10: Troubleshooting

## Problem 1: Zabbix Agent แสดง Unavailable

ตรวจสอบ Network

บน Ubuntu Agent:

```bash
sudo systemctl status zabbix-agent2
```

```bash
sudo ss -lntp | grep 10050
```

บน Windows:

```powershell
Get-Service "Zabbix Agent 2"
```

```powershell
Test-NetConnection 192.168.1.100 -Port 10051
```

ตรวจสอบ Hostname ให้ตรงกับ Web UI

ตรวจสอบ Firewall ทั้งฝั่ง Agent และ Zabbix Server

---

## Problem 2: Zabbix Server Container Restart ตลอดเวลา

ตรวจสอบ Logs

```bash
sudo docker compose logs --tail=200 zabbix-server
```

ตรวจสอบ PostgreSQL

```bash
sudo docker compose logs --tail=200 postgres
```

ตรวจสอบสถานะ Database

```bash
sudo docker compose exec postgres \
  pg_isready -U zabbix -d zabbix
```

ตรวจสอบ Disk

```bash
df -h
```

ตรวจสอบ Memory

```bash
free -h
```

สาเหตุที่พบได้ เช่น

- Database ยัง Initialization ไม่เสร็จ
- Database Password ไม่ตรงกัน
- Database Connection Failed
- Disk Full
- Memory ไม่เพียงพอ

หากเปลี่ยน `POSTGRES_PASSWORD` ใน `.env` หลัง Database ถูกสร้างแล้ว PostgreSQL จะไม่เปลี่ยน Password ของ Database User ให้อัตโนมัติ ต้องแก้ Credentials ใน Database ให้สอดคล้องกันด้วย

---

## Problem 3: Web UI เข้าไม่ได้

ตรวจสอบ Containers

```bash
sudo docker compose ps
```

ตรวจสอบ Web Logs

```bash
sudo docker compose logs --tail=100 zabbix-web
```

ตรวจสอบ Port

```bash
sudo ss -lntp | grep 8080
```

ทดสอบ Local

```bash
curl -I http://localhost:8080
```

หาก Local เข้าได้ แต่เครื่องอื่นเข้าไม่ได้ ให้ตรวจสอบ Network Firewall และ Docker Port Publishing

---

## Problem 4: Agent ทำงาน แต่ไม่มีข้อมูล

ตรวจสอบ 4 จุดสำคัญ:

1. `Hostname` ใน Agent ตรงกับ Host name ใน Zabbix Frontend
2. Template ตรงกับระบบปฏิบัติการ
3. Agent Interface IP ถูกต้อง
4. Check Type ตรงกับการตั้งค่า Active หรือ Passive

ตัวอย่าง:

หากใช้

```text
Linux by Zabbix agent
```

จะใช้ Passive Checks เป็นหลัก

แต่หากเลือก

```text
Linux by Zabbix agent active
```

จะใช้ Active Checks

ต้องตรวจสอบ `ServerActive` และ TCP 10051 ให้พร้อมใช้งาน

---

# PART 11: Security Recommendations สำหรับ Production

ผมแนะนำเพิ่มเติมดังนี้

| Security Area | Recommendation |
|---|---|
| Web UI | ใช้ HTTPS ผ่าน Reverse Proxy |
| Authentication | เปลี่ยน Default Admin Password |
| Network | จำกัด Port 8080, 10050, 10051 |
| Agent Communication | เปิด TLS PSK หรือ Certificate |
| Database | ไม่ Publish Port 5432 |
| Docker | ใช้ Official Images และกำหนด Version |
| Backup | Backup Database รายวัน |
| Monitoring | Monitor Zabbix Server เอง |
| Access Control | ใช้ Role-Based Access Control |
| Updates | ทดสอบก่อน Upgrade Production |

สำหรับ Agent Encryption แนะนำ **TLS PSK** เป็นอย่างน้อย โดยต้องตั้งค่าทั้ง Agent และ Zabbix Frontend ให้ตรงกันก่อนบังคับใช้ Encryption เพื่อป้องกันการขาดการเชื่อมต่อ

สำหรับการ Upgrade ใน Production ควรเปลี่ยนจาก Tag `alpine-8.0-latest` เป็น Patch Version ที่ทดสอบแล้ว และ Backup Database ก่อนทุกครั้ง

---

# PART 12: Final Verification Checklist

หลังติดตั้งเสร็จ ให้ตรวจสอบตามรายการนี้

| Check | Expected Result |
|---|---|
| Docker Engine | Running |
| PostgreSQL Container | Healthy |
| Zabbix Server Container | Running |
| Zabbix Web Container | Running |
| Zabbix Web UI | Login สำเร็จ |
| Windows Agent Service | Running |
| Ubuntu Agent Service | Running |
| Windows Agent Port 10050 | Listening |
| Ubuntu Agent Port 10050 | Listening |
| Windows Host | Latest Data มีข้อมูล |
| Ubuntu Host | Latest Data มีข้อมูล |
| CPU Monitoring | มีข้อมูล |
| Memory Monitoring | มีข้อมูล |
| Disk Monitoring | มีข้อมูล |
| Network Monitoring | มีข้อมูล |
| Database Backup | Backup สำเร็จ |

## เอกสารอ้างอิง

1. [Zabbix Official Docker Installation](https://www.zabbix.com/documentation/8.2/en/manual/installation/install/containers)
2. https://github.com/zabbix/zabbix-docker
3. [Zabbix Windows Agent Installation](https://www.zabbix.com/documentation/8.2/en/manual/installation/install/win_msi)
4. [Zabbix Download Agents](https://www.zabbix.com/download_agents)
5. [Zabbix Official Website](https://www.zabbix.com/)

---

## สรุป

เมื่อดำเนินการครบทุกขั้นตอน จะได้ระบบ Monitoring ดังนี้:

- **Ubuntu 24.04:** ทำหน้าที่ Zabbix Server ผ่าน Docker Compose พร้อม PostgreSQL และ Web UI
- **Windows Server 2019 Standard:** ติดตั้ง Zabbix Agent 2 เพื่อ Monitor Windows Performance และ Services
- **Ubuntu 24.04:** ติดตั้ง Zabbix Agent 2 เพื่อ Monitor Linux Performance และ Services
- **Centralized Monitoring:** ดู CPU, RAM, Disk, Network และ System Health จาก Zabbix Dashboard เดียว

สำหรับ Infrastructure ที่มีหลายเครื่อง เช่น Windows Server, Ubuntu, Docker และ Kubernetes แนะนำต่อยอดด้วย **Active Checks, TLS PSK, Host Auto-registration, Alert Notifications และ Zabbix Proxy** เพื่อให้บริหาร Monitoring ได้ง่ายและปลอดภัยยิ่งขึ้น
