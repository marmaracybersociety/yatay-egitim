# Değişiklik Notları (GitHub'a yüklemeden önce okuyun)

Bu dosya **depoya konmak için değil**, kulüpteki herkesin neyin neden değiştiğini görebilmesi için hazırlandı. İncelemeyi bitirince silebilirsiniz.

## 1. Genel yapılanlar

- Dört ayrı Google Docs notu, tek bir tarzda (başlık hiyerarşisi, tablolar, "Kısaca" kutuları) altı ayrı `.md` dosyasına ve bir README'ye dönüştürüldü.
- Eyüp'ün 6 sayfalık notu üç dosyaya bölündü (temeller / ağ ve uygulama güvenliği / IoT). Selenay, Emirhan ve Feyza'nın notları birer dosya oldu.
- Sayfa işaretleri ("1/6", "----2.SAYFAYI ATLA") ve konuşmacı notları kaldırıldı (bkz. bölüm 5).
- Aynı konunun birden fazla notta geçtiği yerler (CISO, Red/Blue/Purple, pentester) tek yerde ayrıntılandırıldı, diğerlerinden bağlantı verildi.
- Terimler tutarlı hâle getirildi: *Risk Aktörü* → **Tehdit Aktörü**, *Risk Avcıları* → **Tehdit Avcıları**, *Güvenlik Analizcileri* → **Güvenlik Analistleri**. (Orijinalde aynı belgede hem "Risk" hem "Tehdit" geçiyordu.)

## 2. Teknik düzeltmeler

| Dosya | Orijinalde | Şimdi | Neden |
|---|---|---|---|
| 01 | "Read Team" | Red Team | Yazım hatası |
| 01 | Ağ: "yerel bağlantı"; İnternet: "devasa otoyol" | Ağ: iletişim kurabilen cihazlar bütünü; internet: "ağların ağı" | Ağ yerel olmak zorunda değil; internet ağların birbirine bağlanmasıdır |
| 01 | Bulut: "büyük veri merkezleri" | Sağlayıcıdan kiralanan bilişim kaynakları | Bulut veri merkezinin kendisi değil, onun kiralanmasıdır |
| 01 | Kale: duvarlar = güvenlik duvarı **ve şifreleme** | Surlar = çevre savunması; **sandık = şifreleme** | Şifreleme sur aşılsa bile verinin okunmasını önler, "duvar" gibi çalışmaz |
| 01/06 | CISO: "herkese yetkiyi veren, projelere onay veren" | Strateji, risk, uyum | Feyza'nın bölümüyle çelişiyordu; CISO'nun asıl işi bu |
| 01/06 | Güvenlik Mimarı: "tüm ağı baştan kuran" | Güvenlik mimarisini tasarlayan | Ağı kuran ağ mühendisleri/mimarlarıdır; güvenlik mimarı güvenlik tasarımını çizer |
| 01/05 | Pentester: "red team'den oluşuyor, sürekli saldırıyor" | Yetkili, kapsamı ve süresi belli; Red Team'den farklı | Emirhan'ın bölümü bu farkı zaten anlatıyor |
| 01/06 | Güvenlik Analisti: "sızma testi sonuçlarına göre yenileme tavsiyesi" | İzleme, tespit, ilk analiz | Pentest raporunu pentester yazar; analistin işi 7/24 izleme ve tespit |
| 01 | Blue Team: "içeriden koruyan" | Kurumu savunan | "İçeriden" belirsiz ve yanıltıcıydı |
| 02 | IDS/IPS: "yetkiyi aşan olay olursa gerekeni yapan yapı (trafik polisi)" | IDS **algılar ve uyarır**; IPS ek olarak **engeller** | Asıl fark buydu, açıklama bunu vermiyordu |
| 02 | SIEM: "Olay Yönetimi", "log adreslerini kaydeder" | Açılımı Security Information and Event Management; **log kayıtlarını** toplar, ilişkilendirir, analiz eder | Hem ad hem işlev düzeltildi |
| 02 | `user_id=101` → `100` örneği adsız | **IDOR** olarak adlandırıldı | Bilinen güvenlik açığı sınıfı |
| 02 | Hata mesajları örnekleri bozuk biçimdeydi | Tablo + *kullanıcı numaralandırma* açıklaması | "İki mail örneği" notu buydu; neden kötü olduğu eklendi |
| 02 | "Bütünlük… Türkçedeki bütünlük ile karıştırılmasın" | Kısa bir açıklama notu | **Yorumladım:** Notun kastını tam bilmiyorum, lütfen Eyüp'e doğrulatın |
| 03 | "Fransa'da buzdolabı hacklenme olayı" | **Süpermarket endüstriyel soğutma sistemleri**, 11–12 Ekim 2026 | Ev tipi buzdolabı değildi; ayrıntılar araştırıldı (bkz. bölüm 3) |
| 03 | "Hafif protokoller: MQTTS, HTTPS, CoAP+DTLS" | MQTT ve CoAP hafif protokoller; TLS/DTLS onların **güvenlik katmanı** | HTTPS "hafif" değil; MQTTS/DTLS hafifliği değil güvenliği sağlar |
| 03 | VLAN: "tamamen ayrı… saldırgan sıçrayamaz" | "Ulaşması çok zorlaşır" | Segmentasyon mutlak koruma değildir |
| 04 | SolarWinds: "bir şirketti"; başlık "2020 SOLARWİNDS" | "bir şirkettir"; zaman çizelgesi (2020 bahar → Aralık 2020 → 2021 atıf) | Şirket hâlâ var; saldırı 2020 baharında başlayıp Aralık'ta ortaya çıktı |
| 04 | Mitnick: Nunley "çalışan"; "hesap oluşturuldu" | Nunley **ağ yöneticisi**; "hesap oluşturuldu" ifadesi çıkarıldı, sesli mesaj hilesi eklendi | Birincil haberlerde "hesap" ayrıntısını doğrulayamadım; sesli mesaj hilesi doğrulandı (Reuters, 2002) |
| 04 | Ransomware dört aşama | Aynı + "çifte şantaj" notu | Güncel saldırılarda yedek tek başına yetmiyor |
| 05 | Red Team: "Çalışanların haberi olmaz" | "Genellikle yalnızca sınırlı sayıda yönetici bilir" | Çoğu çalışma yönetimin bilgisi dahilinde yapılır |
| 05 | "Bilinirliği yüksek olmayan zero day açıkları bile kullanılır" | "Çok nadiren zero-day" | Red Team'ler çoğunlukla bilinen teknik ve özel araç kullanır |
| 05 | Mor takım "iki takım arasında bilgi alışverişi sağlayan takım" | Çoğu zaman kalıcı ekip değil, ortak çalışma yöntemi | Pratikte böyle uygulanıyor |

## 3. Araştırarak doğruladığım iki olay

**Fransa olayı.** Notta "Fransa'da buzdolabı hacklendi, teknisyenler uzaktan güncelleme için internete açık bir kapı bırakmıştı" yazıyordu. Doğru olan şu: Ekim 2026'da yüzlerce süpermarkette endüstriyel soğutma kontrol cihazları (ağırlıklı olarak Danfoss) uzaktan ele geçirildi, sıcaklık 50 °C'ye kadar çıkarıldı. Notunuzdaki "uzaktan bakım için açık bırakılan kapı" fikri büyük ölçüde doğru; ancak saldırı yolunun resmî ayrıntıları açıklandığı sırada tam netleşmemişti. Kasım ayında Fransız yetkililer olayı İran bağlantılı bir gruba atfetti. **Bu atıf siyasi olarak hassas olabilir;** depoda kalmasını istemezseniz 03 numaralı dosyadaki ilgili maddeyi silebilirsiniz. Soruşturma sürdüğü için yayımlamadan önce kaynaklara bir daha bakmanızı öneririm.

**Mitnick / Novell.** Hikâyenin özü doğruydu (1992, Shawn Nunley, kimlik doğrulama hilesi). Ayrıntılar Reuters'ın 2002 haberine ve sonraki anlatımlara göre düzeltildi.

## 4. Sizin notlarınızda olmayıp benim eklediklerim

Bunlar bilinçli küçük eklemelerdir. Beğenmediğinizi çıkarabilirsiniz.

- 01: Paylaşımlı sorumluluk modeli (bulutta güvenlik kimin?) – 1 paragraf
- 01: Orijinal görsel yerine **Mermaid diyagramı** (GitHub'da otomatik çizilir)
- 02: Parola saklamada tuzlama/bcrypt/Argon2 notu; SQLi/XSS/buffer overflow tek satırlık tanımları; OPSEC'te üç kurumsal örnek
- 03: Zero Trust'ın tek cümlelik tanımı; vakadan çıkarılan dersler
- 04: **Botnet tanımı** (konu listesinde vardı, içerik yoktu); SYN Flood'un üç adımı; Mirai'nin varsayılan parola kullanması; iç tehditlerde kasıtlı/ihmal tablosu; APT'nin devlet destekli olabilmesi; SolarWinds'te yaklaşık sayılar (18.000 / yüz kadar)
- 05: Devlet destekli aktörler cümlesi; Purple Team döngüsü; özet tablo
- 06: Bug bounty platform örnekleri, "kapsam dışı test" uyarısı, "Diğer roller" tablosu (Güvenlik Mimarı Eyüp'ün notundan taşındı)

## 5. Konuşmacı notları (depoya koymadım)

Bunlar sunum sırasında söylemek için yazılmış notlardı. Şöyle ele aldım:

| Not | Ne yaptım |
|---|---|
| "internet ve ağ arasındaki farka değin" | 01'de "Ağ ile internet aynı şey değil" bölümü |
| "sunucu kurmanın maliyeti, soğutma masrafı" | 01'de "Neden bulut?" |
| "bug bountyden bahset" | 06'da bug bounty bölümü; 01'den bağlantı |
| "iki mail olayından bahset" | 02'de giriş mesajları tablosu (anladığım bu) |
| "disaster recovery and business" | 02'de ayrı bölüm |
| "[süper kişi]" (Emirhan) | Ne demek istediğini anlayamadım, çıkardım |
| "Ajanlarla benzetme yapılabilir" | Çıkardım |

## 6. HTB riski: hangi bölümlere dikkat?

Kaynak metinlere erişemediğim için tahminim şöyle (tarz ve ifadelerden):

| Bölüm | Şüphe | Not |
|---|---|---|
| 06 Feyza (CISO, Pentester, SOC, Bug Bounty) | **Yüksek** | "Amacı / Sorumlulukları / Etkisi" şablonu ve madde sırası çeviri izlenimi veriyordu. Yapıyı tamamen değiştirdim ama HTB'nin ilgili sayfasıyla karşılaştırmanızı öneririm. |
| 05 Blue Team bölümü | **Yüksek** | Dört hedef ve rol listesi çeviri gibiydi. Yapıyı "koru–izle–müdahale–geliştir" döngüsüne çevirdim. |
| 02 Uygulama güvenliği (CIA, güvenli geliştirme) | Orta | Giriş paragrafları çeviri kokuyordu; yeniden yazdım, örnekleri (IDOR, fiyat, giriş mesajı) sizin notunuzdan korudum. |
| 01 Kale benzetmesi, takım özetleri | Orta | Benzetme fikir olarak aynı kaldı, tablo ve ifadeler yeni. Daha emin olmak isterseniz benzetmeyi kendi örneğinizle değiştirin. |
| 03 IoT | Düşük | Üslup HTB'den çok genel bir kaynağa benziyordu. Vaka kısmı tamamen yeni. |
| 04 Selenay | Düşük | Büyük ölçüde özgün görünüyordu. |

Genel öneriler: HTB'nin ekran görüntülerini, diyagramlarını ve soru/cevap metinlerini repoya koymayın; lab çözümlerini ve flag'leri paylaşmayın. Emin olmak için HTB'nin kullanım koşullarına bakın. Ben hukuk danışmanı değilim.

## 7. Yayından önce yapılacaklar

- [ ] README'ye kulüp adını yazın
- [ ] Bir **lisans** seçin (örn. CC BY 4.0 notlar için; yoksa varsayılan olarak "tüm hakları saklıdır" olur)
- [ ] Katkıda bulunanların adlarını README'de nasıl yazmak istediğinizi (soyadı, GitHub kullanıcı adı) belirleyin
- [ ] 03 numaralı dosyadaki Fransa olayı kaynaklarını yayından önce bir daha kontrol edin
- [ ] 02'deki "bütünlük" notunu Eyüp'e doğrulatın
- [ ] Kaynak metinleri HTB ile karşılaştırın (özellikle 06 ve 05'in Blue Team bölümü)
