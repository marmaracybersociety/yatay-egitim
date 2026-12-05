# 05 – DNS (Domain Name System)

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Önceki not: [04](04-mac-ip-port.md) · Sonraki not: [06](06-internet-mimarileri.md)

DNS, internetin telefon rehberi gibidir: insanların kolay hatırlayabildiği alan adlarını (`example.com`), bilgisayarların kullandığı IP adreslerine çevirir.

## İçindekiler

1. [URL'nin Yapısı](#1-urlnin-yapısı)
2. [DNS Hiyerarşisi](#2-dns-hiyerarşisi)
3. [DNS Çözümleme Adımları](#3-dns-çözümleme-adımları)
4. [Kendinizi Test Edin](#kendinizi-test-edin)

---

## 1. URL'nin Yapısı

Örnek: `https://www.example.com./home.html`

| Parça | Değer | Açıklama |
|---|---|---|
| **Scheme** | `https` | Kullanılan protokol |
| **Subdomain** | `www` | Alan adının alt bölümü |
| **Second-Level Domain** | `example` | Kurum veya site adı |
| **Top-Level Domain (TLD)** | `com` | Üst düzey alan adı (`com`, `org`, `tr` vb.) |
| **Root** | `.` (sondaki nokta) | DNS hiyerarşisinin kökü; günlük kullanımda genellikle yazılmaz |
| **Page name** | `/home.html` | Sunucudaki sayfa veya kaynak |

## 2. DNS Hiyerarşisi

DNS, kökten dallara doğru ilerleyen hiyerarşik bir yapıdır.

```mermaid
flowchart TB
    Root["Root (.)<br/>Kök DNS sunucuları"]
    Root --> TLD1[".com<br/>TLD sunucusu"]
    Root --> TLD2[".org<br/>TLD sunucusu"]
    Root --> TLD3[".tr<br/>TLD sunucusu"]
    TLD1 --> A1["example.com<br/>Yetkili (authoritative) DNS sunucusu"]
    TLD1 --> A2["diger.com<br/>Yetkili DNS sunucusu"]
```

| Sunucu türü | Görevi |
|---|---|
| **Recursive resolver** (özyinelemeli çözümleyici) | Kullanıcı adına sorguyu başlatır ve sonucu getirir (ör. ISP'nin veya genel DNS sağlayıcılarının sunucusu). |
| **Root server** (kök sunucu) | Hangi TLD sunucusuna gidileceğini söyler. |
| **TLD server** | İlgili alan adını yöneten yetkili sunucuyu gösterir. |
| **Authoritative server** (yetkili sunucu) | Alan adının IP adresini nihai olarak bilen sunucudur. |

## 3. DNS Çözümleme Adımları

1. Kullanıcı tarayıcıya bir alan adı yazar.
2. Bilgisayar önce kendi **DNS önbelleğine** (*cache*) bakar. IP adresi orada varsa doğrudan kullanılır.
3. Yoksa sorgu, yapılandırılmış **recursive resolver**'a gider. Çözümleyicinin önbelleğinde varsa yanıt hemen döner.
4. Yoksa çözümleyici sırasıyla **root**, **TLD** ve **yetkili (authoritative)** sunuculara sorar.
5. Yetkili sunucu alan adının IP adresini verir.
6. Çözümleyici yanıtı önbelleğine alıp tarayıcıya iletir; tarayıcı bu IP adresine bağlanır.

```mermaid
sequenceDiagram
    participant B as Tarayıcı / Bilgisayar
    participant R as Recursive Resolver
    participant K as Root Sunucu
    participant T as TLD Sunucu
    participant Y as Yetkili Sunucu
    B->>B: Yerel DNS önbelleği kontrolü
    B->>R: www.example.com IP adresi nedir?
    R->>K: .com'u kim yönetiyor?
    K->>R: .com TLD sunucusu
    R->>T: example.com'u kim yönetiyor?
    T->>R: Yetkili sunucu
    R->>Y: www.example.com IP adresi nedir?
    Y->>R: IP adresi
    R->>B: IP adresi
```

> [!NOTE]
> Önbellek, her sorguda tüm zinciri dolaşma gereğini ortadan kaldırarak çözümlemeyi hızlandırır. Kayıtlar, **TTL** (*Time To Live*) süresi dolana kadar önbellekte tutulur.

---

## Kendinizi Test Edin

<details>
<summary><b>1.</b> Alan adlarını IP adreslerine çeviren sistem hangisidir?</summary>

**DNS**
</details>

<details>
<summary><b>2.</b> Bir alan adının IP adresini nihai olarak hangi sunucu bilir?</summary>

**Yetkili (authoritative) DNS sunucusu**
</details>

<details>
<summary><b>3.</b> `https://www.example.com` adresinde TLD hangisidir?</summary>

**com**
</details>

---

<sub>Önceki: [04](04-mac-ip-port.md) · Sonraki: [06 – İnternet Mimarileri](06-internet-mimarileri.md) · [Hafta 2 ana sayfa](../README.md)</sub>
