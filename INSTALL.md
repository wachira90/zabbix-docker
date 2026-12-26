# คู่มือติดตั้ง zabbix-agent2 8.0.1 (Debian, Ubuntu, Windows Server)

คู่มือนี้ใช้กับ**เครื่องใหม่ที่ยังไม่เคยลง Zabbix agent** ถ้าเป็น Debian 12 ที่มี agent 7.0 อยู่แล้ว ให้ใช้ [RUNBOOK.md](RUNBOOK.md) แทน

- **ส่วน A:** [Debian และ Ubuntu](#ส่วน-a-debian-และ-ubuntu)
- **ส่วน B:** [Windows Server](#ส่วน-b-windows-server)
- **ส่วน C:** [ขั้นตอนใน Zabbix และ Troubleshooting (ใช้ร่วมกันทุก OS)](#ส่วน-c-ขั้นตอนใน-zabbix-ใช้ร่วมกันทุก-os)

## ข้อมูลระบบ

| รายการ | ค่า |
|---|---|
| Zabbix server | `172.27.17.71` (8.0.1, รันใน Docker) |
| Zabbix Web UI | `http://172.27.17.71:3000` |
| Template ของ Linux | `Linux by Zabbix agent` |
| Template ของ Windows | `Windows by Zabbix agent` |

> **เวอร์ชันต้องตรงกัน:** template ของ 8.0 ใช้ key `vfs.fs.get[short]` ซึ่ง agent 7.0 ไม่รองรับ ถ้าใช้ agent เก่าจะไม่มีค่าพื้นที่ disk

## OS ที่รองรับ

| OS | แพ็กเกจ 8.0.1 | สถานะการทดสอบคู่มือนี้ |
|---|---|---|
| Debian 12 | amd64, arm64 | **ใช้งานจริงแล้ว** บน 4 เครื่อง (อัปเกรดจาก 7.0) |
| Debian 13 | amd64, arm64 | มีแพ็กเกจใน repo ยังไม่ได้ทดลองติดตั้ง |
| Debian 11 | amd64 เท่านั้น | มีแพ็กเกจใน repo ยังไม่ได้ทดลองติดตั้ง |
| Ubuntu 22.04, 24.04, 26.04 | amd64, arm64 | มีแพ็กเกจใน repo ยังไม่ได้ทดลองติดตั้ง |
| Ubuntu 20.04 | amd64, arm64 | มีแพ็กเกจใน repo ยังไม่ได้ทดลองติดตั้ง |
| Windows Server 2016 ขึ้นไป | MSI 64-bit | มีไฟล์ MSI ยังไม่ได้ทดลองติดตั้ง |

Ubuntu 20.04 และ Debian 11 หมดช่วง support ปกติแล้ว ควรวางแผนอัปเกรด OS ส่วน OS ที่ยังไม่ได้ทดลอง ให้ลองกับเครื่องทดสอบก่อนใช้กับ production

## Network ที่ต้องเปิด

| ต้นทาง | ปลายทาง | พอร์ต | ใช้ทำอะไร |
|---|---|---|---|
| Zabbix server | เครื่องที่ลง agent | TCP 10050 | Server มาดึงค่า (passive) |
| เครื่องที่ลง agent | Zabbix server | TCP 10051 | Agent ส่งค่าเอง (active) |

เครื่องที่ลง agent ต้องออก internet ไปที่ `repo.zabbix.com` (Linux) หรือ `cdn.zabbix.com` (Windows) ได้ ถ้าออกไม่ได้ ให้ดาวน์โหลดไฟล์จากเครื่องอื่นแล้วคัดลอกมา

## ค่าที่ต้องเตรียม

| Parameter | ค่า |
|---|---|
| `Server` | IP ของ Zabbix server ที่อนุญาตให้มาดึงค่า |
| `ServerActive` | IP ของ Zabbix server ที่ agent จะส่งค่าไป |
| `Hostname` | ชื่อที่**ตรงกับ Host name ใน Zabbix ทุกตัวอักษร** รวมตัวพิมพ์เล็ก/ใหญ่ |

---

# ส่วน A: Debian และ Ubuntu

คำสั่งชุดเดียวกันใช้ได้ทั้งสอง OS เพราะอ่านชื่อและเวอร์ชันของ OS จาก `/etc/os-release` ต้องใช้บัญชีที่มี `sudo`

## A1. ตรวจเครื่องก่อนติดตั้ง

คำสั่งในขั้นนี้อ่านอย่างเดียว

```bash
. /etc/os-release; echo "$ID $VERSION_ID $(dpkg --print-architecture)"
dpkg -l | grep -i zabbix
sudo ss -lntp | grep 10050
curl -sIL -o /dev/null -w '%{http_code}\n' https://repo.zabbix.com/zabbix/8.0/
timeout 5 bash -c '</dev/tcp/172.27.17.71/10051' && echo "10051 OK"
```

ผลที่ต้องได้:
- OS และ architecture อยู่ในตาราง "OS ที่รองรับ"
- ไม่มีแพ็กเกจ zabbix และไม่มีโปรแกรมใช้พอร์ต 10050
- `200` และ `10051 OK`

ถ้าไม่มีคำสั่ง `curl` ให้ติดตั้งก่อน: `sudo apt-get install -y curl ca-certificates`

## A2. เพิ่ม repo Zabbix 8.0

```bash
. /etc/os-release
cd /tmp
curl -fL -o zabbix-release.deb "https://repo.zabbix.com/zabbix/8.0/release/${ID}/pool/main/z/zabbix-release/zabbix-release_latest_8.0+${ID}${VERSION_ID}_all.deb"
sudo dpkg -i zabbix-release.deb
sudo apt-get update
apt-cache madison zabbix-agent2 | grep 8.0.1
```

ต้องเห็นเวอร์ชันของ OS ที่ใช้ เช่น `2:8.0.1-1+debian12` หรือ `2:8.0.1-1+ubuntu24.04`

## A3. ติดตั้ง

จำลองก่อน เพื่อดูว่า apt จะเปลี่ยนแพ็กเกจใดบ้าง:

```bash
. /etc/os-release
VER="2:8.0.1-1+${ID}${VERSION_ID}"
sudo apt-get -s install "zabbix-agent2=$VER" | grep -E '^(Inst|Remv)'
```

ต้องไม่มีบรรทัด `Remv` ถ้าถูกต้องแล้วจึงติดตั้ง:

```bash
. /etc/os-release
VER="2:8.0.1-1+${ID}${VERSION_ID}"
sudo apt-get install -y "zabbix-agent2=$VER"
```

ให้ระบุเวอร์ชันเสมอ เพราะ repo ของ Debian/Ubuntu เองก็อาจมี `zabbix-agent2` รุ่นเก่า

แพ็กเกจจะ start และ enable service ให้ทันทีด้วยค่าเริ่มต้น ซึ่งรับการเชื่อมต่อจาก `127.0.0.1` เท่านั้น จึงต้องตั้งค่าในขั้นถัดไป

## A4. ตั้งค่า

แก้ `ZBX_HOST` ให้เป็นชื่อเครื่องก่อนรัน:

```bash
ZBX_SERVER=172.27.17.71
ZBX_HOST=my-host-name
CONF=/etc/zabbix/zabbix_agent2.conf

sudo cp -a "$CONF" "$CONF.orig"
sudo sed -i \
  -e "s|^Server=.*|Server=$ZBX_SERVER|" \
  -e "s|^ServerActive=.*|ServerActive=$ZBX_SERVER|" \
  -e "s|^Hostname=.*|Hostname=$ZBX_HOST|" "$CONF"
sudo grep -E '^(Server|ServerActive|Hostname)=' "$CONF"
```

ตรวจ config แล้ว restart:

```bash
sudo zabbix_agent2 -T -c /etc/zabbix/zabbix_agent2.conf
sudo systemctl restart zabbix-agent2
```

ต้องขึ้น `Validation successful` ก่อนจึง restart

### ถ้าลง agent บนเครื่องที่รัน Zabbix server ใน Docker

Agent อาจเห็นการเชื่อมต่อมาจาก IP ของ container แทน IP ของเครื่อง ให้หา subnet ของ Docker network แล้วเพิ่มใน `Server`:

```bash
docker network inspect zabbix_zabbix-network -f '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
```

ตัวอย่าง: `Server=172.27.17.71,172.19.0.0/16`

## A5. Firewall

ทำเฉพาะเครื่องที่เปิด `ufw` อยู่ (`sudo ufw status` ขึ้น `active`):

```bash
sudo ufw allow from 172.27.17.71 to any port 10050 proto tcp comment 'Zabbix server'
```

ไม่ควรเปิดพอร์ต 10050 ให้ทุก IP

## A6. ตรวจผลบนเครื่อง

```bash
dpkg-query -W zabbix-agent2
systemctl is-active zabbix-agent2; systemctl is-enabled zabbix-agent2
sudo ss -lntp | grep 10050
for k in 'vfs.fs.get[short]' 'vfs.dev.get[disk_stats,.*]' net.if.get; do
  sudo -u zabbix zabbix_agent2 -c /etc/zabbix/zabbix_agent2.conf -t "$k" | cut -c1-150
done
sudo tail -n 20 /var/log/zabbix/zabbix_agent2.log
```

ทั้ง 3 key ต้องคืนค่าเป็น JSON และไม่มีคำว่า `Unsupported` หรือ `Invalid`

## A7. เข้ารหัสด้วย PSK (ถ้าต้องการ)

สร้าง key บนเครื่องที่ลง agent:

```bash
sudo sh -c 'umask 077; openssl rand -hex 32 > /etc/zabbix/agent2.psk'
sudo chown zabbix:zabbix /etc/zabbix/agent2.psk
sudo chmod 400 /etc/zabbix/agent2.psk
```

เพิ่มใน `/etc/zabbix/zabbix_agent2.conf` โดยตั้ง identity ไม่ให้ซ้ำกับเครื่องอื่น:

```ini
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=PSK-my-host-name
TLSPSKFile=/etc/zabbix/agent2.psk
```

จากนั้นตั้ง identity และ key เดียวกันที่แท็บ **Encryption** ของ host ใน Zabbix แล้ว restart agent ระหว่างที่ตั้งค่าสองฝั่งยังไม่ตรงกัน ข้อมูลจะขาดช่วง

## A8. ถอนการติดตั้ง

คืน config เดิมอย่างเดียว:

```bash
sudo cp -a /etc/zabbix/zabbix_agent2.conf.orig /etc/zabbix/zabbix_agent2.conf
sudo systemctl restart zabbix-agent2
```

ถอน agent แต่เก็บ config ไว้:

```bash
sudo apt-get remove zabbix-agent2
```

ถ้าต้องการลบ config ด้วย ให้ใช้ `purge` แทน `remove` ซึ่งกู้คืนไม่ได้ และควร disable หรือลบ host ใน Zabbix ด้วยเพื่อไม่ให้มี alert ค้าง

---

# ส่วน B: Windows Server

ใช้กับ Windows Server 2016 ขึ้นไปแบบ 64-bit รันทุกคำสั่งใน **PowerShell แบบ Run as administrator** ขั้นตอนและพารามิเตอร์ของ MSI อ้างอิงจาก [เอกสาร Zabbix 8.0](https://www.zabbix.com/documentation/8.0/en/manual/installation/install_from_packages/win_msi)

## B1. ตรวจเครื่องก่อนติดตั้ง

คำสั่งในขั้นนี้อ่านอย่างเดียว

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture
Get-Service -Name 'Zabbix*' -ErrorAction SilentlyContinue
Get-NetTCPConnection -LocalPort 10050 -State Listen -ErrorAction SilentlyContinue
Test-NetConnection 172.27.17.71 -Port 10051 | Select-Object TcpTestSucceeded
```

ผลที่ต้องได้: เป็น Windows Server 2016 ขึ้นไป, ไม่มี service ของ Zabbix, ไม่มีโปรแกรมใช้พอร์ต 10050 และ `TcpTestSucceeded` เป็น `True`

## B2. ดาวน์โหลดและตรวจไฟล์

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
New-Item -ItemType Directory -Force C:\Temp | Out-Null
$msi = 'C:\Temp\zabbix_agent2-8.0.1-windows-amd64-openssl.msi'
Invoke-WebRequest -UseBasicParsing -OutFile $msi -Uri 'https://cdn.zabbix.com/zabbix/binaries/stable/8.0/8.0.1/zabbix_agent2-8.0.1-windows-amd64-openssl.msi'
Get-AuthenticodeSignature $msi | Format-List Status, SignerCertificate
```

`Status` ควรเป็น `Valid` และผู้เซ็นควรเป็น Zabbix ถ้าไม่ใช่ **ให้หยุดและอย่าติดตั้ง** จนกว่าจะตรวจที่มาของไฟล์ได้

## B3. ติดตั้ง

แก้ `$zbxHost` ให้เป็นชื่อเครื่องก่อนรัน:

```powershell
$msi       = 'C:\Temp\zabbix_agent2-8.0.1-windows-amd64-openssl.msi'
$zbxServer = '172.27.17.71'
$zbxHost   = 'my-windows-host'

$msiArgs = @(
  '/i', "`"$msi`"", '/qn', '/norestart',
  '/l*v', 'C:\Temp\zabbix_agent2_install.log',
  "SERVER=$zbxServer",
  "SERVERACTIVE=$zbxServer",
  "HOSTNAME=$zbxHost",
  'ENABLEPATH=1',
  'SKIP=fw'
)
$p = Start-Process msiexec.exe -ArgumentList $msiArgs -Wait -PassThru
$p.ExitCode
```

- `0` คือสำเร็จ
- `3010` คือสำเร็จแต่ต้อง reboot ให้นัดเวลา reboot เอง เพราะ `/norestart` จะไม่ reboot ให้
- ค่าอื่นให้ดู `C:\Temp\zabbix_agent2_install.log`

`SKIP=fw` สั่งไม่ให้ MSI สร้าง firewall rule เอง เพื่อให้เราจำกัด IP ต้นทางเองในขั้นถัดไป

## B4. Firewall

เปิดพอร์ต 10050 ให้เฉพาะ Zabbix server:

```powershell
New-NetFirewallRule -DisplayName 'Zabbix agent 2 (from Zabbix server)' `
  -Direction Inbound -Action Allow -Protocol TCP -LocalPort 10050 `
  -RemoteAddress 172.27.17.71
```

## B5. ตรวจผลบนเครื่อง

```powershell
$dir = 'C:\Program Files\Zabbix Agent 2'
Get-Service 'Zabbix Agent 2' | Select-Object Status, StartType
Get-NetTCPConnection -LocalPort 10050 -State Listen
Select-String -Path "$dir\zabbix_agent2.conf" -Pattern '^(Server|ServerActive|Hostname|LogFile)='
& "$dir\zabbix_agent2.exe" -V
& "$dir\zabbix_agent2.exe" -c "$dir\zabbix_agent2.conf" -t 'vfs.fs.get[short]'
```

Service ต้องเป็น `Running` และ key ต้องคืนค่าเป็น JSON ที่มี drive เช่น `C:` ถ้าไม่พบโฟลเดอร์ ให้ดูตำแหน่งจริงด้วย:

```powershell
Get-CimInstance Win32_Service -Filter "Name LIKE 'Zabbix%'" | Select-Object Name, PathName
```

## B6. แก้ config ภายหลัง

แก้ไฟล์ `zabbix_agent2.conf` ในโฟลเดอร์ที่ติดตั้ง แล้ว restart:

```powershell
$dir = 'C:\Program Files\Zabbix Agent 2'
Copy-Item "$dir\zabbix_agent2.conf" "$dir\zabbix_agent2.conf.orig"
notepad "$dir\zabbix_agent2.conf"
& "$dir\zabbix_agent2.exe" -T -c "$dir\zabbix_agent2.conf"
Restart-Service 'Zabbix Agent 2'
```

## B7. ถอนการติดตั้ง

```powershell
$app = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
  Where-Object { $_.DisplayName -like 'Zabbix Agent 2*' }
$app | Select-Object DisplayName, DisplayVersion, PSChildName
```

ตรวจว่ามีรายการเดียวและเป็น `Zabbix Agent 2` แล้วจึงถอน:

```powershell
Start-Process msiexec.exe -ArgumentList '/x', $app.PSChildName, '/qn', '/norestart' -Wait
Remove-NetFirewallRule -DisplayName 'Zabbix agent 2 (from Zabbix server)'
```

---

# ส่วน C: ขั้นตอนใน Zabbix (ใช้ร่วมกันทุก OS)

## C1. ทดสอบจาก Zabbix server

รันบน `172.27.17.71` แทน `<AGENT_IP>` ด้วย IP ของเครื่องที่ลง agent:

```bash
docker exec zabbix-server zabbix_get -s <AGENT_IP> -k agent.version
docker exec zabbix-server zabbix_get -s <AGENT_IP> -k 'vfs.fs.size[/,pused]'
```

สำหรับ Windows ให้เปลี่ยน key ที่สองเป็น `'vfs.fs.size[C:,pused]'` คำสั่งแรกต้องได้ `8.0.1`

## C2. เพิ่ม host

1. ไปที่ **Data collection → Hosts → Create host**
2. กรอกข้อมูล:
   - **Host name:** ค่าเดียวกับ `Hostname` ของ agent
   - **Templates:** `Linux by Zabbix agent` หรือ `Windows by Zabbix agent`
   - **Host groups:** `Linux servers` หรือกลุ่มที่ใช้อยู่ (Windows ให้สร้างกลุ่มแยก)
   - **Interfaces:** Add → Agent → IP ของเครื่อง พอร์ต `10050`
3. กด **Add** แล้วรอจน **Availability** ของ host แสดง `ZBX` สีเขียว
4. เปิด **Discovery** ของ host เลือก rule ที่ใช้ key `vfs.fs.get[short]` แล้วกด **Execute now**
5. รอ 1–2 นาที แล้วดูที่ **Monitoring → Latest data**

ถ้าไม่กด Execute now ค่าพื้นที่ disk อาจใช้เวลาถึง 1 ชั่วโมงทั้ง Linux และ Windows

## C3. Troubleshooting

| อาการ | OS | สาเหตุที่พบบ่อย | วิธีตรวจหรือแก้ |
|---|---|---|---|
| Availability เป็นสีแดง | ทุก OS | Firewall หรือ `Server` ไม่ถูกต้อง | ทดสอบ `zabbix_get` จาก server และดู log ของ agent |
| Log ขึ้นว่า connection ไม่ได้รับอนุญาต | ทุก OS | IP ต้นทางไม่อยู่ใน `Server` | เพิ่ม IP ที่เห็นใน log ลงใน `Server` แล้ว restart |
| Server log: `host [...] not found` | ทุก OS | `Hostname` ไม่ตรงกับใน Zabbix หรือยังไม่ได้สร้าง host | แก้ให้ตรงกันทุกตัวอักษร |
| `Unsupported item key` หรือ `Invalid number of parameters` | ทุก OS | Agent เก่ากว่า template | ตรวจด้วย `agent.version` ต้องเป็น 8.0 ขึ้นไป |
| Dashboard "Used storage" ขึ้น No data | ทุก OS | Discovery ของพื้นที่ disk ยังไม่รัน | กด Execute now ที่ rule `vfs.fs.get[short]` |
| ไม่พบ `8.0.1` ใน `apt-cache madison` | Linux | OS หรือ architecture ไม่มีแพ็กเกจ หรือ `apt-get update` ไม่สำเร็จ | เทียบกับตาราง "OS ที่รองรับ" |
| `cannot prepare result cache ... agent2-buffer.db` | Linux | เปิด `EnablePersistentBuffer` แต่ไม่มีโฟลเดอร์ (แพ็กเกจไม่ได้สร้างให้) | `sudo install -d -o zabbix -g zabbix -m 750 /var/lib/zabbix` แล้ว restart |
| `smartctl: executable file not found` | Linux | ไม่มี `smartctl` | ไม่กระทบค่าพื้นที่ disk ถ้าเป็น VM ปิด rule นี้ได้ |
| Service ไม่ขึ้น | Linux | Config ผิด | `sudo journalctl -u zabbix-agent2 -n 50 --no-pager` |
| Service ไม่ขึ้น | Windows | Config ผิด | รัน `-T` ตาม B6 และดูไฟล์ใน `LogFile` |
| `msiexec` คืนค่า `1603` | Windows | ไม่ได้รันแบบ administrator หรือพารามิเตอร์ผิด | ค้นคำว่า `Return value 3` ใน log ของ MSI |

## C4. ความเสี่ยงและข้อควรระวัง

- **Linux:** การติดตั้งไม่ต้อง reboot ส่วน `apt upgrade` ครั้งต่อไปอาจอัปเดต agent เป็น 8.0.x ที่ใหม่กว่า ถ้าต้องการตรึงเวอร์ชันให้ใช้ `sudo apt-mark hold zabbix-agent2` แต่จะไม่ได้รับ security update จนกว่าจะ `unhold`
- **Windows:** agent ไม่อัปเดตเอง ต้องลง MSI รุ่นใหม่เอง และ installer อาจสร้างไฟล์ config ใหม่ ให้ backup config ก่อนทุกครั้ง
- อย่าเปิด `AllowKey=system.run[*]` ถ้าไม่จำเป็น เพราะทำให้ server สั่งรันคำสั่งบนเครื่องได้
- ห้าม commit ไฟล์ PSK ลง Git หรือส่งทางแชต

## Checklist

- [ ] `agent.version` จาก server ได้ `8.0.1`
- [ ] `Hostname` ตรงกับ Host name ใน Zabbix
- [ ] พอร์ต 10050 เปิดให้เฉพาะ Zabbix server
- [ ] Availability เป็นสีเขียว
- [ ] เห็นค่า `/` หรือ `C:` และ disk อื่นใน Latest data
- [ ] Dashboard แสดงพื้นที่ disk
