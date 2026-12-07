# Siber Güvenlik Task'leri — Efekan Bozgedik (2222120133)

> **Öğrenci:** Efekan Bozgedik — 2222120133
> Bu dosya, tamamladığım lab deneylerinin özetidir. Her bölümün yanına ilgili **ekran görüntüsü / .pcapng** eklenmiştir.

---

## 1. ARP İzleme / Yakalama
**Komut:**
```bash
ip route
sudo tshark -i eth0 -f arp -c 20
sudo tshark -i eth0 -f arp -V -c 4
```
**Gözlem:** ARP istek/cevapları yakalandı — `Who has 10.0.2.2? Tell 10.0.2.15` (request) ve `10.0.2.2 is at 52:55:0a:00:02:02` (reply). Verbose çıktıda Ethernet II + ARP başlıkları (Opcode request/reply, Sender/Target MAC-IP) incelendi.
**OSI:** Katman 2 (Ethernet/MAC) + Katman 3 (IP eşleştirme).

## 2. IP Spoofing
**Komut (Scapy):**
```python
from scapy.all import IP, ICMP, send
paket = IP(src="172.16.107.20", dst="172.16.107.26")/ICMP()
send(paket, count=1)
```
**Gözlem:** Kaynak IP elle `172.16.107.20` yapıldı; paket aslında kendi makinemden çıktığı hâlde Wireshark'ta **Source = 172.16.107.20** göründü. Cevap gerçek göndericiye değil taklit edilen adrese gittiği için **"no response found"**.
**OSI:** Katman 3 (IP başlığındaki Source alanı değiştirildi).

## 3. SYN Flood
**Komut:**
```bash
sudo hping3 -S -p 80 --flood <hedef>
# güvenli lab sürümü:
python3 syn_flood_lab_demo.py <hedef_ip> -p 80 -c 20 --pcap syn_lab.pcap
```
**Gözlem:** Çok sayıda **SYN** paketi üretildi (rastgele kaynaklar, `win 512`). Üçlü el sıkışma tamamlanmadığı için **yarı açık (half-open)** bağlantılar oluşur; bu bir DoS tekniğidir.
**OSI:** Katman 4 (TCP, SYN bayrağı).

## 4. MAC Flooding
**Komut:**
```bash
sudo macof -i eth0
```
**Gözlem:** Switch'in CAM tablosunu doldurmak için rastgele kaynak MAC'li çok sayıda çerçeve üretildi (`... > ... win 512`). Tablo taşınca switch hub gibi davranıp trafiği her porta yayabilir.
**OSI:** Katman 2 (MAC tablosu).

## 5. Katman 5 Lab — RPC (Uzak Prosedür Çağrısı)
**Komut:** `server.py` (dinler) + `client.py` (istek atar), TCP port 9999, loopback (127.0.0.1). İşlemler: topla / çıkar / çarp.
```python
# server: func'a göre add/subtract/multiply, JSON ile cevap
# client: {"func":"multiply","a":5,"b":3} -> Sonuç: 15
```
**Gözlem:** Wireshark loopback yakalamasında tam TCP akışı görüldü: **SYN → SYN-ACK → ACK** (el sıkışma), **PSH-ACK** ile JSON verisi (`{"func":...}`), **FIN-ACK** ile kapanış.
**OSI:** Katman 5 (oturum/RPC) — Katman 4 (TCP) üzerinden.

## 6. TLS/SSL Şifreli İletişim Analizi
**Komut:**
```bash
sudo tshark -i eth0 -c 30   # veya Wireshark, filtre: tls
```
**Gözlem:** TLS el sıkışması izlendi — **Client Hello (SNI açık), Server Hello, Certificate, Key Exchange, Change Cipher Spec, Application Data (şifreli)**. Uygulama verisi şifreli olduğundan içerik okunamadı; sadece SNI ve sertifika metadata'sı açıkta.
**OSI:** Katman 5–6 (oturum/sunum, şifreleme), TCP 443.

## 7. Genel Paket Yakalama (IPv4 Sniffing)
**Komut:**
```bash
sudo tshark -i eth0
```
**Gözlem:** Canlı IPv4 trafiği yakalandı (çok sayıda kaynak→hedef, 54 bayt paketler). Sniffing'in ağ trafiğini nasıl gözlemleyebildiği gösterildi.
**OSI:** Katman 3 (IP).

## 8. CSRF (Web)
**Komut/Dosya:** Harici `csrf_test.html` → `http://<LAB_IP>:8000/csrf/` adresine token'sız POST.
**Gözlem:** CSRF token olmadığı hâlde POST **403 almadan** kabul edildi (`CSRF korumasız POST alındı`). Koruma (`@csrf_exempt`) kapalı.
**OSI:** Katman 7 (uygulama).

---

> **Ek dosyalar:** her task'in ekran görüntüleri ve `.pcapng` kayıtları bu rapora eşlik eder.
