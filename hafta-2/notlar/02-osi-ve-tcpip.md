# 02 – OSI ve TCP/IP Modelleri

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Önceki not: [01](01-aglara-giris.md) · Sonraki not: [03](03-ag-elemanlari.md)

Ağ iletişimi, her biri belirli bir göreve sahip **katmanlara** bölünerek tanımlanır. Bu notta iki temel referans model işlenmektedir.

## İçindekiler

1. [OSI Modeli](#1-osi-modeli)
2. [Bir Dosya Gönderilirken Katmanlar](#2-bir-dosya-gönderilirken-katmanlar)
3. [TCP/IP Modeli](#3-tcpip-modeli)
4. [OSI ve TCP/IP Karşılaştırması](#4-osi-ve-tcpip-karşılaştırması)
5. [Temel Protokoller](#5-temel-protokoller)
6. [Kendinizi Test Edin](#kendinizi-test-edin)

---

## 1. OSI Modeli

**OSI** (*Open Systems Interconnection*), ağ iletişimini yedi katmanda tanımlayan referans modeldir.

| # | Katman | Görevi | Örnek yapı / protokol |
|:-:|---|---|---|
| 7 | **Application** (Uygulama) | Ağ servislerini kullanıcıya ve uygulamalara sunar. | HTTP, FTP, SMTP, DNS |
| 6 | **Presentation** (Sunum) | Veriyi uygulama ile ağ arasında çevirir; biçim dönüşümü, sıkıştırma ve şifreleme/şifre çözme burada yer alır. | Şifreleme, sıkıştırma |
| 5 | **Session** (Oturum) | Sistemler ve uygulamalar arasındaki oturumları kurar, yönetir ve sonlandırır. | Oturum protokolleri, API'ler |
| 4 | **Transport** (Taşıma) | Uçtan uca veri aktarımı; parçalama, hata ve akış kontrolü. | TCP, UDP |
| 3 | **Network** (Ağ) | Mantıksal adresleme ve yönlendirme; verinin doğru adrese giden en uygun yolu seçilir. | IP adresleri, router |
| 2 | **Data Link** (Veri Bağlantısı) | Fiziksel olarak bağlı cihazlar arasında çerçeve (*frame*) aktarımı; MAC adresleme. | MAC adresleri, switch, bridge |
| 1 | **Physical** (Fiziksel) | Verinin bitler hâlinde fiziksel ortamda taşınması. | Ethernet kabloları, hub, repeater |

> [!TIP]
> Katmanları aşağıdan yukarıya hatırlamak için: **Fiziksel → Veri Bağlantısı → Ağ → Taşıma → Oturum → Sunum → Uygulama**.

### Transport Katmanı: TCP ve UDP

| | **TCP** | **UDP** |
|---|---|---|
| **Bağlantı** | Bağlantı kurar (*connection-oriented*) | Bağlantısız (*connectionless*) |
| **Güvenilirlik** | İletimi doğrular, kayıp veriyi yeniden gönderir | İletim garantisi yoktur |
| **Hız** | Daha yavaş | Daha hızlı |
| **Kullanım** | Web, e-posta, dosya aktarımı | Canlı yayın, oyun, ses/görüntü |

## 2. Bir Dosya Gönderilirken Katmanlar

```mermaid
flowchart TB
    A7["7 Application: Gönderim isteği başlar"] --> A6["6 Presentation: Dosya şifrelenir"]
    A6 --> A5["5 Session: Hedefle oturum kurulur"]
    A5 --> A4["4 Transport: Dosya parçalara ayrılır"]
    A4 --> A3["3 Network: En uygun yol seçilir"]
    A3 --> A2["2 Data Link: Adreslenip çerçevelenir"]
    A2 --> A1["1 Physical: Bitler hâlinde gönderilir"]
```

Veri gönderen tarafta yukarıdan aşağıya, alıcı tarafta aşağıdan yukarıya doğru katmanlardan geçer.

## 3. TCP/IP Modeli

**TCP/IP**, OSI modelinin daha sade ve pratik hâlidir; internet ve ağlar arası iletişimin fiilî standardıdır. Dört katmandan oluşur.

| # | Katman | Görevi | OSI karşılığı |
|:-:|---|---|---|
| 4 | **Application** | Servisler aracılığıyla veriyi hazırlar ve aktarır. | Application + Presentation + Session |
| 3 | **Transport** | OSI'deki Transport katmanıyla aynı işlevi görür (TCP, UDP). | Transport |
| 2 | **Internet** | Ağlar arası adresleme ve yönlendirme; IP ve ICMP burada çalışır. | Network |
| 1 | **Link** | Fiziksel bağlantı ve çerçeve aktarımı; kablolu için Ethernet, kablosuz için Wi-Fi. | Physical + Data Link |

## 4. OSI ve TCP/IP Karşılaştırması

```mermaid
flowchart LR
    subgraph OSI
        direction TB
        o7["7 Application"]
        o6["6 Presentation"]
        o5["5 Session"]
        o4["4 Transport"]
        o3["3 Network"]
        o2["2 Data Link"]
        o1["1 Physical"]
    end
    subgraph TCPIP["TCP/IP"]
        direction TB
        t4["Application"]
        t3["Transport"]
        t2["Internet"]
        t1["Link"]
    end
    o7 --- t4
    o4 --- t3
    o3 --- t2
    o1 --- t1
```

## 5. Temel Protokoller

| Protokol | Açılım | Görevi | Katman |
|---|---|---|---|
| **HTTP** | Hypertext Transfer Protocol | Web sayfalarının ve içeriğinin tarayıcı ile sunucu arasında aktarımı | Application |
| **FTP** | File Transfer Protocol | İki sistem arasında dosya yükleme ve indirme | Application |
| **SMTP** | Simple Mail Transfer Protocol | E-posta gönderimi (sunucudan sunucuya) | Application |
| **DNS** | Domain Name System | Alan adlarını IP adreslerine çevirir | Application |
| **TCP** | Transmission Control Protocol | Güvenilir, hata kontrollü, bağlantılı veri aktarımı | Transport |
| **UDP** | User Datagram Protocol | Hızlı, bağlantısız aktarım; yayın servisleri için uygundur | Transport |
| **IP** | Internet Protocol | Paketlerin adreslenmesi ve yönlendirilmesi | Internet / Network |
| **ICMP** | Internet Control Message Protocol | Hata ve kontrol mesajları (ör. `ping`) | Internet / Network |

---

## Kendinizi Test Edin

<details>
<summary><b>1.</b> Ethernet bağlantısı OSI modelinin hangi katmanında yer alır?</summary>

**Physical (Fiziksel) katman**
</details>

<details>
<summary><b>2.</b> Mantıksal adresleme (IP) OSI modelinin hangi katmanında yapılır?</summary>

**Network (Ağ) katmanı**
</details>

<details>
<summary><b>3.</b> Taşıma katmanında bulunan, bağlantılı ve güvenilir veri aktarımı sağlayan protokol hangisidir?</summary>

**TCP**
</details>

<details>
<summary><b>4.</b> OSI'deki Application, Presentation ve Session katmanlarını kapsayan TCP/IP katmanı hangisidir?</summary>

**Application katmanı**
</details>

---

<sub>Önceki: [01](01-aglara-giris.md) · Sonraki: [03 – Ağ Elemanları](03-ag-elemanlari.md) · [Hafta 2 ana sayfa](../README.md)</sub>
