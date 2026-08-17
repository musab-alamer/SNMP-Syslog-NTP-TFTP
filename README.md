# SNMP – Syslog – NTP – TFTP – خدمات إدارة ومراقبة الشبكة

## 📖 الوصف
مشروع متكامل يطبق أهم بروتوكولات **إدارة ومراقبة الشبكات (Network Management)**: SNMP لمراقبة الأجهزة، Syslog لتسجيل الأحداث، NTP لمزامنة الوقت، وTFTP لنقل ملفات الإعدادات، على شبكة WAN تربط 4 مدن.

## 🗺️ التصميم (Topology)
![Topology](./topology.png)

نفس تصميم شبكة WAN رباعية المواقع (ALEX, TANTA, CAIRO, ASWAN) المرتبطة عبر روابط Serial:
- ALEX: `10.0.0.0/8`
- TANTA: `200.150.100.0/24`
- CAIRO: `172.16.0.0/16` (يضم DNS Server)
- ASWAN: `192.168.1.0/24`

## ⚙️ المفاهيم المطبقة
- **SNMP (Simple Network Management Protocol)**: مراقبة حالة الأجهزة (Routers/Switches) عن بعد من محطة إدارة مركزية
- **Syslog**: إرسال سجلات الأحداث والأخطاء من الأجهزة إلى خادم مركزي لتحليلها
- **NTP (Network Time Protocol)**: مزامنة الوقت بين جميع أجهزة الشبكة لضمان دقة السجلات (Timestamps)
- **TFTP (Trivial File Transfer Protocol)**: نسخ ملفات إعدادات الراوترات (Backup/Restore) والصور (IOS Images) عبر الشبكة

## 🎯 الهدف من المشروع
فهم الأدوات الأساسية التي يعتمد عليها مهندسو الشبكات لمراقبة صحة الشبكة، تتبع الأعطال، ومزامنة الوقت، وعمل نسخ احتياطية للإعدادات — وهي خدمات ضرورية في أي بيئة إنتاجية حقيقية.

## 📂 الملف
- [`SNMP-Syslog-NTP-TFTP.pkt`](./SNMP-Syslog-NTP-TFTP.pkt) — ملف Packet Tracer الكامل
