# 04 – Yaygın Siber Tehditler

> Hazırlayan: Selenay

Bu notta şu konuları işliyoruz:

1. DoS ve DDoS saldırıları, botnet
2. Fidye yazılımları (Ransomware)
3. Sosyal mühendislik
4. İç tehditler
5. Gelişmiş Sürekli Tehditler (APT)

---

## 1. DoS ve DDoS Saldırıları

- **DoS (Denial of Service – Hizmet Reddi):** Tek bir kaynaktan hedefe çok sayıda istek gönderilerek ağ ya da sistem kaynaklarının tüketilmesi; böylece normal kullanıcıların hizmete erişiminin engellenmesi ya da zorlaşmasıdır.
- **DDoS (Distributed Denial of Service – Dağıtık Hizmet Reddi):** Aynı saldırının tek kaynak yerine, genellikle binlerce farklı kaynaktan eş zamanlı yapılmasıdır.

Bir web sitesi, aynı anda belirli sayıda müşteriye hizmet verebilen bir dükkâna benzer. Saldırgan dükkânı o kadar çok sahte müşteriyle doldurur ki gerçek müşteriler içeri giremez.

DoS/DDoS'un doğrudan hedefi veri çalmak ya da sunucuyu ele geçirmek değil, **erişilebilirliği** ([CIA üçlüsü](02-ag-ve-uygulama-guvenligi.md)) bozmaktır. (Bazı durumlarda DDoS, başka bir saldırıdan dikkati dağıtmak için de kullanılır.)

### Botnet nedir?

Botnet, saldırganın uzaktan kontrol ettiği, ele geçirilmiş cihazlardan (*bot*) oluşan ağdır. Cihazların sahipleri çoğu zaman durumdan habersizdir. DDoS saldırıları genellikle bu ağlar üzerinden yapılır.

### Üç ana kategori

DoS/DDoS saldırıları, tüketmeyi hedefledikleri kaynağa göre üçe ayrılır.

**1) Hacimsel saldırılar (Volumetric)**
Amaç, hedefin internet bağlantı kapasitesini (bant genişliğini) aşırı trafikle doldurmaktır. Yol dolunca meşru trafik de geçemez; tıpkı tıkalı bir otoyolda ambulansın bile ilerleyememesi gibi.
Örnek: **UDP Flood**.

**2) Protokol saldırıları (Protocol)**
Ağ protokollerinin çalışma mantığındaki zayıflıkları kullanarak sunucuların ve ağ cihazlarının bağlantı tablosu ile oturum takibi gibi kaynaklarını tüketir.
Örnek: **SYN Flood**. TCP bağlantısı normalde üç adımda kurulur (*üçlü el sıkışma*):

1. İstemci `SYN` gönderir.
2. Sunucu `SYN-ACK` ile yanıt verir ve bu bağlantı için kaynak ayırır.
3. İstemci `ACK` ile onaylar; bağlantı kurulur.

SYN Flood'da saldırgan çok sayıda `SYN` gönderir ama son `ACK`'i hiç göndermez. Sunucu yarı açık bağlantılar için kaynak ayırmaya devam eder ve bağlantı yönetimi kapasitesi dolabilir.

**3) Uygulama katmanı saldırıları (Application Layer)**
Doğrudan sunucuda çalışan uygulamayı hedef alır. Normal kullanıcı isteklerine benzeyen yoğun istekler uygulamanın işlemci, bellek ya da veritabanı kaynaklarını tüketir; bu yüzden meşru trafikten ayırt etmek zordur.
Örnek: **HTTP Flood**. Web sunucusuna gelen yoğun istekler nedeniyle sitenin yavaşlaması ya da çökmesi.

| Saldırı türü | Hedeflenen kaynak | Örnek |
|---|---|---|
| Volumetric | Bant genişliği | UDP Flood |
| Protocol | Bağlantı ve protokol kaynakları | SYN Flood |
| Application Layer | CPU, RAM, veritabanı | HTTP Flood |

### Vaka: 2016 Dyn Saldırısı ve Mirai Botnet

**DNS nedir?** DNS, internetin telefon rehberi gibidir. İnsanlar web sitelerine alan adlarıyla (`google.com`), bilgisayarlar ise IP adresleriyle ulaşır. DNS, alan adlarını IP adreslerine çevirir. Tarayıcıya `google.com` yazdığınızda cihazınız önce DNS'ten bu adın IP adresini öğrenir, sonra o sunucuya bağlanır.

**Ne oldu?** Dyn, birçok büyük platformun alan adı çözümleme (DNS) hizmetini sağlayan bir şirketti. **21 Ekim 2016'da** büyük ölçekli bir DDoS saldırısının hedefi oldu:

1. **Mirai** adlı zararlı yazılım, güvenliği zayıf IoT cihazlarını (örneğin kameralar, kayıt cihazları, modemler) ele geçirdi. Mirai'nin kullandığı yöntemlerden biri, cihazların **fabrika varsayılan kullanıcı adı ve parolalarını** denemekti ([IoT güvenliği](03-iot-guvenligi.md)).
2. Bu cihazlar saldırganın kontrolündeki botlara dönüştü.
3. Botnet, Dyn'in DNS altyapısına yoğun trafik gönderdi.
4. Dyn'in DNS hizmetinde kesintiler yaşandı.
5. Sonuç olarak Twitter, Reddit, Netflix ve GitHub gibi birçok popüler servise erişimde sorun çıktı.

**Önemli nokta:** Saldırının doğrudan hedefi Twitter, Netflix ya da GitHub değildi; bu platformların bağlı olduğu **DNS sağlayıcısı** hedef alınmıştı. Tek bir kritik bağımlılığın çökmesi, onu kullanan herkesi etkiler.

---

## 2. Ransomware (Fidye Yazılımı)

Ransomware; bilgisayardaki ya da ağdaki dosyalara erişimi engellemek için verileri şifreleyen ve erişimi geri vermek karşılığında fidye isteyen zararlı yazılım türüdür. Ödeme genellikle Bitcoin gibi kripto para birimleriyle istenir.

### Saldırının dört aşaması

| Aşama | Ne olur? |
|---|---|
| **1. İlk erişim** (Initial Access) | Saldırgan oltalama (phishing), zararlı dosya ya da yazılım açığı gibi yöntemlerle sisteme girer. |
| **2. Şifreleme** (Encryption) | Zararlı yazılım hedef dosyaları şifreler; kullanıcılar bu dosyalara erişemez. |
| **3. Fidye talebi** (Ransom Demand) | Kurbanın karşısına bir fidye notu çıkar ve erişimi geri almak için ödeme istenir. |
| **4. Şifre çözme** (Decryption) | Saldırgan ödeme karşılığında şifre çözme anahtarı vereceğini söyler. Ancak ödeme yapılması verinin geri geleceğini **garanti etmez**. |

> Gerçek saldırılarda bu aşamaların arasında keşif, yetki yükseltme ve yatay hareket gibi adımlar da yer alır (bkz. [APT](#5-gelişmiş-sürekli-tehditler-apt)). Günümüzde birçok grup ayrıca verileri şifrelemeden önce çalıp "ödemezseniz yayımlarız" diyerek **çifte şantaj** yapar; bu durumda yedek almak tek başına yeterli olmaz.

### Türleri

- **Crypto Ransomware:** Dosyaları şifreleyerek erişilemez hâle getirir. Kullanıcı sistemi kullanabilir ama dosyalarını açamaz.
- **Locker Ransomware:** Dosyaları şifrelemek yerine kullanıcının cihaza ya da işletim sistemine erişimini kilitler.

---

## 3. Sosyal Mühendislik

Sosyal mühendislik; insanların güven, merak, korku ya da yardım etme isteği gibi psikolojik özelliklerinden yararlanarak onları bilgi paylaşmaya ya da belirli eylemleri yapmaya yönlendiren manipülasyon yöntemidir. Saldırı sisteme değil, **insana** yöneliktir.

### Kevin Mitnick (1963–2023)

ABD'li bir bilgisayar korsanıydı; sonradan güvenlik danışmanı ve yazar olarak tanındı (*The Art of Deception* adlı kitabı sosyal mühendisliği anlatır). Teknik açıklardan çok insan faktörünü kullanan saldırılarıyla bilinir.

### Vaka: Novell (1992)

Mitnick, Novell'in ağına girmek istiyordu. Hedef olarak şirketin ağ yöneticilerinden **Shawn Nunley**'yi seçti:

1. Mitnick, gece geç saatte Nunley'yi evinden arayıp şirketin başka bir çalışanı gibi davrandı ve gizli bir proje için ağa doğrudan erişim gerektiğini söyledi.
2. Mitnick, Nunley'nin kişinin gerçekten çalışan olup olmadığını kontrol etmek için o çalışanın sesli mesaj kutusunu arayacağını tahmin ediyordu.
3. Bu yüzden önceden, şirketin telefon biriminden birini ikna ederek o sesli mesaj kutusunu **kendi sesiyle** değiştirmişti. Yani Nunley'nin "doğrulama" için aradığı yer, bizzat saldırganın hazırladığı yerdi.
4. Nunley talebi gerçek sandı ve Mitnick'e Novell ağına erişim sağlandı; Mitnick kaynak kod aktarmaya başladı. Nunley hatayı ağdaki hareketleri görünce fark etti, fakat iş işten geçmişti.

**Bu olayın mesajı:** Bir güvenlik prosedürünün bulunması, o prosedürün gerçekten güvenli olduğu anlamına gelmez. Doğrulama kanalı da saldırganın kontrolünde olabilir.

---

## 4. İç Tehditler

İç tehdit; bir kurumun çalışanının, eski çalışanının ya da kurumla yetkili bir ilişkisi olan kişilerin sahip oldukları erişimi **kötüye kullanması** ya da **ihmal etmesi** sonucu kurumun güvenliğini tehlikeye atmasıdır.

| Tür | Açıklama | Örnek |
|---|---|---|
| **Kasıtlı** | Erişim yetkisini bilerek kötüye kullanma | Ayrılmadan önce müşteri verisini kopyalamak, sistemleri sabote etmek |
| **İhmalden kaynaklı** | Kötü niyet olmadan yapılan güvenlik hatası | Veriyi yanlış kişiye e-postalamak, zayıf parola kullanmak, oltalama bağlantısına tıklamak |

Dikkat edilecek nokta: Eski çalışanın erişimleri kapatılmadıysa o kişi de iç tehdit olabilir.

---

## 5. Gelişmiş Sürekli Tehditler (APT)

**APT (Advanced Persistent Threat):** Belirli bir hedefe yönelik, gelişmiş teknikler kullanan ve hedef sistemde **uzun süre fark edilmeden** kalmayı amaçlayabilen siber saldırı faaliyetidir. Genellikle iyi kaynaklı ya da devlet destekli gruplarla ilişkilendirilir.

Üç kelimeyi ayrı ayrı anlayalım:

- **Advanced (Gelişmiş):** Karmaşık teknikler ve farklı saldırı yöntemleri kullanılır.
- **Persistent (Israrcı):** Hedefte uzun süre erişimi sürdürmeye çalışılır.
- **Threat (Tehdit):** Belirli bir kişi, kurum ya da sisteme yönelik güvenlik tehdidi.

### APT saldırı aşamaları

| Aşama | Ne yapılır? |
|---|---|
| **1. Reconnaissance (Keşif)** | Hedef kurumun altyapısı, çalışanları ve olası zayıflıkları araştırılır. |
| **2. Initial Access (İlk Erişim)** | Oltalama ya da yazılım açığı gibi bir yolla sisteme ilk giriş yapılır. |
| **3. Establish Foothold (Dayanak Noktası)** | Erişimin sürdürülebileceği bir konum elde edilir (kalıcılık mekanizmaları). |
| **4. Privilege Escalation (Yetki Yükseltme)** | Sahip olunan erişimden daha yüksek yetkilere ulaşılır. |
| **5. Lateral Movement (Yatay Hareket)** | Ağdaki diğer sistemlere geçilir; saldırının kapsamı genişler. |
| **6. Data Exfiltration (Veri Sızdırma)** | Hedeflenen hassas veriler kurum dışına çıkarılır. |

### Vaka: SolarWinds (2020)

SolarWinds, kurumların ağlarını, sunucularını ve altyapılarını izleyip yönetmek için yazılım geliştiren bir şirkettir. Ürünlerinden **Orion** platformu çok sayıda büyük kurum tarafından kullanılıyordu.

**Saldırı nasıl gerçekleşti?**

1. **Tedarik zinciri saldırısı (Supply Chain Attack):** Saldırganlar SolarWinds'in yazılım geliştirme sürecine sızdı ve Orion güncellemelerine kötü amaçlı kod yerleştirdi.
2. **Güvenilir güncelleme üzerinden yayılma:** Müşteriler normal, imzalı bir güncelleme yüklediklerini düşünüyordu. Güncelleme **SUNBURST** adlı bir arka kapı içeriyordu. Zararlı güncellemeler 2020 baharından itibaren dağıtıldı.
3. **Sistemlere erişim:** Güncellemeyi yaklaşık 18.000 kurum aldı; ancak saldırganlar bunların hepsinde ileri faaliyette bulunmadı.
4. **Yatay hareket ve veri toplama:** Seçilen yaklaşık yüz kadar hedefte saldırganlar ağ içinde ilerledi, erişimlerini genişletti ve hassas bilgilere ulaşmaya çalıştı.
5. **Ortaya çıkması:** Saldırı **Aralık 2020**'de kamuoyuna duyuruldu (güvenlik firması FireEye'ın kendi ihlalini incelemesi sırasında fark edildi). ABD hükümeti 2021'de kampanyayı Rusya Dış İstihbarat Servisi'ne (SVR) atfetti; Rusya suçlamaları reddetti.

**Önemli nokta:** Normalde saldırgan doğrudan hedef kurumun sistemine girmeye çalışır. SolarWinds olayında ise saldırganlar, hedeflerin **güvendiği bir yazılım sağlayıcısını** ele geçirdi. Böylece tedarik zincirindeki tek bir ihlal çok sayıda kurumu riske attı.

> **Kısaca:** DoS/DDoS erişilebilirliği, ransomware veriye erişimi, sosyal mühendislik insanı, iç tehdit yetkiyi, APT ise zamanı ve sabrı kullanır.

## Kaynaklar

- CISA, Alert AA20-352A: *Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations* (SolarWinds)
- Dyn'in 21 Ekim 2016 saldırısına ilişkin kendi analiz yazısı
- Reuters, "Famed hacker Mitnick greets former target" (2002): https://seclists.org/isn/2002/Feb/112
