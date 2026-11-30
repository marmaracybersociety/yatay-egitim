# 01 – Siber Güvenliğe Giriş: Temel Kavramlar

> Hazırlayan: Eyüp

Bir uçağı kullanmak için koltuğa oturmak yetmez; önce sistemin nasıl çalıştığını öğrenmek gerekir. Siber güvenlikte de saldırıyı ya da savunmayı konuşmadan önce dijital dünyanın temel parçalarını bilmemiz gerekiyor. Bu not, herkesin ortak bir zeminde buluşması için en temel kavramlarla başlıyor.

## 1. Dijital Dünyanın Yapı Taşları

```mermaid
flowchart LR
    C["İstemci<br/>(telefon, bilgisayar)"] <--> I(("İnternet"))
    I <--> S1["Sunucu<br/>(kurumun kendi ağında)"]
    I <--> S2["Sunucu<br/>(bulutta, sağlayıcının veri merkezinde)"]
```

| Kavram | Kısaca | Örnek |
|---|---|---|
| **İstemci (Client)** | Bir hizmete erişmek için kullandığımız cihaz. İstek gönderir. | Telefon, dizüstü bilgisayar, tarayıcı |
| **Sunucu (Server)** | Web sitesi, uygulama ya da veri barındıran ve istemcilerden gelen isteklere yanıt veren güçlü bilgisayar. | Bir web sitesinin çalıştığı makine |
| **Ağ (Network)** | Birbiriyle iletişim kurabilen cihazların oluşturduğu bağlantılar bütünü. | Ev Wi-Fi ağı, okul ya da şirket ağı |
| **İnternet** | Dünyadaki sayısız ağın birbirine bağlanmasıyla oluşan küresel ağ ("ağların ağı"). | — |
| **Bulut (Cloud)** | Sunucu ve depolama gibi bilişim kaynaklarını kendi binamızda kurmak yerine, bir sağlayıcının veri merkezlerinden internet üzerinden kiralamak. | AWS, Microsoft Azure, Google Cloud |

### Ağ ile internet aynı şey değil

Evinizdeki Wi-Fi bir **ağdır**: telefonunuz, televizyonunuz ve yazıcınız birbiriyle konuşabilir. **İnternet** ise bu tür ağların (ev, okul, şirket, operatör ağları) birbirine bağlanmış halidir. Bu yüzden bir cihaz ağa bağlı olduğu hâlde internete çıkamıyor olabilir.

### Neden bulut?

Kendi sunucu altyapınızı kurmak; donanım alımı, elektrik, soğutma, fiziksel güvenlik, yedekleme ve bunlarla ilgilenecek personel demektir. Bulutta bu yük sağlayıcıya geçer ve yalnızca ihtiyacınız kadar kaynak kiralarsınız.

Ancak güvenliğin tamamı sağlayıcıya devredilmiş olmaz. Altyapıyı sağlayıcı korur; hesapların, ayarların ve verilerin güvenliği ise bizim sorumluluğumuzdadır (*paylaşımlı sorumluluk modeli*).

## 2. Siber Güvenlikte Takımlar (Özet)

Siber güvenlik dünyası renklerle anlatılır. Ayrıntıları [05 numaralı notta](05-tehdit-aktorleri-ve-ekipler.md) var; burada tek cümlelik özet:

| Takım | Ne yapar? |
|---|---|
| **Blue Team** (Mavi) | Kurumu savunur: sistemleri izler, saldırıları tespit eder, engeller ve müdahale eder. |
| **Red Team** (Kırmızı) | İzinli olarak gerçek bir saldırgan gibi davranıp savunmanın açıklarını bulur. Saldırıyı bilmeden etkili savunma yapılamayacağı için önemlidir. |
| **Purple Team** (Mor) | Mavi ve kırmızı takımın birlikte çalışmasını ve birbirinden öğrenmesini sağlar. |

## 3. Kale Benzetmesi

Siber güvenliği anlamanın kolay bir yolu, bir kaleyi savunmayı düşünmektir:

| Kale dünyasında | Siber dünyada |
|---|---|
| **Hazine** | Değerli verilerimiz ve bilgilerimiz |
| **Kale surları** | Güvenlik duvarı gibi çevre savunmaları |
| **Hazinenin kilitli sandığı** | Şifreleme: sur aşılsa bile içindekini okunamaz kılar |
| **Muhafızlar** | Kimin girip çıktığını denetleyen kimlik doğrulama ve erişim kontrolleri |
| **Kralın tuttuğu "deneme saldırganları"** | Sızma testi uzmanları / Red Team: zayıf noktaları gerçek saldırıdan önce bulmak için saldırı simülasyonu yapar |
| **Hırsızlar** | Hazineyi çalmak için sürekli yol arayan siber tehditler |

## 4. Kurumda Kim Ne Yapar?

Bir kurumun siber güvenliği tek kişinin işi değildir; farklı roller birlikte çalışır. Bu rollerin ayrıntısı [06 numaralı notta](06-is-rolleri.md):

- **CISO:** Kurumun güvenlik stratejisini ve riskini yönetir.
- **Güvenlik Mimarı:** Güvenlik açısından sağlam bir yapının tasarımını yapar.
- **Sızma Testi Uzmanı:** Yetkili saldırı simülasyonlarıyla açıkları bulur.
- **Güvenlik Analisti:** Sistemleri sürekli izleyip olası tehditleri tespit eder.

> **Kısaca:** Dijital dünya istemci, sunucu, ağ, internet ve buluttan oluşur. Güvenlik; saldıran (Red), savunan (Blue) ve ikisini buluşturan (Purple) tarafların bir arada düşünülmesiyle anlaşılır.
