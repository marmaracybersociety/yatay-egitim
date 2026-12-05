# 04 – Ağ İletişimi: MAC, IP ve Port

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Önceki not: [03](03-ag-elemanlari.md) · Sonraki not: [05](05-dns.md)

Ağ üzerindeki iletişim üç kimlik bilgisiyle sağlanır: **MAC adresi** (hangi donanım), **IP adresi** (hangi ağ ve cihaz) ve **port** (hangi servis).

## İçindekiler

1. [MAC Adresi](#1-mac-adresi)
2. [ARP](#2-arp-address-resolution-protocol)
3. [IP Adresleri](#3-ip-adresleri)
4. [Port](#4-port)
5. [Yaygın Servisler ve Portlar](#5-yaygın-servisler-ve-portlar)
6. [Bir Web İsteğinin Yolculuğu](#6-bir-web-isteğinin-yolculuğu)
7. [Kendinizi Test Edin](#kendinizi-test-edin)

---

## 1. MAC Adresi

**MAC** (*Media Access Control*) adresi, ağ kartının (NIC) **fiziksel adresidir** ve OSI modelinin **Data Link** katmanında kullanılır.

- 48 bit uzunluğundadır ve onaltılık (hexadecimal) biçimde yazılır.
- Örnek: `D3:AD:00:00:B3:3F`
- Yerel ağda (LAN) verinin hangi cihazdan geldiğini ve hangi cihaza gideceğini belirtir.

## 2. ARP (Address Resolution Protocol)

ARP, IP adresi bilinen bir cihazın **MAC adresini** bulmaya yarar. Yerel ağda veri iletimi MAC adresiyle yapıldığı için IP adresinin MAC karşılığı gerekir.

```mermaid
sequenceDiagram
    participant A as Bilgisayar A (192.168.1.5)
    participant Ağ as Yerel ağ (switch)
    participant B as Bilgisayar B (192.168.1.9)
    A->>Ağ: ARP isteği (yayın): "192.168.1.9 kimde?"
    Ağ->>B: İstek iletilir
    B->>A: ARP yanıtı: "Ben, MAC adresim 00:1A:2B:3C:4D:5F"
    A->>B: Veri, B'nin MAC adresine gönderilir
```

> [!NOTE]
> Cihazlar elde ettikleri eşleşmeleri bir süre **ARP tablosunda** saklar. ARP, kimlik doğrulaması yapmadığı için yerel ağda sahte yanıtlarla kandırılabilir (*ARP spoofing*); bu konu ileriki haftalarda ele alınacaktır.

## 3. IP Adresleri

**IP** (*Internet Protocol*) adresi, ağa bağlı bir cihaza ağ üzerinde atanan mantıksal adrestir (OSI **Network** katmanı). MAC adresi donanıma aittir ve değişmez; IP adresi ise bağlanılan ağa göre atanır. Bu nedenle **cihaz başka bir ağa bağlandığında IP adresi değişir**.

| | **IPv4** | **IPv6** |
|---|---|---|
| **Uzunluk** | 32 bit | 128 bit |
| **Gösterim** | `192.168.1.1` | `2001:0db8:85a3:0000:0000:8a2e:0370:7334` |

## 4. Port

Bir IP adresi altında **0–65535** arasında numaralandırılmış portlar bulunur. Her port farklı bir servise karşılık gelebilir; IP adresi "binanın adresi", port ise "daire numarası" gibidir. Portlar TCP ve UDP üzerinden çalışır.

| Aralık | Adı | Açıklama |
|---|---|---|
| **0–1023** | Well-known (bilinen) portlar | Yaygın servislerin varsayılan portlarıdır. |
| **1024–49151** | Registered (kayıtlı) portlar | Uygulama ve servislere atanmış portlardır; birçok veritabanı servisi burada çalışır. |
| **49152–65535** | Dynamic / Private portlar | Genellikle istemci tarafında geçici bağlantılar için kullanılır. |

> [!WARNING]
> Bir servisi yüksek numaralı bir porta taşımak onu **gizlemez**. Saldırganlar tüm portları tarayabilir; koruma için port numarasına değil, erişim kontrolüne ve güncel yazılıma güvenilmelidir.

## 5. Yaygın Servisler ve Portlar

| Port | Servis / Protokol | Not |
|---:|---|---|
| **21** | FTP | Dosya aktarımı |
| **22** | SSH | Şifreli uzaktan yönetim |
| **23** | Telnet | Şifresiz uzaktan yönetim; güvensizdir |
| **25** | SMTP | E-posta gönderimi |
| **53** | DNS | Alan adı çözümleme |
| **80** | HTTP | Web |
| **110** | POP3 | E-posta alımı |
| **135** | MSRPC | Windows uzaktan yordam çağrısı |
| **139** | NetBIOS-SSN | Windows dosya/yazıcı paylaşımı (eski) |
| **443** | HTTPS | Şifreli web |
| **445** | SMB (microsoft-ds) | Windows dosya paylaşımı |
| **2049** | NFS | Ağ dosya sistemi |
| **3389** | RDP (ms-wbt-server) | Windows uzak masaüstü |
| **5432** | PostgreSQL | Veritabanı |
| **5985 / 5986** | WinRM | Windows uzaktan yönetim (HTTP / HTTPS) |
| **6379** | Redis | Önbellek / veri deposu |

## 6. Bir Web İsteğinin Yolculuğu

Bir cihaz ağa bağlanıp bir web sayfasını açtığında aşağıdaki adımlar gerçekleşir.

```mermaid
sequenceDiagram
    participant PC as Bilgisayar
    participant R as Router
    participant D as DNS sunucusu
    participant W as Web sunucusu
    PC->>R: 1. Wi-Fi ağına bağlanır
    PC->>R: 2. DHCP isteği (IP adresi iste)
    R->>PC: 3. DHCP yanıtı (IP adresi atanır)
    PC->>R: 4. DNS sorgusu (alan adının IP adresi)
    R->>D: 5. Sorgu iletilir
    D->>R: 6. DNS yanıtı (IP adresi)
    R->>PC: Yanıt iletilir
    PC->>R: 7. HTTP isteği
    R->>W: 8. NAT ile dış ağa iletilir
    W->>R: 9. HTTP yanıtı
    R->>PC: 10. Yanıt iç ağa iletilir
    PC->>PC: 11. Sayfa tarayıcıda görüntülenir
```

| Terim | Anlamı |
|---|---|
| **DHCP** | Ağa bağlanan cihaza otomatik IP adresi atayan protokol. |
| **NAT** | Yerel ağdaki özel IP adreslerini, internete çıkarken router'ın genel IP adresine çeviren mekanizma. |

---

## Kendinizi Test Edin

<details>
<summary><b>1.</b> Ağ kartının fiziksel adresine ne ad verilir ve hangi OSI katmanında kullanılır?</summary>

**MAC adresi; Data Link katmanı.**
</details>

<details>
<summary><b>2.</b> IP adresi bilinen bir cihazın MAC adresini bulmayı sağlayan protokol hangisidir?</summary>

**ARP**
</details>

<details>
<summary><b>3.</b> Bir cihaz başka bir ağa bağlandığında MAC adresi mi, IP adresi mi değişir?</summary>

**IP adresi.** MAC adresi donanıma aittir.
</details>

<details>
<summary><b>4.</b> 443 numaralı portta hangi servis çalışır?</summary>

**HTTPS**
</details>

---

<sub>Önceki: [03](03-ag-elemanlari.md) · Sonraki: [05 – DNS](05-dns.md) · [Hafta 2 ana sayfa](../README.md)</sub>
