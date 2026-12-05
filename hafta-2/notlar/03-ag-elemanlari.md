# 03 – Ağ Elemanları

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Önceki not: [02](02-osi-ve-tcpip.md) · Sonraki not: [04](04-mac-ip-port.md)

## İçindekiler

1. [Ağ Elemanlarının Sınıflandırılması](#1-ağ-elemanlarının-sınıflandırılması)
2. [Uç Cihazlar (Host)](#2-uç-cihazlar-host)
3. [Ara Cihazlar](#3-ara-cihazlar)
4. [Ağ Ortamı ve Yazılım Bileşenleri](#4-ağ-ortamı-ve-yazılım-bileşenleri)
5. [Sunucular](#5-sunucular)
6. [Kendinizi Test Edin](#kendinizi-test-edin)

---

## 1. Ağ Elemanlarının Sınıflandırılması

| Grup | Örnekler |
|---|---|
| **Uç cihazlar** | Bilgisayar, telefon, tablet, IoT / akıllı cihazlar |
| **Ara cihazlar** | Switch, router, modem, access point |
| **Ağ ortamı ve yazılım** | Kablolar, protokoller, yönetim ve güvenlik duvarı yazılımları |
| **Sunucular** | Web, dosya, e-posta ve veritabanı sunucuları |

## 2. Uç Cihazlar (Host)

Uç cihazlar, ağa veri gönderen ve ağdan veri alan cihazlardır; **host** olarak da adlandırılır. Dosya oluşturma, mesaj gönderme ve web sayfalarına erişme gibi işlemleri yaparlar. Ethernet veya Wi-Fi kullanarak ara cihazlara bağlanırlar.

## 3. Ara Cihazlar

Ara cihazlar, LAN içinde ve farklı ağlar arasında **paket (veri) iletiminden** sorumludur; veriyi doğru yöne taşır.

| Cihaz | İşlevi | OSI katmanı |
|---|---|---|
| **NIC** (Network Interface Card) | Cihazın ağa bağlanmasını sağlayan ağ kartı. Her NIC'in kendine ait bir **MAC adresi** vardır. | 1–2 |
| **Hub** | Gelen veriyi bağlı tüm cihazlara yayın (*broadcast*) olarak iletir. | 1 |
| **Switch** | Birden fazla cihazı tek bir ağda birleştirir; veriyi MAC adresine göre yalnızca ilgili cihaza iletir. | 2 |
| **Router** | Farklı ağlar arasında paketleri yönlendirir; yerel ağı internete bağlar. | 3 |
| **Modem** | Ağı ISP altyapısı ile haberleştirebilmek için sinyal dönüşümü yapar. | 1 |
| **Access Point** | Kablosuz cihazların kablolu ağa bağlanmasını sağlar. | 1–2 |

> [!NOTE]
> Hub ile switch arasındaki fark: Hub veriyi herkese yayınlar, switch yalnızca hedef cihaza gönderir. Bu nedenle switch hem daha verimli hem de güvenlik açısından daha uygundur.

## 4. Ağ Ortamı ve Yazılım Bileşenleri

**Ağ ortamı (media):** Verinin taşındığı fiziksel yapıdır.

| Ortam | Kullanım |
|---|---|
| **Ethernet kablosu (RJ-45)** | Yerel ağlarda yaygın bakır kablo bağlantısı |
| **Fiber optik kablo** | Işıkla veri taşır; **uzun mesafe** ve yüksek hız için kullanılır |

**Yazılım bileşenleri:** Ağın çalışması için gereken protokoller ve yazılımlardır.

- **Protokoller:** TCP/IP, HTTP/HTTPS, FTP. Verinin parçalanması, adreslenmesi, yönlendirilmesi, hata kontrolü ve senkronizasyon gibi işleri düzenler.
- **Yönetim ve güvenlik yazılımları:** Ağ izleme araçları ve **güvenlik duvarı** (firewall) yazılımları.

## 5. Sunucular

Sunucular, ağ üzerinde hizmet sunan cihazlardır. Web siteleri, e-postalar, dosyalar ve uygulamalar asıl olarak sunucularda tutulur. Kullanıcı bir web sitesine ulaşmak istediğinde, ağ araçları üzerinden sunucuya istek gönderilir ve gelen yanıt kullanıcıya sunulur.

| Sunucu türü | Barındırdığı |
|---|---|
| **Web sunucusu** | Web siteleri ve uygulamaları |
| **Dosya sunucusu** | Paylaşılan dosyalar |
| **E-posta sunucusu** | E-posta gönderim ve alımı |
| **Veritabanı sunucusu** | Uygulama verileri |

---

## Kendinizi Test Edin

<details>
<summary><b>1.</b> Uzun mesafeli veri aktarımlarında hangi kablo türü kullanılır?</summary>

**Fiber optik kablo**
</details>

<details>
<summary><b>2.</b> Cihazlara yapılan yetkisiz erişimleri engelleyen yazılım nedir?</summary>

**Güvenlik duvarı (Firewall)**
</details>

<details>
<summary><b>3.</b> LAN trafiğini internete yönlendiren ve farklı ağlar arasında paketleri ileten cihaz hangisidir?</summary>

**Router**
</details>

---

<sub>Önceki: [02](02-osi-ve-tcpip.md) · Sonraki: [04 – Ağ İletişimi: MAC, IP ve Port](04-mac-ip-port.md) · [Hafta 2 ana sayfa](../README.md)</sub>
