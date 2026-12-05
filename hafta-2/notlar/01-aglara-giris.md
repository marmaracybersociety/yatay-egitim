# 01 – Ağlara Giriş

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Sonraki not: [02 – OSI ve TCP/IP Modelleri](02-osi-ve-tcpip.md)

## İçindekiler

1. [Ağ (Network) Nedir?](#1-ağ-network-nedir)
2. [Ağlar Neden Önemlidir?](#2-ağlar-neden-önemlidir)
3. [Ağ Türleri: LAN ve WAN](#3-ağ-türleri-lan-ve-wan)
4. [Ağlar Arası İletişim](#4-ağlar-arası-iletişim)
5. [Kendinizi Test Edin](#kendinizi-test-edin)

---

## 1. Ağ (Network) Nedir?

Ağ, cihazların birbirleriyle bağlantı kurup veri gönderip alabilmesini sağlayan, birbirine bağlı cihazlar bütünüdür.

| Terim | Tanım | Örnek |
|---|---|---|
| **Node (düğüm)** | Ağa bağlı her bir uç nokta. | Akıllı telefon, bilgisayar, yazıcı, sunucu |
| **Link (bağlantı)** | Node'lar arasındaki bağlantı. Kablolu (*wired*) veya kablosuz (*wireless*) olabilir. | Ethernet kablosu, Wi-Fi |

```mermaid
flowchart TB
    R["Router"]
    R ---|Kablolu| PC["Bilgisayar"]
    R ---|Kablolu| P["Yazıcı"]
    R -.-|Wi-Fi| L["Dizüstü"]
    R -.-|Wi-Fi| T["Telefon"]
```

## 2. Ağlar Neden Önemlidir?

- **Kaynak paylaşımı:** Yazıcı, dosya ve internet bağlantısı gibi kaynaklar ortak kullanılır.
- **İletişim:** Cihazlar ve kullanıcılar birbiriyle haberleşir.
- **Veri aktarımı:** Bağlı cihazlar arasında veri taşınır.
- **Birlikte çalışma:** Birden fazla cihaz ortak bir iş için eşgüdüm içinde çalışabilir.

## 3. Ağ Türleri: LAN ve WAN

| | **LAN** (Local Area Network) | **WAN** (Wide Area Network) |
|---|---|---|
| **Kapsam** | Küçük çaplı alan (ev, ofis, okul) | Ülke, şehir ve eyaletleri kapsayan geniş alan |
| **Hız** | Yüksek | LAN'a göre düşük; uzun mesafe aktarımı yapılır |
| **Bağlantı** | Kablolu veya kablosuz | Fiber optik kablolar, uydular, telekomünikasyon merkezleri |
| **Yapı** | Tek bir yerel ağ | Birden fazla LAN'ın birbirine bağlandığı ağ |

> [!NOTE]
> Dünyanın en büyük WAN'ı **internettir**: sayısız LAN ve WAN'ın birbirine bağlandığı küresel yapıdır.

## 4. Ağlar Arası İletişim

LAN'lar, WAN üzerinden birbirleriyle iletişim kurar. LAN, **ISP**'ye (*Internet Service Provider* – İnternet Servis Sağlayıcı) bağlanır; ISP, LAN'dan aldığı veriyi uygun hâle getirerek telefon hatları, fiber optik hatlar gibi altyapılar üzerinden diğer LAN'lara iletir.

```mermaid
flowchart LR
    A["LAN A"] --> ISP1["ISP"] --> W(("WAN / İnternet")) --> ISP2["ISP"] --> B["LAN B"]
```

---

## Kendinizi Test Edin

<details>
<summary><b>1.</b> Cihazların birbirleriyle iletişim kurmasını ve veri aktarmasını sağlayan yapıya ne ad verilir?</summary>

**Ağ (Network)**
</details>

<details>
<summary><b>2.</b> En büyük WAN nedir?</summary>

**İnternet**
</details>

---

<sub>Sonraki: [02 – OSI ve TCP/IP Modelleri](02-osi-ve-tcpip.md) · [Hafta 2 ana sayfa](../README.md)</sub>
