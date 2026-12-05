# 06 – İnternet Mimarileri

> **Marmara Siber Güvenlik Kulübü · Hafta 2 · Network Fundamentals**
> Önceki not: [05](05-dns.md) · Sonraki not: [07](07-ag-guvenligi.md)

Mimari, bir sistemdeki bileşenlerin nasıl düzenlendiğini ve birbirleriyle nasıl iletişim kurduğunu tanımlar.

## İçindekiler

1. [Peer-to-Peer (P2P)](#1-peer-to-peer-p2p-mimarisi)
2. [Client-Server (İstemci-Sunucu)](#2-client-server-mimarisi)
3. [Single-Tier](#3-single-tier-tek-katmanlı-mimari)
4. [Two-Tier](#4-two-tier-iki-katmanlı-mimari)
5. [Three-Tier](#5-three-tier-üç-katmanlı-mimari)
6. [N-Tier](#6-n-tier-n-katmanlı-mimari)
7. [Hybrid](#7-hybrid-hibrit-mimari)
8. [Cloud](#8-cloud-bulut-mimarisi)
9. [SDN](#9-software-defined-networking-sdn)
10. [Karşılaştırma](#karşılaştırma-tablosu)

---

## 1. Peer-to-Peer (P2P) Mimarisi

P2P ağında her düğüm (bilgisayar veya başka bir cihaz), merkezi bir sunucuya ihtiyaç duymadan hem **istemci** hem **sunucu** gibi davranır. Cihazlar dosya, işlem gücü veya bant genişliği gibi kaynakları doğrudan birbirleriyle paylaşır. P2P ağları, merkezi sunucunun hiç bulunmadığı tam merkeziyetsiz yapıda ya da bir sunucunun yalnızca bazı görevleri koordine edip veriyi barındırmadığı kısmen merkezi yapıda olabilir.

```mermaid
flowchart LR
    A["Düğüm A"] <--> B["Düğüm B"]
    A <--> C["Düğüm C"]
    B <--> C
    B <--> D["Düğüm D"]
    C <--> D
    A <--> D
```

**Örnek:** BitTorrent. Dosyaya sahip olan kullanıcılar (*seeder*) yükleme yapar; diğer kullanıcılar dosyayı aynı anda birden fazla kaynaktan indirir.

## 2. Client-Server Mimarisi

İnternette en yaygın kullanılan mimarilerden biridir. İstemciler istek gönderir, sunucular bu isteklere yanıt verir. Veri ve uygulamalar genellikle merkezi sunucularda tutulur.

```mermaid
flowchart LR
    C1["İstemci 1"] -->|İstek| S["Sunucu"]
    C2["İstemci 2"] -->|İstek| S
    C3["İstemci 3"] -->|İstek| S
    S -->|Yanıt| C1
```

**Örnek:** Tarayıcıya `weatherexample.com` yazıldığında tarayıcı, siteyi barındıran sunucuya istek gönderir. Sunucu sayfayı hazırlayıp yanıt verir; tarayıcı gelen veriyi işleyerek sayfayı ekranda gösterir.

## 3. Single-Tier (Tek Katmanlı) Mimari

İstemci, sunucu ve veritabanı **tek bir makine** üzerinde bulunur. Kurulum ve yönetim açısından sadedir; ancak ölçeklenebilirlik ve güvenlik bakımından ciddi kısıtları vardır. Bu nedenle büyük ölçekli ve çok kullanıcılı uygulamalarda nadiren tercih edilir.

## 4. Two-Tier (İki Katmanlı) Mimari

Uygulama ortamı iki bölüme ayrılır: **sunum katmanını** yöneten istemci ve **veri katmanını** yöneten sunucu. Kullanıcı arayüzü kullanıcının cihazında, veritabanı ise sorgu işleyebilen bir sunucuda yer alır. İletişim genellikle istemci ile veritabanı sunucusu arasında doğrudan gerçekleşir; masaüstü uygulamalarında sık görülür.

```mermaid
flowchart LR
    I["İstemci<br/>(sunum)"] --> V["Veritabanı sunucusu<br/>(veri)"]
```

> [!NOTE]
> Tipik bir web uygulamasında tarayıcı veritabanına doğrudan bağlanmaz; web sunucusundan HTML, CSS ve JavaScript ister. Bu nedenle standart bir web sitesi ziyareti tek başına iki katmanlı mimari sayılmaz.

## 5. Three-Tier (Üç Katmanlı) Mimari

İstemci ile veritabanı sunucusu arasına, iş mantığını ve işlemeyi üstlenen bir **uygulama sunucusu** eklenir.

```mermaid
flowchart LR
    I["1. Sunum<br/>(istemci)"] --> U["2. İş mantığı<br/>(uygulama sunucusu)"] --> V["3. Veri<br/>(veritabanı sunucusu)"]
```

Katmanların birbirinden ayrılması esneklik sağlar. Her katman bağımsız olarak geliştirilip bakım görebildiği için ölçeklenebilirlik de artar.

## 6. N-Tier (N-Katmanlı) Mimari

Üçten fazla katmanın kullanıldığı, **N**'in katman sayısını gösterdiği daha karmaşık yapıdır. İş mantığı, veri işleme veya veri yönetimi gibi farklı sorumluluklara sahip birden fazla uygulama sunucusu seviyesi içerebilir. Dağıtık yerleşime imkân tanıdığı için ölçeklenebilirliği çok yüksektir; sağlam ve esnek çözümler gerektiren kurumsal web uygulamaları ve servisler için uygundur.

## 7. Hybrid (Hibrit) Mimari

İstemci-sunucu ve P2P modellerinin özelliklerini birleştirir. Kimlik doğrulama ve oturum koordinasyonu gibi kontrol işlemleri merkezi sunucular üzerinden yürütülürken, asıl veri aktarımı doğrudan kullanıcı cihazları arasında gerçekleşir.

```mermaid
flowchart TB
    S["Merkezi sunucu<br/>(kimlik doğrulama, oturum yönetimi)"]
    A["Kullanıcı A"] -.->|Kontrol| S
    B["Kullanıcı B"] -.->|Kontrol| S
    A <==>|Doğrudan ses/görüntü| B
```

**Örnek:** Video konferans uygulamasında kullanıcı bilgileri ve erişim kontrolü merkezi sunucularca yönetilir; görüşme başladığında ses ve görüntü doğrudan katılımcılar arasında aktarılır. Böylece sunucunun yükü ve gecikme azalır.

## 8. Cloud (Bulut) Mimarisi

AWS, Azure ve Google Cloud gibi üçüncü taraf sağlayıcılar tarafından barındırılan ve yönetilen bilişim altyapısıdır. İstemci-sunucu modelini temel alarak sanallaştırılmış ölçekte çalışır. Sunucu, depolama ve uygulama gibi kaynaklara internet üzerinden **ihtiyaç duyuldukça (on-demand)** erişilir. Kullanıcılar altta yatan fiziksel donanımı doğrudan yönetmez.

```mermaid
flowchart TB
    C["Bulut sağlayıcı"] --- SV["Sunucular"]
    C --- ST["Depolama"]
    C --- DB["Veritabanı"]
    C --- AP["Uygulamalar"]
    I(("İnternet")) --- C
    I --- K1["Dizüstü"]
    I --- K2["Telefon"]
    I --- K3["Masaüstü"]
```

## 9. Software-Defined Networking (SDN)

SDN'de trafiğin nereye gönderileceğine karar veren **kontrol düzlemi** (*control plane*) ile trafiği fiilen ileten **veri düzlemi** (*data plane*) birbirinden ayrılır. Geleneksel ağlarda router ve switch gibi cihazlar her iki düzlemi birlikte barındırır. SDN'de kontrol düzlemi, yazılım tabanlı merkezî bir **denetleyicide (controller)** toplanır; ağ cihazları yalnızca denetleyiciden gelen talimatları uygular. Bu sayede yöneticiler ağ politikalarını ve yönlendirmeyi ihtiyaca göre dinamik olarak değiştirebilir.

```mermaid
flowchart TB
    C["SDN Denetleyici<br/>(kontrol düzlemi)"]
    C --> S1["Switch 1<br/>(veri düzlemi)"]
    C --> S2["Switch 2<br/>(veri düzlemi)"]
    C --> S3["Switch 3<br/>(veri düzlemi)"]
```

## Karşılaştırma Tablosu

| Mimari | Temel özellik | Güçlü yön | Sınırlılık |
|---|---|---|---|
| **P2P** | Her düğüm hem istemci hem sunucu | Merkezi sunucu gerekmez, kaynak paylaşımı | Yönetim ve denetim zor |
| **İstemci-Sunucu** | İstek–yanıt modeli, merkezi sunucu | Merkezi yönetim, yaygın | Sunucu tek hata noktası olabilir |
| **Single-Tier** | Her şey tek makinede | Basit kurulum | Ölçeklenebilirlik ve güvenlik zayıf |
| **Two-Tier** | İstemci + veri sunucusu | Basit ve doğrudan | Ölçeklenebilirlik sınırlı |
| **Three-Tier** | Sunum + iş mantığı + veri | Esnek, ölçeklenebilir | Daha karmaşık |
| **N-Tier** | Üçten fazla katman | Çok yüksek ölçeklenebilirlik | Tasarım ve yönetim karmaşıklığı |
| **Hybrid** | Kontrol merkezî, veri P2P | Düşük gecikme, sunucu yükü az | İki modelin karmaşıklığı |
| **Cloud** | Sağlayıcıdan kiralanan kaynaklar | İhtiyaca göre ölçekleme | Paylaşımlı sorumluluk, sağlayıcıya bağımlılık |
| **SDN** | Kontrol ve veri düzlemi ayrık | Merkezî, programlanabilir yönetim | Denetleyici kritik bir hedef hâline gelir |

---

<sub>Önceki: [05](05-dns.md) · Sonraki: [07 – Ağ Güvenliği](07-ag-guvenligi.md) · [Hafta 2 ana sayfa](../README.md)</sub>
