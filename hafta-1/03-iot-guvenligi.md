# 03 – IoT (Nesnelerin İnterneti) Güvenliği

> Hazırlayan: Eyüp

## 1. IoT Nedir?

IoT (Internet of Things), günlük hayatta kullandığımız fiziksel nesnelerin (akıllı saatler, güvenlik kameraları, buzdolapları, akıllı ampuller, hatta sanayideki sensörler) içine yerleştirilen çip ve yazılımlar sayesinde internete bağlanıp birbirleriyle ve bizimle veri alışverişi yapmasıdır. Eskiden internete yalnızca bilgisayar ve telefonlar bağlıydı; artık etrafımızdaki hemen her eşya bu ağın parçası.

## 2. IoT Neden Güvenlik Açısından Kritik?

İnternete bağlanan her yeni cihaz, saldırgan için sisteme girebileceği yeni bir **giriş kapısı** demektir. IoT cihazlarını riskli yapan başlıca nedenler:

| Risk | Açıklama |
|---|---|
| **Zayıf donanım** | Bu cihazlar genelde küçük, ucuz ve tek göreve (görüntü aktarmak, ısı ölçmek gibi) göre üretilir. Güçlü şifreleme ya da gelişmiş güvenlik yazılımı çalıştıracak işlemci gücü çoğu zaman yoktur. |
| **Varsayılan parola ve güncelleme eksikliği** | Birçok cihaz fabrikadan `admin / 1234` gibi basit bilgilerle çıkar ve kullanıcılar bunları değiştirmez. Üstelik pek çok cihaz, açık bulunduğunda otomatik güncelleme almaz. |
| **Botnet riski** | Saldırganlar güvenlik açığı olan binlerce, hatta milyonlarca kamerayı ya da modemi sahiplerinin haberi olmadan ele geçirip "zombi cihaza" çevirebilir. Bu cihazlar tek bir hedefe aynı anda yönlendirilince devasa DDoS saldırıları ortaya çıkar. Bunun en bilinen örneği Mirai botnet'i ve 2016 Dyn saldırısıdır ([04](04-siber-tehditler.md)). |
| **Sanal tehdidin fiziksel hayata taşması** | Klasik bir saldırıda veriler çalınır. IoT'de ise ele geçirilen bir akıllı kilit, bebek kamerası, tıbbi cihaz ya da araç doğrudan fiziksel güvenliğimizi ve mahremiyetimizi tehdit eder. |

## 3. Vaka: Fransa'da Süpermarket Soğutma Sistemleri (Ekim 2026)

> **Not:** Bu olay ev tipi akıllı buzdolaplarını değil, süpermarketlerin **endüstriyel soğutma yönetim sistemlerini** hedef aldı. Soruşturma sürdüğü için ayrıntılar değişebilir; güncel bilgi için aşağıdaki kaynaklara bakın.

**Ne oldu?**

- 11–12 Ekim 2026 gecesi, Fransa'da birçok büyük market zincirinin yüzlerce mağazasında soğutma sistemleri uzaktan ele geçirildi. Etkilenen perakendeci sayısı bazı haberlerde yaklaşık 700 olarak verildi.
- Saldırganlar, soğutma yönetim cihazlarındaki **buz çözme (defrost)** işlevini sürekli ve yüksek şiddette çalıştırdı. Dolap sıcaklığı bazı yerlerde yaklaşık 50 °C'ye kadar çıktı.
- Sonuç: büyük miktarda gıda çöpe gitti, birkaç mağazada duman ve yangın yaşandı.
- Fransa'nın ulusal siber olay müdahale ekibi CERT-FR olayla ilgili uyarı yayımladı. Etkilenen sistemler arasında Danfoss üretimi soğutma kontrol cihazları vardı.
- Kasım 2026'da Fransız yetkililer saldırıyı İran bağlantılı bir gruba atfetti; soruşturma devam ediyor.

**Neden mümkün oldu?**

Marketlerdeki soğutma yönetim cihazları, bakım firmaları sıcaklığı **uzaktan** ayarlayabilsin diye internetten erişilebilir bırakılıyor. Haberlere göre etkilenen sistemler arasında, üreticinin güncellemeye çağırdığı eski sürümler vardı ve bu tür cihazlardaki açıklar Ağustos 2026'da bir güvenlik firması tarafından kamuoyuna duyurulmuştu. Saldırganların izlediği kesin yolun ayrıntıları resmî olarak tam netleşmemişti; yine de olay, aşağıdaki dersleri çok net gösteriyor.

**Çıkarılacak dersler**

1. **Uzaktan bakım kapısı bir saldırı yüzeyidir.** Yönetim arayüzleri internete doğrudan açılmamalı; VPN, çok faktörlü kimlik doğrulama ve IP kısıtlaması arkasında olmalıdır.
2. **Yama ve ömrünü doldurmuş (EOL) cihaz yönetimi** bir güvenlik konusudur; güncellenmeyen cihaz zamanla açık kapıya dönüşür.
3. **Kendi varlıklarımızın dışarıdan nasıl göründüğünü** bilmeliyiz. Shodan ve Censys gibi servisler, internete açık cihazları herkesin görebileceği şekilde listeler.
4. Saldırganın hedefi veri çalmak olmayabilir; **fiziksel zarar ve operasyonel kesinti** de hedef olabilir.

## 4. IoT Cihazlarını Nasıl Koruruz?

| Önlem | Ne işe yarar? |
|---|---|
| **Ağ izolasyonu** (VLAN / misafir ağı) | IoT cihazları (kamera, akıllı priz vb.) bilgisayarların ve sunucuların bulunduğu kritik ağdan ayrı bir sanal ağa alınır. Bir kamera ele geçirilse bile saldırganın ana sistemlere ulaşması çok zorlaşır. (Tek başına mutlak koruma sağlamaz; ağlar arası trafik de güvenlik duvarıyla kısıtlanmalıdır.) |
| **Hafif protokoller ve güvenli iletişim** | Standart bilgisayarların ağır protokolleri küçük cihazların işlemcisini yorabilir. Bu cihazlarda **MQTT** ve **CoAP** gibi hafif protokoller yaygındır. Güvenlik için bunların şifreli sürümleri kullanılır: MQTT over TLS (MQTTS), CoAP over DTLS. |
| **Donanım tabanlı kimlik** (Secure Element / TPM) | Üretim sırasında cihaza, kopyalanması çok zor özel bir güvenlik çipi yerleştirilir. Cihaz ağa bağlanırken "yetkili cihaz benim" demek için bu çipteki kriptografik anahtarları kullanır. |
| **Güvenli önyükleme** (Secure Boot) ve **imzalı güncellemeler** (OTA) | Cihaz açılırken yazılımın değiştirilip değiştirilmediği kontrol edilir; zararlı kod yüklenmişse cihaz başlamaz. Güncellemeler üreticinin dijital imzası olmadan kabul edilmez. |
| **Sıfır güven (Zero Trust) ve dış erişimi kısıtlama** | Sıfır güven, "ağın içinde olması güvenilir olduğu anlamına gelmez; her erişimi doğrula" yaklaşımıdır. Cihazların internete doğrudan açılması engellenir, yalnızca gerekli üretici sunucularıyla konuşmalarına izin verilir ve varsayılan parolalar ilk kurulumda zorunlu olarak değiştirilir. |

> **Kısaca:** IoT cihazları küçük, ucuz ve çoğu zaman bakımsızdır; bu yüzden saldırganların favori hedefidir. Varsayılan parolayı değiştir, güncelle, ağdan izole et, internete doğrudan açma.

## Kaynaklar

- CNN, "What to know about the cyberattack that targeted supermarket refrigeration systems in France" (14 Ekim 2026): https://www.cnn.com/2026/10/14/europe/france-cyberattack-supermarket-fridges-intl
- The Hacker News, "Attackers Heat French Supermarket Fridges Up to 50°C by Hijacking Danfoss Controllers" (Ekim 2026): https://thehackernews.com/2026/10/attackers-heat-french-supermarket.html
- BleepingComputer, "Cyberattack shuts down refrigerators at French supermarkets" (12 Ekim 2026): https://www.bleepingcomputer.com/news/security/cyberattack-shuts-down-refrigerators-at-french-supermarkets/
- EUalive, atıf haberi (10 Kasım 2026): https://eualive.net/france-officially-accuses-iran-of-orchestrating-massive-supermarket-refrigeration-cyberattack/
