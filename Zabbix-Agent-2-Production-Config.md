# การตั้งค่า Zabbix Agent 2 สำหรับ Production

สำหรับการตั้งค่า **Zabbix Agent 2 บน Production Server** ผ่านไฟล์

```bash
/etc/zabbix/zabbix_agent2.conf
```

ผมแนะนำให้เน้น 5 เรื่องหลัก:

1. **Security:** จำกัดการเชื่อมต่อเฉพาะ Zabbix Server/Proxy
2. **Performance:** ไม่ให้ Agent ใช้ทรัพยากรเครื่องมากเกินไป
3. **Reliability:** ลดโอกาสข้อมูล Monitoring สูญหาย
4. **Logging:** เก็บ Log เพียงพอสำหรับ Troubleshooting
5. **Availability:** ให้ Agent ทำงานอัตโนมัติหลัง Reboot

ตัวอย่างต่อไปนี้เหมาะสำหรับ Ubuntu 24.04 และ Debian 12/13 ที่ติดตั้ง Zabbix Agent 2 โดยสมมติว่าใช้ Zabbix 7.x

---

## 1. ค่าที่แนะนำสำหรับ Production

| Parameter | ค่าแนะนำ | เหตุผล |
|---|---|---|
| `Server` | IP ของ Zabbix Server/Proxy | จำกัดแหล่งที่ทำ Passive Checks |
| `ServerActive` | IP ของ Zabbix Server/Proxy | กำหนดปลายทาง Active Checks |
| `Hostname` | ชื่อเครื่องจริง | ต้องตรงกับ Host name ใน Zabbix |
| `ListenPort` | 10050 | Port มาตรฐานของ Agent |
| `ListenIP` | Management IP | จำกัด Interface ที่รับการเชื่อมต่อ |
| `Timeout` | 5 | ป้องกันการรอ Check นานเกินไป |
| `DebugLevel` | 3 | Logging ระดับปกติ |
| `LogFileSize` | 20 | จำกัดขนาด Log ที่ 20 MB |
| `BufferSend` | 5 | ส่งข้อมูลจาก Buffer ทุก 5 วินาที |
| `BufferSize` | 1000 | ขนาด Memory Buffer เมื่อไม่ใช้ Persistent Buffer |
| `EnablePersistentBuffer` | 1 | เปิด Disk Buffer สำหรับ Active Checks |
| `PersistentBufferPeriod` | 24h | เก็บข้อมูลระหว่างขาดการเชื่อมต่อสูงสุด 24 ชั่วโมง |
| `DenyKey` | `system.run[*]` | ป้องกัน Remote Command Execution |
| `UnsafeUserParameters` | 0 | จำกัดอักขระที่อาจไม่ปลอดภัยใน UserParameter |

ค่าหลายรายการเป็นค่าเริ่มต้นของ Zabbix อยู่แล้ว ส่วนค่าที่เปลี่ยน เช่น Timeout และ Persistent Buffer เป็นแนวทางตั้งต้นที่ควรปรับตาม Workload จริง

อ้างอิง: [Zabbix Agent 2 Configuration Parameters](https://www.zabbix.com/documentation/current/en/manual/concepts/agent2/agent2_params)

## 2. ตัวอย่าง Configuration สำหรับ Production

สมมติระบบ:

- Zabbix Server: `192.168.1.100`
- Production Server: `192.168.1.50`
- Hostname: `prod-app-01`
- Monitoring: Active + Passive
- Encryption: TLS-PSK

```ini
############ GENERAL ############

Server=192.168.1.100
ServerActive=192.168.1.100

Hostname=prod-app-01

ListenIP=192.168.1.50
ListenPort=10050

############ PERFORMANCE ############

Timeout=5

BufferSend=5
BufferSize=1000

############ LOGGING ############

LogType=file
LogFile=/var/log/zabbix/zabbix_agent2.log
LogFileSize=20

DebugLevel=3

############ RELIABILITY ############

EnablePersistentBuffer=1
PersistentBufferFile=/var/lib/zabbix/agent2-buffer.db
PersistentBufferPeriod=24h

############ SECURITY ############

DenyKey=system.run[*]
UnsafeUserParameters=0

############ TLS ENCRYPTION ############

TLSConnect=psk
TLSAccept=psk

TLSPSKIdentity=prod-app-01-psk
TLSPSKFile=/etc/zabbix/zabbix_agent2.psk

############ CUSTOM CONFIG ############

Include=/etc/zabbix/zabbix_agent2.d/*.conf
```

**ข้อควรระวัง:**

- ต้องสร้าง PSK และกำหนด Encryption ใน Zabbix Frontend ให้ตรงกันก่อนใช้งาน
- ต้องสร้าง Directory ของ Persistent Buffer และให้ User `zabbix` เขียนได้
- เมื่อเปิด Persistent Buffer แล้ว `BufferSize` ไม่ใช่ค่าที่ใช้ควบคุม Disk Buffer
- ตรวจสอบว่าไม่มี Parameter ซ้ำหรือขัดแย้งกับไฟล์เดิม
- หากยังไม่ได้เตรียม TLS-PSK อย่าเพิ่งเปิดใช้ค่า TLS ใน Production

Zabbix รองรับ TLS แบบ PSK และ Certificate โดยต้องกำหนดค่าฝั่ง Agent และ Server ให้สอดคล้องกัน

---

## 3. ตั้งค่า TLS-PSK

สร้าง PSK บนเครื่อง Agent:

```bash
sudo sh -c 'umask 077; openssl rand -hex 32 > /etc/zabbix/zabbix_agent2.psk'

sudo chown zabbix:zabbix /etc/zabbix/zabbix_agent2.psk
sudo chmod 600 /etc/zabbix/zabbix_agent2.psk
```

แสดง PSK เพื่อนำไปตั้งค่าใน Zabbix Frontend:

```bash
sudo cat /etc/zabbix/zabbix_agent2.psk
```

เก็บค่านี้เป็นความลับ ไม่ส่งผ่าน Chat หรือ Ticket ที่ไม่มีการป้องกัน

ใน Zabbix Frontend:

1. ไปที่ **Data collection → Hosts**
2. เลือก `prod-app-01`
3. เปิดแท็บ **Encryption**
4. ตั้งค่า Connections to host เป็น `PSK`
5. ตั้งค่า Connections from host เป็น `PSK`
6. กำหนด PSK identity เป็น `prod-app-01-psk`
7. ใส่ PSK ที่สร้างไว้
8. บันทึก

ควรใช้ PSK แยกแต่ละ Host เพื่อจำกัดผลกระทบหาก Key รั่วไหล

---

## 4. ตั้งค่า Persistent Buffer

สำหรับ Production ที่ใช้ Active Checks ผมแนะนำให้พิจารณาเปิด Persistent Buffer โดยเฉพาะเครื่องที่อยู่คนละ Site หรือมี Network ไม่เสถียร

```ini
EnablePersistentBuffer=1
PersistentBufferFile=/var/lib/zabbix/agent2-buffer.db
PersistentBufferPeriod=24h
```

สร้าง Directory:

```bash
sudo install -d -o zabbix -g zabbix -m 750 /var/lib/zabbix
```

**ข้อดี:** ช่วยเก็บข้อมูล Active Checks ลง Disk เมื่อไม่สามารถส่งข้อมูลไปยัง Zabbix Server ได้

**ข้อจำกัด:** ไม่ใช่การรับประกันว่าจะไม่มีข้อมูลสูญหาย เพราะยังขึ้นอยู่กับพื้นที่ Disk, ระยะเวลาเก็บข้อมูล และปริมาณ Monitoring Items

---

## 5. ตั้งค่า Firewall

กรณีใช้ UFW และต้องการ Passive Checks:

```bash
sudo ufw allow from 192.168.1.100 to any port 10050 proto tcp
```

ตรวจสอบ:

```bash
sudo ufw status verbose
```

หากใช้ Active Checks อย่างเดียว Agent จะเชื่อมต่อออกไปยัง Zabbix Server/Proxy ผ่าน TCP 10051 จึงไม่จำเป็นต้องเปิด Inbound TCP 10050 สำหรับ Passive Checks

---

## 6. ตรวจสอบก่อน Restart

**Production ควร Backup และ Validate Configuration ก่อนเสมอ**

### Backup

```bash
sudo cp -a /etc/zabbix/zabbix_agent2.conf \
/etc/zabbix/zabbix_agent2.conf.bak
```

### Validate Configuration

```bash
sudo zabbix_agent2 -T -c /etc/zabbix/zabbix_agent2.conf
```

คำสั่ง `-T` ใช้ตรวจสอบความถูกต้องของ Configuration โดยไม่ต้อง Restart Service

### Restart

```bash
sudo systemctl restart zabbix-agent2
```

### ตรวจสอบสถานะ

```bash
sudo systemctl status zabbix-agent2
```

### ตรวจสอบ Log

```bash
sudo journalctl -u zabbix-agent2 -n 100 --no-pager
```

### ทดสอบ Agent

```bash
sudo zabbix_agent2 -t agent.ping \
-c /etc/zabbix/zabbix_agent2.conf
```

ผลลัพธ์ที่ควรได้:

```text
agent.ping [u|1]
```

จากนั้นตรวจสอบ Latest data ใน Zabbix Frontend เพื่อยืนยันว่าข้อมูลส่งถึง Server จริง

---

## 7. ข้อแนะนำเพิ่มเติมสำหรับ Production

| หัวข้อ | คำแนะนำ |
|---|---|
| TLS | เปิด PSK หรือ Certificate |
| Firewall | จำกัด IP ที่เข้าถึง TCP 10050 |
| Remote Commands | ปิดเป็นค่าเริ่มต้น |
| Agent Privilege | ใช้ User `zabbix` ไม่ใช้ Root |
| Monitoring Interval | เริ่มต้น 30–60 วินาทีสำหรับ Metrics ทั่วไป |
| Log Rotation | จำกัดขนาด Log |
| Persistent Buffer | เปิดสำหรับ Active Checks ที่ต้องการความต่อเนื่อง |
| Disk Monitoring | ตั้ง Alert เมื่อ Disk Free ต่ำกว่า 15–20% |
| CPU Monitoring | ตั้ง Warning ตาม Baseline เช่น CPU > 80% ต่อเนื่อง 5 นาที |
| Memory Monitoring | ตั้ง Threshold ตาม Workload และ Available Memory |
| Service Monitoring | ตรวจสอบ Service สำคัญ เช่น Docker, Nginx, PostgreSQL |
| Availability | เปิด Auto Start ด้วย systemd |

เปิด Auto Start:

```bash
sudo systemctl enable zabbix-agent2
```

### สิ่งที่ไม่แนะนำ

สำหรับ Production ไม่ควร:

- เปิด `DebugLevel=5` ตลอดเวลา
- เปิด `UnsafeUserParameters=1` โดยไม่จำเป็น
- อนุญาต `system.run[*]` แบบไม่จำกัด
- เปิด TCP 10050 ให้ทุก IP เข้าถึง
- ใช้ PSK เดียวกันทุกเครื่อง
- ตั้ง Monitoring Interval ถี่มากโดยไม่มีเหตุผล
- Restart Agent พร้อมกันทุกเครื่องโดยไม่ทดสอบ

---

## 8. สรุป Configuration ที่ผมแนะนำ

หากเป็น Production Linux Server ทั่วไป:

**ควรตั้งค่าเป็นอันดับแรก**

```ini
Server=192.168.1.100
ServerActive=192.168.1.100
Hostname=prod-app-01

ListenPort=10050

Timeout=5
DebugLevel=3

DenyKey=system.run[*]
UnsafeUserParameters=0
```

**เพิ่มเติมเมื่อใช้ Active Checks และต้องการความต่อเนื่อง**

```ini
EnablePersistentBuffer=1
PersistentBufferFile=/var/lib/zabbix/agent2-buffer.db
PersistentBufferPeriod=24h
```

**เพิ่มเติมเมื่อเตรียม TLS-PSK พร้อมแล้ว**

```ini
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=prod-app-01-psk
TLSPSKFile=/etc/zabbix/zabbix_agent2.psk
```

### คำถามสำคัญสำหรับระบบของคุณ

คุณต้องการให้ Zabbix Agent 2 ทำงานแบบใด?

1. **Passive Checks:** Zabbix Server เชื่อมต่อเข้ามาดึงข้อมูลจาก Agent
2. **Active Checks:** Agent ส่งข้อมูลไปยัง Zabbix Server เอง
3. **Active + Passive:** ใช้งานทั้งสองแบบ

สำหรับ Production ที่มีหลาย Server ผมค่อนข้างแนะนำ **Active Checks เป็นหลัก ร่วมกับ TLS-PSK** เพราะลดความจำเป็นในการเปิด Inbound Port บนเครื่อง Production และเหมาะกับการขยายระบบ Monitoring

หากระบุรูปแบบที่ใช้งาน สามารถปรับ `zabbix_agent2.conf` ให้เหมาะกับ Production โดยเฉพาะได้

---

## แหล่งอ้างอิง

- [Zabbix Agent 2 Configuration Parameters](https://www.zabbix.com/documentation/current/en/manual/concepts/agent2/agent2_params)
- [Zabbix Agent 2 Manual](https://www.zabbix.com/documentation/current/en/manual/concepts/agent2)
- [zabbix_agent2 Command Manual](https://www.zabbix.com/documentation/current/en/manpages/zabbix_agent2)
