# 02 – Ağ Güvenliği ve Uygulama Güvenliği

> Hazırlayan: Eyüp

Bu notta Blue Team'in ([05](05-tehdit-aktorleri-ve-ekipler.md)) bir sistemi kurarken ve işletirken kullandığı temel yapıları, ardından yazılım tarafındaki güvenlik ilkelerini ve teknik olmayan ama kritik üç konuyu (OPSEC, iş sürekliliği, fiziksel güvenlik) ele alıyoruz.

## 1. Ağ Güvenliğinin Temel Araçları

| Araç | Ne yapar? | Akılda kalsın |
|---|---|---|
| **Güvenlik duvarı (Firewall)** | Güvenilen iç ağ ile güvenilmeyen dış ağ arasında durur; önceden tanımlanmış kurallara göre hangi trafiğin geçeceğine karar verir. | Giriş kapısındaki kontrol noktası |
| **IDS** (Intrusion Detection System) | Ağdaki ya da sistemdeki şüpheli etkinliği fark eder ve **uyarı üretir**. Kendisi engellemez. | Alarm sistemi |
| **IPS** (Intrusion Prevention System) | IDS gibi şüpheli etkinliği algılar, ek olarak trafiği **otomatik engeller**. | Alarma bağlı otomatik bariyer |
| **SIEM** (Security Information and Event Management) | Güvenlik duvarı, sunucu ve uygulamalar gibi birçok kaynaktan gelen **log kayıtlarını** tek yerde toplar, birbirleriyle ilişkilendirip analiz eder; şüpheli örüntülerde alarm üretir. | Tüm kameraların izlendiği kontrol odası |
| **Güvenlik açığı tarayıcıları** | Sistem ve uygulamalardaki bilinen zayıflıkları tarar ve listeler (ör. Nessus, OpenVAS). | Kapı ve pencereleri tek tek kontrol eden denetçi |
| **Sızma testi araçları** | Yetkili bir test kapsamında saldırıyı simüle ederek açıkların gerçekten kullanılıp kullanılamadığını gösterir (ör. Metasploit, Burp Suite). | Kontrollü deneme saldırısı |
| **Erişim kontrol sistemleri** | Kullanıcının kim olduğunu doğrular (*kimlik doğrulama*) ve neye erişebileceğine karar verir (*yetkilendirme*). | Kimlik kartı ve hangi kapıyı açabildiği |
| **VPN** | Herkese açık internet üzerinde şifreli bir tünel kurarak verinin gizliliğini ve bütünlüğünü korur. Örneğin uzaktan çalışan personelin şirket kaynaklarına güvenli bağlanmasını sağlar. | Güvenli özel geçit |

> **IDS ve IPS'i karıştırmayın:** IDS "gördüm, haber veriyorum" der; IPS "gördüm, durduruyorum" der.

## 2. Uygulama Güvenliği

Uygulama güvenliğinin amacı, uygulamaların işlediği verinin ve etkileştiği sistemlerin **gizlilik**, **bütünlük** ve **erişilebilirlik** özelliklerini koruyacak şekilde geliştirilmesini ve sürdürülmesini sağlamaktır.

Uygulama güvenliği, yazılım bittikten sonra üstüne yapıştırılan bir yama değildir. Tıpkı bir binanın temeline sağlam malzeme koymak gibi, **ilk kod satırı yazılırken başlar** ve hem ilk geliştirmede hem de sonraki güncellemelerde sürer. Geliştiriciler, SQL enjeksiyonu, XSS ve arabellek taşması (buffer overflow) gibi yaygın açıklara dirençli kod yazarak bu süreçte çok önemli rol oynar.

### 2.1 CIA Üçlüsü

| İlke | Anlamı | Bozulursa nasıl görünür? |
|---|---|---|
| **Gizlilik** (Confidentiality) | Veriye yalnızca yetkili kullanıcıların, rollerin veya servislerin erişebilmesi. | Adres çubuğundaki `user_id=101` değerini `100` yapıp başkasının bilgilerini görmek. Bu tür hataya *IDOR* (Insecure Direct Object Reference) denir; uygulama "bu kayıt senin mi?" diye kontrol etmemiştir. |
| **Bütünlük** (Integrity) | Verinin ve sistemin yetkisiz kişilerce istenmeyen şekilde değiştirilmemesi, silinmemesi ve bozulmaması. | Sepetteki fiyatı sıfır ya da eksi yapıp ödeme yapmak. Fiyat sunucuda doğrulanmamıştır. |
| **Erişilebilirlik** (Availability) | Uygulamanın ihtiyaç duyulduğunda kesintisiz kullanılabilir olması. | DDoS saldırısıyla sitenin erişilemez hâle gelmesi ([04](04-siber-tehditler.md)). Veri gizli ve sağlam olsa bile sistem ayakta değilse işe yaramaz. |

Bazı ipuçları:

- **"Bütünlük" kelimesi:** Günlük dilde "parçaların bir arada olması" gibi anlaşılır. Burada ise verinin yetkisiz değişikliğe uğramadan doğru ve güvenilir kalması anlamına gelir.
- Üç ilke birbirine bağlıdır; biri eksikse güvenli bir ortamdan söz edilemez. Bazen de birbirleriyle dengelenmeleri gerekir (ör. çok sıkı erişim kuralları erişilebilirliği zorlayabilir).

### 2.2 Güvenli Yazılım Geliştirmenin Temel İlkeleri

**1. Kullanıcı girdisine asla güvenme (Input Validation).**
Form alanlarına ya da API isteklerine girilen her veri potansiyel tehdit sayılmalı; tür, uzunluk ve biçim **sunucu tarafında** doğrulanmalıdır (tarayıcıdaki kontroller kolayca atlatılabilir). Doğrulanmayan girdi şu tür açıklara yol açar:

- **SQL enjeksiyonu:** Girdinin veritabanı sorgusunun bir parçası gibi çalıştırılması.
- **XSS (Cross-Site Scripting):** Girdinin sayfaya filtrelenmeden basılıp başka kullanıcıların tarayıcısında kod çalıştırması.
- **Buffer overflow:** Ayrılan bellek alanından fazla veri yazılması.

**2. En az yetki ilkesi (Principle of Least Privilege).**
Hem kullanıcılara hem sistem bileşenlerine yalnızca işlerini yapmaları için gereken en düşük yetki verilir.

**3. Güvenli kimlik doğrulama ve oturum yönetimi.**
Parolalar açık metin yerine güçlü algoritmalarla *hash*'lenerek saklanır (tuzlama ve bcrypt/Argon2 gibi yavaş algoritmalar tercih edilir). Oturum anahtarları tahmin edilemeyecek şekilde üretilir.

**4. Hata mesajlarını kısıtlama.**
Sistem hata verdiğinde ekrana veritabanı yapısı ya da kod satırı dökülmez; kullanıcıya genel bir uyarı gösterilir, teknik ayrıntı yalnızca sunucudaki loglarda tutulur.

Bir giriş ekranını düşünün:

| Mesaj | Değerlendirme |
|---|---|
| "Bu e-posta adresi kayıtlı, ancak şifre hatalı." | ❌ Bu adresin sistemde kayıtlı olduğunu ele verir. |
| "Böyle bir kullanıcı bulunamadı." | ❌ Hangi adreslerin kayıtlı **olmadığını** ele verir. |
| "E-posta adresi veya şifre hatalı." | ✅ Hangisinin yanlış olduğunu söylemez. |

İlk iki mesaj, saldırganın hangi e-postaların kayıtlı olduğunu tek tek denemeyle listelemesine (*kullanıcı numaralandırma*) izin verir. Bu liste hedefli oltalama ve parola deneme saldırılarında işe yarar. Aynı mantık kayıt ve parola sıfırlama formları için de geçerlidir.

## 3. OPSEC (Operasyonel Güvenlik)

OPSEC, pahalı güvenlik duvarları, şifreleme algoritmaları ya da yazılım korumalarıyla ilgili bir konu değildir. Saldırganın gözünden bakıp **"Bu bilgi onların işine yarar mı?"** sorusunu sorma disiplinidir; amaç, saldırgana en küçük bir ipucu bile vermemektir.

Güvenlik kamerası örneği: Kamera almak bir güvenlik önlemidir. OPSEC ise kameranın **nereye, nasıl takılacağını** ve bu seçimlerin dışarıya hangi ipuçlarını verdiğini düşünür. Önemli olan araç değil, onu kullanış biçimidir.

Kurumsal dünyadan örnekler:

- Çalışanların sosyal medyada iç yapıyı, kullanılan teknolojileri ya da ekran/rozet görünen ofis fotoğraflarını paylaşması
- Hata sayfalarında yazılım adı ve sürüm bilgisinin görünmesi
- Açık bir kod deposuna yanlışlıkla parola ya da anahtar yüklenmesi

## 4. İş Sürekliliği ve Felaket Kurtarma

Bu alanda çalışanlar sistemde olabilecek anormal, beklenmedik durumlar için hazırlık yapar. Amaç, bir sorun yaşandığında işlerin aksamasını ve veri kaybını en aza indirmektir:

- **Yedek sunucu:** Ana sunucuya saldırı olursa ya da arıza çıkarsa hizmet hemen yedek sunucuya devredilir.
- **Kapasite artırma:** Sunucuya beklenenden fazla istek gelirse çökmemesi için bant genişliği ve sunucu kapasitesi artırılır.

Kısaca: **iş sürekliliği** hizmeti ayakta tutmaya, **felaket kurtarma** ise kötü bir olaydan sonra sistemi ve veriyi geri getirmeye odaklanır.

## 5. Fiziksel Güvenlik

Sanal dünyada sağladığımız her güvenlik, sonunda fiziksel cihazlara dayanır. Sunucular pahalıdır ve başlarına bir şey geldiğinde işler durur; bu yüzden donanımın güvenliği de önemlidir:

- Sunucu odalarına **yetkisiz girişin engellenmesi** (kartlı giriş, kamera, kayıt)
- Aşırı ısınmayı önleyecek **yeterli soğutma**
- Deprem, yangın ve sel gibi afetlere **dayanıklı tesisler**

> **Kısaca:** Ağ güvenliği araçları saldırıyı tespit eder, engeller ve kayıt altına alır. Uygulama güvenliği ilk kod satırından itibaren CIA üçlüsünü düşünerek geliştirmeyi gerektirir. OPSEC, iş sürekliliği ve fiziksel güvenlik de zincirin parçalarıdır.
