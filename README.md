# Atomic Pi + OpenClaw — Personal AI Assistant Gateway

โปรเจกต์นี้เป็นคู่มือการติดตั้ง OpenClaw บน Atomic Pi เพื่อสร้าง Personal AI Assistant Gateway ที่ทำงานตลอด 24 ชั่วโมง โดยสามารถเข้าถึงได้ผ่าน Telegram หรือช่องทางอื่นๆ ที่ OpenClaw รองรับ

---

## Badges

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange?style=flat-square)](https://ubuntu.com/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green?style=flat-square)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## สารบัญ

1. [ภาพรวมโปรเจกต์](#ภาพรวมโปรเจกต์)
2. [ข้อมูลฮาร์ดแวร์](#ข้อมูลฮาร์ดแวร์)
3. [Software Stack](#software-stack)
4. [Architecture](#architecture)
5. [คู่มือติดตั้ง](#คู่มือติดตั้ง)
   - [ติดตั้ง Ubuntu Server 24.04](#ติดตั้ง-ubuntu-server-2404)
   - [ติดตั้ง Node.js](#ติดตั้ง-nodejs)
   - [ติดตั้ง OpenClaw](#ติดตั้ง-openclaw)
   - [ตั้งค่า OpenClaw](#ตั้งค่า-openclaw)
   - [เริ่ม Gateway](#เริ่ม-gateway)
6. [การตั้งค่า Telegram Bot](#การตั้งค่า-telegram-bot)
7. [ตั้งค่า Auto Start ด้วย systemd](#ตั้งค่า-auto-start-ด้วย-systemd)
8. [การเพิ่ม Swap](#การเพิ่ม-swap)
9. [กลยุทธ์ Backup](#กลยุทธ์-backup)
10. [การเข้าถึงผ่าน SSH](#การเข้าถึงผ่าน-ssh)
11. [การแก้ปัญหา](#การแก้ปัญหา)
12. [แนวทางต่อยอดขั้นสูง](#แนวทางต่อยอดขั้นสูง)
13. [Security Considerations](#security-considerations)
14. [License](#license)
15. [Contributing](#contributing)

---

## ภาพรวมโปรเจกต์

OpenClaw เป็น Personal AI Assistant ที่ทำงานบนเครื่องของผู้ใช้เอง ไม่ใช่บน cloud สามารถเข้าถึงได้ผ่าน Telegram, WhatsApp, Discord หรือช่องทางอื่นๆ มีความสามารถในการจำ context ข้าม session, ทำงานเป็น cron job แบบ autonomous, และสามารถเรียกใช้ tools ต่างๆ ได้

การติดตั้งบน Atomic Pi ทำให้ได้ AI assistant ที่ทำงานตลอด 24 ชั่วโมงในราคาประหยัดพลังงาน (4-15 วัตต์) และมีขนาดเล็ก

---

## ข้อมูลฮาร์ดแวร์

| องค์ประกอบ | รายละเอียด |
|-----------|-------------|
| CPU | Intel Atom x5-Z8350 Quad Core สูงสุด 1.92GHz |
| Cache | 2MB |
| GPU | Intel HD Graphics (480MHz) |
| RAM | 2GB DDR3L-1600 |
| Storage | 16GB eMMC ในตัว + รองรับ microSD สูงสุด 256GB |
| Network | Gigabit Ethernet (RTL8111G), WiFi 802.11ac (2.4/5GHz), Bluetooth 4.0 |
| USB | USB 3.0 × 1, USB 2.0 × 1 |
| Display | HDMI |
| Power | 5V DC (4-15 วัตต์) |
| Sensors | 9-axis IMU (BNO055) |
| Audio | XMOS audio output + Class-D amp |

---

## Software Stack

| ชั้น | ซอฟต์แวร์ |
|------|-----------|
| OS | Ubuntu Server 24.04 (ARM64) |
| Runtime | Node.js 22.x |
| Application | OpenClaw |
| Messaging | Telegram Bot API |
| AI Provider | รองรับหลาย provider (MiniMax, Anthropic, OpenAI, etc.) |
| Backup | Git |

---

## Architecture

```
┌──────────┐    HTTPS     ┌─────────────┐    API      ┌──────────────┐
│ Telegram │ ──────────► │   OpenClaw  │ ──────────► │ AI Provider │
│   User   │              │   Gateway   │             │    API      │
└──────────┘              │  (Atomic Pi)│             └──────────────┘
                          └─────────────┘
                                 │
                                 ▼
                          ┌─────────────┐
                          │   System    │
                          │  (systemd)  │
                          └─────────────┘
```

```
Telegram -> OpenClaw Gateway (Atomic Pi) -> AI Provider API -> Response
```

---

## คู่มือติดตั้ง

### ติดตั้ง Ubuntu Server 24.04

1. ดาวน์โหลด Ubuntu Server 24.04 สำหรับ ARM64

```bash
# หรือใช้ Raspberry Pi Imager
# เลือก Other general-purpose OS -> Ubuntu -> Ubuntu Server 24.04 LTS (64-bit)
```

2. Flash ไปยัง microSD card

```bash
sudo dd if=ubuntu-24.04-preinstalled-server-arm64.img of=/dev/mmcblk0 bs=4M status=progress
sync
```

3. เสียบ microSD เข้า Atomic Pi และเปิดเครื่อง

4. เชื่อมต่อ network (Ethernet แนะนำ)

```bash
# ตรวจสอบ network
ip a

# ทดสอบ internet
ping -c 4 8.8.8.8
```

### ติดตั้ง Node.js

```bash
# อัปเดต package list
sudo apt update

# ติดตั้ง curl (ถ้ายังไม่มี)
sudo apt install -y curl

# เพิ่ม NodeSource repository สำหรับ Node.js 22
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -

# ติดตั้ง Node.js
sudo apt install -y nodejs

# ตรวจสอบเวอร์ชัน
node --version    # ควรเป็น v22.x.x
npm --version
```

### ติดตั้ง OpenClaw

```bash
# ติดตั้ง OpenClaw แบบ global
sudo npm install -g openclaw

# ตรวจสอบการติดตั้ง
openclaw --version
```

### ตั้งค่า OpenClaw

1. รัน onboarding แบบ interactive

```bash
openclaw onboard
```

2. หรือตั้งค่าแบบ non-interactive (มี config อยู่แล้ว)

```bash
# กำหนด model provider
openclaw configure --set 'agents.defaults.model.primary=minimax/MiniMax-M2.5'

# หรือใช้ JSON
openclaw configure --section agents --json '{"defaults": {"model": {"primary": "minimax/MiniMax-M2.5"}}}'
```

### เริ่ม Gateway

```bash
# เริ่ม gateway
openclaw gateway start

# ตรวจสอบสถานะ
openclaw gateway status

# ดู logs
openclaw gateway logs
```

---

## การตั้งค่า Telegram Bot

1. สร้าง Bot ผ่าน @BotFather บน Telegram

   - ค้นหา @BotFather
   - ส่งคำสั่ง `/newbot`
   - ตั้งชื่อ bot (เช่น `MyAIAssistant`)
   - ตั้ง username (ลงท้ายด้วย `bot`, เช่น `my_ai_assistant_bot`)
   - จะได้ **Bot Token** มา

2. เพิ่ม Telegram ใน config

```bash
# เปิดใช้งาน Telegram
openclaw configure --set 'channels.telegram.enabled=true'

# ตั้ง Bot Token
openclaw configure --set 'channels.telegram.bot_token=YOUR_BOT_TOKEN'

# กำหนด allowed users (ควรทำเพื่อความปลอดภัย)
openclaw configure --set 'channels.telegram.allowed_users=[YOUR_TELEGRAM_ID]'
```

3. Restart gateway

```bash
openclaw gateway restart
```

4. ทดสอบ โดยส่งข้อความหา bot

---

## ตั้งค่า Auto Start ด้วย systemd

OpenClaw มี built-in สำหรับ systemd service:

```bash
# Enable service ให้รันอัตโนมัติตอนเปิดเครื่อง
openclaw gateway service enable

# Start service
openclaw gateway service start

# ตรวจสอบสถานะ
openclaw gateway service status

# ดู logs ของ service
journalctl -u openclaw-gateway -f
```

หรือใช้คำสั่ง systemctl โดยตรง:

```bash
# ดูสถานะ
systemctl status openclaw-gateway

# Restart
sudo systemctl restart openclaw-gateway

# Stop
sudo systemctl stop openclaw-gateway
```

---

## การเพิ่ม Swap

สำหรับ Atomic Pi ที่มี RAM 2GB แนะนำให้เพิ่ม swap:

```bash
# สร้าง swap file 2GB
sudo fallocate -l 2G /swapfile

# กำหนดสิทธิ์
sudo chmod 600 /swapfile

# เป็น swap space
sudo mkswap /swapfile

# เปิดใช้งาน
sudo swapon /swapfile

# ตรวจสอบ
free -h
```

เพิ่มใน `/etc/fstab` เพื่อให้ใช้งานหลัง restart:

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## กลยุทธ์ Backup

แนะนำใช้ Git เพื่อ backup config และ workspace:

1. สร้าง GitHub repository (private)

2. ตั้งค่า Git ในโฟลเดอร์ config

```bash
cd ~/.openclaw

# หรือถ้าเป็น workspace ที่แยกออกไป
cd ~/.openclaw/workspace

git init
git remote add origin https://github.com/username/openclaw-backup.git
```

3. สร้าง `.gitignore` เพื่อไม่ commit secrets

```bash
cat > ~/.openclaw/.gitignore << 'EOF'
*.secret
*.key
*.token
credentials/
sessions/
auth.json
auth-profiles.json
EOF
```

4. สร้าง script สำหรับ backup

```bash
mkdir -p ~/.openclaw/scripts

cat > ~/.openclaw/scripts/backup.sh << 'EOF'
#!/bin/bash
cd ~/.openclaw
git add -A
if ! git diff --cached --quiet; then
    git commit -m "Backup $(date)"
    git push origin main
fi
EOF

chmod +x ~/.openclaw/scripts/backup.sh
```

5. ตั้ง cron job รันทุก 6 ชั่วโมง

```bash
crontab -e
```

เพิ่มบรรทัดนี้:

```
0 */6 * * * /root/.openclaw/scripts/backup.sh
```

---

## การเข้าถึงผ่าน SSH

1. ติดตั้ง OpenSSH Server (ถ้ายังไม่มี)

```bash
sudo apt install -y openssh-server
```

2. เปิดใช้งาน

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

3. ตรวจสอบ IP

```bash
hostname -I | awk '{print $1}'
```

4. เข้าจากเครื่องอื่น

```bash
ssh username@atomic-pi-ip-address
```

5. แนะนำ: เปลี่ยน port SSH และใช้ key-based auth

```bash
# สร้าง SSH key บนเครื่อง client
ssh-keygen -t ed25519

# ส่ง key ไปยัง Atomic Pi
ssh-copy-id username@atomic-pi-ip-address
```

---

## การแก้ปัญหา

### Gateway ไม่เริ่มทำงาน

```bash
# ดู error logs
openclaw gateway logs

# ตรวจสอบ port ว่ามีอะไรใช้งานอยู่หรือไม่
sudo lsof -i :18789
```

### Bot ไม่ตอบ

```bash
# ตรวจสอบ Telegram config
openclaw configure --view channels.telegram

# ทดสอบ Bot Token
curl "https://api.telegram.org/bot<YOUR_TOKEN>/getMe"
```

### ใช้ RAM สูงเกินไป

```bash
# ตรวจสอบการใช้ RAM
free -h

# ดู processes ที่ใช้ RAM มากที่สุด
ps aux --sort=-%mem | head -10
```

### เครื่องไม่เชื่อมต่อ network

```bash
# ตรวจสอบ network status
ip a

# restart network service
sudo systemctl restart NetworkManager

# ดู network logs
journalctl -u NetworkManager -n 50
```

### พื้นที่ไม่พอ

```bash
# ตรวจสอบพื้นที่
df -h

# ลบ old logs
sudo journalctl --vacuum-time=7d

# ลบ apt cache
sudo apt clean
```

---

## แนวทางต่อยอดขั้นสูง

1. **เพิ่ม Cron Jobs** สำหรับ autonomous tasks

```bash
# สร้าง heartbeat check ทุก 6 ชั่วโมง
openclaw cron create \
  --name "Heartbeat Check" \
  --schedule "every 6h" \
  --message "AUTONOMOUS HEARTBEAT: Run HEARTBEAT.md checklist"
```

2. **เพิ่ม Channels** เช่น WhatsApp, Discord

```bash
# ดู plugins ที่มี
openclaw plugins list

# เปิดใช้งาน Discord
openclaw plugins enable discord
```

3. **ติดตั้ง Skills** เพิ่มความสามารถ

```bash
# ค้นหา skills จาก ClawHub
clawhub search <keyword>

# ติดตั้ง skill
clawhub install <skill-name>
```

4. **การ Monitor**

```bash
# ติดตั้ง monitoring
sudo apt install -y htop

# ดู resource usage แบบ real-time
htop
```

---

## Security Considerations

1. **จำกัด Telegram Bot Access**

```bash
# กำหนด allowed users
openclaw configure --set 'channels.telegram.allowed_users=[USER_ID_1, USER_ID_2]'
```

2. **ใช้ Firewall**

```bash
# ติดตั้ง UFW
sudo apt install -y ufw

# เปิดเฉพาะ SSH
sudo ufw allow ssh

# เปิดใช้งาน
sudo ufw enable
```

3. **เก็บ Secrets ให้ปลอดภัย**

```bash
# กำหนดสิทธิ์ไฟล์ credentials
chmod 600 ~/.openclaw/credentials/*
```

4. **อัปเดต Regular**

```bash
# อัปเดต OpenClaw
openclaw update run

# อัปเดต OS
sudo apt update && sudo apt upgrade -y
```

5. **ใช้ Fail2Ban** (แนะนำถ้าเปิด SSH ให้ internet)

```bash
sudo apt install -y fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

---

## License

MIT License

---

## Contributing

Pull requests ยินดีต้อนรับ โปรดเปิด issue ก่อนทำการเปลี่ยนแปลงใหญ่

---

*สร้างเมื่อ: 2026-02-20*
