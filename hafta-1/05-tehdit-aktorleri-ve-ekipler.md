# 05 – Tehdit Aktörleri ve Siber Güvenlik Ekipleri

> Hazırlayan: Emirhan

## 1. Tehdit Aktörleri (Threat Actors)

Tehdit aktörü, bir kişiye ya da kuruma yönelik siber saldırı düzenleyen kişi veya gruptur.

### Ekip olarak çalışan tehdit aktörleri

Organize tehdit aktörü ekipleri, özel yetenek ve deneyime sahip kişilerden oluşur. Bireylerin zekâsı ve deneyimi önemlidir; ama ekibi asıl bir arada tutan, yeteneklerin birbirini **tamamlayacak şekilde** kullanılabilmesidir. Hedefleri genellikle karmaşık ve gelişmiş (sofistike) siber saldırılar düzenlemektir.

Kullandıkları teknikler bakımından Red Team'e benzerler. Aradaki fark **niyet ve yetkidir**: Red Team kurumu güçlendirmek için izinle çalışır; tehdit aktörü ise zarar vermek ya da kazanç sağlamak için izinsiz çalışır, korumaları aşma nedeni kötü amaçlıdır.

Ekip üyelerinin her biri farklı bir alanda uzmandır:

| Uzmanlık | Ne yapar? |
|---|---|
| **Zararlı yazılım geliştiriciler** | Saldırdıkları kuruma özel malware geliştirir. |
| **Ağ uzmanları** | Karmaşık kurum ağlarını haritalar ve zayıf noktaları bulur. Bir **dayanak noktası (foothold)** elde ettikten sonra bulundukları ağdan daha izole ve daha değerli ağlara geçmeye çalışır; zarar bu şekilde büyür ([yatay hareket](04-siber-tehditler.md)). |
| **Sosyal mühendisler** | İnsanları ikna ve manipüle etmede yetkindir: iletişim becerisi, rol yapma, sahte kimlik ve inandırıcı senaryolar. |
| **Veri analistleri / mühendisleri** | Çalınan verileri sınıflandırır ve değerini belirler (satışa çıkarma, şantaj vb.). |
| **Ekip lideri** | Hedefleri, stratejiyi ve planı belirler. |

### Yalnız çalışan aktörler

Tehdit aktörlerinin mutlaka ekip hâlinde çalışması gerekmez. Gerekli tüm alanlarda kendini geliştirmiş kişiler operasyonu tek başına da yürütebilir. Motivasyonlar farklı olabilir: **kişisel amaçlar, protesto, para ve ideoloji**. Bunların yanında devlet destekli gruplar da vardır (bkz. [APT](04-siber-tehditler.md)).

### Banka soygunu benzetmesi

Tehdit aktörü ekibini bir banka soyguncuları ekibi gibi düşünün. Herkesin ayrı bir rolü var:

| Soygun dünyasında | Siber saldırıdaki karşılığı |
|---|---|
| **Gözcü (scout):** Bankayı dolaşır, haritasını çıkarır, güvenliklerin yerini belirler. | **Bilgi toplama (keşif):** Zafiyetler, sistem yapılandırması, çalışanların alışkanlıkları. |
| **Çilingir:** Fiziksel kilitleri, kapıları ve alarmları aşmakta ustadır. | **Zafiyet sömürme:** Bulunan açıkları sessizce, logları fazla kirletmeden kullanmak. |

### Sessiz ve gürültülü saldırılar

Tehdit aktörleri çoğunlukla **fark edilmemeye** çalışır. Dikkat çeken, yani "gürültülü" yöntemlere örnekler:

- Brute force (çok sayıda parola deneme)
- Antivirüs tarafından yakalanan zararlı yazılımlar
- Çok belli olan oltalama (phishing) saldırıları

---

## 2. Kırmızı Takım (Red Team)

Red Team, bir tehdit aktörü ekibini **taklit eder**; ama amacı kuruma zarar vermek değildir. Gerçekçi bir saldırı senaryosuyla kurumun savunmasını test eder, açıkları raporlar, çalışanların bu tür senaryolara ne kadar hazırlıklı olduğunu ölçer (ör. phishing duyarlılığı) ve uygunsa fiziksel güvenliği bile sınar. Gerçek zarar oluşturmamaya çalışır: zarar verebileceği noktaya kadar gelir ve **ulaştığı yolu raporlar**.

### Sızma testi ile Red Team aynı şey değil

| | Rutin sızma testi | Red Team |
|---|---|---|
| **Amaç** | Sistemin bir kısmını (yapılandırma hataları, yaygın bilinen açıklar gibi) test etmek | Gerçekçi bir saldırgan gibi hedefe ulaşmayı deneyerek kurumun tespit ve müdahale yeteneğini ölçmek |
| **Kapsam** | Dar ve tanımlı | Geniş: teknoloji, çalışanlar, fiziksel güvenlik, birlikte çalışılan kurumlar (sözleşmenin izin verdiği ölçüde) |
| **Gizlilik** | Genelde gerekmez | Sessiz kalmaya çalışır; savunma ekibi çoğu zaman bilgilendirilmez |
| **Süre** | Daha kısa | Haftalar, hatta aylar |
| **Yöntem** | Bilinen açıklar ve yapılandırma hataları | Küçük zayıflıkları zincirleyerek tehlikeli bir senaryo kurmak; hedefe özel araç ve teknikler (çok nadiren zero-day) |

### Çalışma şekli

- **Uzmanlık dağılımı:** Üyeler tehdit aktörlerinde olduğu gibi farklı alanlarda uzmandır. Biri çalışanlara ikna edici oltalama e-postaları göndermeye odaklanırken, bir başkası kilitsiz bir kapı bulmaya ya da bir görevliyi kısıtlı alana girmek için ikna etmeye çalışabilir. Red Team bu çabaları koordine ederek hem teknolojiyi hem insan davranışını kapsayan karmaşık açıkları ortaya çıkarır.
- **Haberdar olanlar:** Genellikle yalnızca sınırlı sayıda yönetici bilir; çalışanlar ve savunma ekibi çoğunlukla bilgilendirilmez.
- **Yetki:** Hedef alan içinde kaldıkları ve sözleşme süresince yaptıkları faaliyetler **sözleşme ve belgelerle meşrudur**. Aynı faaliyetler yazılı yetki olmadan yapılırsa suçtur.
- **Pasif keşif (passive recon):** Uzun süreli planlama sırasında kurumun web siteleri, çalışan profilleri ve herkese açık bilgiler incelenir (OSINT). Bu bilgiler zaten herkese açık olduğundan hedefle doğrudan temas kurulmaz ve kurum alarma geçmez.
- **Raporlama:** Her adım titizlikle kaydedilir; neyin işe yarayıp neyin yaramadığı not edilir. Sözleşme sonunda hangi sistemlere nasıl girildiği, hangi verilere ulaşıldığı ve savunma önerileri raporlanır. Rapor genellikle üst düzey bir yöneticiye, yani **CISO'ya** ([06](06-is-rolleri.md)) iletilir.

### Amaçları

- Rutin testlerin kaçırdığı zayıflıkları bulmak ya da küçük zayıflıkların zincirlenerek tehlikeli bir senaryoya dönüşmesini önceden görüp engellemek
- Kurumun risk yönetimini, saldırıya hazırlık düzeyini ve savunma yeteneğini sınamak
- Gerçek saldırganların bulacağı zaafiyetleri **onlardan önce bulup kapatmak**

---

## 3. Mavi Takım (Blue Team)

Blue Team, kurumun savunmadaki ilk hattıdır. Kırmızı saldırırken mavi tam tersini yapar: kurumun dijital yapısını ve varlıklarını korur. Kurumu bir vücut olarak düşünürsek, Blue Team **bağışıklık sistemi** gibidir.

### Kimler çalışır?

| Rol | Görevi |
|---|---|
| **Güvenlik analistleri** (Security Analysts) | Ağları ve sistemleri sürekli izleyip şüpheli etkinlik, anormallik ve olası saldırıları tespit eder. |
| **Olay müdahale uzmanları** (Incident Responders) | Saldırı gerçekleştiğinde tehdidi analiz eder, kontrol altına alır ve zararı en aza indirmeye çalışır. |
| **Tehdit avcıları** (Threat Hunters) | Henüz tespit edilmemiş tehditleri ve açıkları proaktif olarak arar. |
| **Güvenlik mühendisleri** (Security Engineers) | Güvenlik sistemlerini (güvenlik duvarı, erişim kontrolü vb.) tasarlar, kurar ve yönetir. |

Çoğu kurumda Blue Team faaliyetlerinin merkezinde **SOC (Security Operations Center)** bulunur; güvenlik operasyonlarının yönetildiği, genellikle 7/24 çalışan merkezdir ([06](06-is-rolleri.md)).

### Blue Team'in döngüsü: Koru → İzle → Müdahale Et → Geliştir

1. **Koru:** Güvenlik duvarı, erişim kontrolü, şifreleme ve düzenli güvenlik güncellemeleri gibi önlemleri uygulamak.
2. **İzle:** Sistemleri ve ağ trafiğini sürekli takip ederek tehditleri tespit etmek. Bunun için SIEM, IDS ve EDR gibi araçlar kullanılır ([02](02-ag-ve-uygulama-guvenligi.md)).
3. **Müdahale et:** Saldırı olduğunda araştırmak, yayılmasını engellemek, tehdidi ortadan kaldırmak ve sistemleri tekrar çalışır hâle getirmek.
4. **Geliştir:** Diğer departmanlarla iş birliği yapmak, çalışanları eğitmek ve ekibin teknik bilgisini sürekli geliştirmek.

> **Kısaca:** Blue Team'in görevi saldırıları önlemek, tehditleri tespit etmek, saldırılara müdahale etmek ve kurumu bir sonraki saldırıya karşı daha güçlü hâle getirmektir.

---

## 4. Mor Takım (Purple Team)

Mor takım, mavi ve kırmızı takımın **birlikte çalışmasıdır**. Çoğu zaman ayrı bir kalıcı ekipten çok, bu iş birliğini sağlayan bir yöntem ya da ortak çalışma olarak düşünülür.

Tipik bir döngü şöyle işler:

1. Kırmızı taraf bir saldırı tekniğini dener.
2. Mavi taraf bunu tespit edip edemediğine bakar; edemediyse tespit yöntemi birlikte geliştirilir.
3. Teknik yeniden denenir, savunmanın işe yarayıp yaramadığı görülür.

İki taraf birbirinden öğrenir: saldıranlar kurumun iç yapısını ve nasıl savunulduğunu daha iyi anlar; savunanlar ise bir saldırganın zihniyetini, kullandığı araçları ve sessizliği nasıl sağladığını öğrenir. Böylece iki taraf birbirini sürekli daha iyiye iter ve kurum değişen tehditlere uyum sağlayabilen, etkili bir güvenlik duruşu kazanır.

---

## Özet Tablo

| | Tehdit aktörü | Red Team | Blue Team | Purple Team |
|---|---|---|---|---|
| **Yetki** | Yok (izinsiz) | Var (sözleşmeli) | Var (kurum içi) | Var |
| **Amaç** | Zarar vermek / kazanç | Açıkları ve hazırlığı test etmek | Kurumu savunmak | İki tarafın birbirini geliştirmesini sağlamak |
| **Yaklaşım** | Saldırı | Kontrollü saldırı simülasyonu | Savunma, tespit, müdahale | Ortak çalışma ve bilgi paylaşımı |
