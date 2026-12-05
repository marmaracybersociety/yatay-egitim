# 07 – Ağ Güvenliği

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Önceki not: [06](06-internet-mimarileri.md) · [Hafta 2 ana sayfa](../README.md)

Ağ güvenliğinin amacı; verileri, uygulamaları, cihazları ve sistemleri korumaktır. Bu notta temel ilke olan CIA üçlüsü ile iki temel savunma aracı, güvenlik duvarları ve IDS/IPS sistemleri ele alınmaktadır. Hafta 1'deki [ağ ve uygulama güvenliği notuyla](../../notlar/02-ag-ve-uygulama-guvenligi.md) birlikte okunması önerilir.

## İçindekiler

1. [CIA Üçlüsü](#1-cia-üçlüsü)
2. [Güvenlik Duvarları (Firewall)](#2-güvenlik-duvarları-firewall)
3. [IDS ve IPS](#3-ids-ve-ips)
4. [Kendinizi Test Edin](#kendinizi-test-edin)

---

## 1. CIA Üçlüsü

| İlke | Anlamı |
|---|---|
| **Confidentiality** (Gizlilik) | Veriye yalnızca yetkili kullanıcılar erişebilir. |
| **Integrity** (Bütünlük) | Veri doğrudur ve yetkisiz biçimde değiştirilmemiştir. |
| **Availability** (Erişilebilirlik) | Ağ kaynakları ihtiyaç duyulduğunda erişilebilir durumdadır. |

## 2. Güvenlik Duvarları (Firewall)

Güvenlik duvarı, bir donanım veya yazılım olarak gelen ve giden ağ trafiğini izler; tanımlı **kurallara** göre geçişe izin verir ya da geçişi engeller. Bir havalimanındaki güvenlik kontrol noktasına benzetilebilir: yalnızca kurallara uygun olanlar geçebilir.

### Güvenlik Duvarı Türleri

| Tür | Çalıştığı katman | Nasıl çalışır? |
|---|---|---|
| **Packet Filtering** (Paket Filtreleme) | Network – Transport | Kaynak/hedef IP adresi, port ve protokol türüne bakarak karar verir. Her paketi tek tek değerlendirir. |
| **Stateful Inspection** (Durum Denetimli) | Network – Transport | Bağlantıların **durumunu** takip eder; yalnızca tek tek paketlere değil, bağlantının bütününe bakar. |
| **Application Layer / Proxy Firewall** | Application | Uygulama düzeyindeki istekleri inceler ve şüpheli istekleri engeller. |
| **Next-Generation Firewall (NGFW)** | Birden fazla | Yukarıdaki türlerin işlevlerini birleştirir; ek olarak uygulama farkındalığı ve izinsiz giriş önleme gibi gelişmiş özellikler sunar. |

## 3. IDS ve IPS

Bu sistemler şüpheli ağ ve sistem etkinliklerini sürekli izler ve kaydeder (loglar).

| Sistem | Görevi |
|---|---|
| **IDS** (Intrusion Detection System) | Şüpheli durumları **tespit eder ve bildirir**. |
| **IPS** (Intrusion Prevention System) | Şüpheli durumları tespit eder ve gerçek zamanlı olarak **engeller**. |

> [!TIP]
> **IDS:** bulur ve bildirir. **IPS:** bulur ve engeller.

### Tespit Yöntemleri

| Yöntem | Açıklama |
|---|---|
| **Signature-based** (imza tabanlı) | Bilinen saldırı örüntülerini (imzaları) arar. Bilinen tehditlerde etkilidir; yeni tehditleri kaçırabilir. |
| **Anomaly-based** (anomali tabanlı) | Normal davranıştan sapan etkinlikleri bildirir. Yeni tehditleri yakalayabilir; yanlış alarm üretme olasılığı daha yüksektir. |

### Konuşlandırma Türleri

| Tür | Nerede çalışır? |
|---|---|
| **NIDS / NIPS** (Network-Based) | Ağ trafiğini izlemek için ağa yerleştirilen donanım veya yazılımdır. |
| **HIDS / HIPS** (Host-Based) | Tek bir host veya cihaz üzerinde çalışır; sistem loglarını ve şüpheli etkinliği inceler. |

---

## Kendinizi Test Edin

<details>
<summary><b>1.</b> CIA üçlüsünün bileşenleri nelerdir?</summary>

**Gizlilik (Confidentiality), Bütünlük (Integrity), Erişilebilirlik (Availability).**
</details>

<details>
<summary><b>2.</b> IDS ile IPS arasındaki temel fark nedir?</summary>

IDS şüpheli etkinliği tespit edip bildirir; IPS ek olarak engeller.
</details>

<details>
<summary><b>3.</b> Bağlantıların durumunu takip eden güvenlik duvarı türü hangisidir?</summary>

**Stateful Inspection Firewall**
</details>

<details>
<summary><b>4.</b> Bilinen saldırı örüntülerini arayan tespit yöntemi hangisidir?</summary>

**Signature-based (imza tabanlı) tespit**
</details>

---

<sub>Önceki: [06](06-internet-mimarileri.md) · [Hafta 2 ana sayfa](../README.md)</sub>
