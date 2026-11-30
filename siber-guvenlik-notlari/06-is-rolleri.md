# 06 – Siber Güvenlikte İş Rolleri

> Hazırlayan: Feyza

Siber güvenlikte farklı iş rolleri vardır. Her rolün sorumluluğu, uzmanlık alanı ve kurumdaki yeri farklıdır. Önce kısa bir bakış, ardından her rolün ayrıntısı:

| Rol | Tek cümleyle |
|---|---|
| **CISO** | Kurumun genel güvenlik stratejisini ve risk yönetimini yürütür. |
| **Sızma Testi Uzmanı** | Sistem ve uygulamalardaki açıkları kontrollü testlerle tespit eder. |
| **SOC Analisti** | Güvenlik uyarılarını izler, analiz eder ve olaylara müdahale eder. |
| **Bug Bounty Hunter** | Bug bounty programları kapsamında bağımsız olarak açık arar ve raporlar. |

---

## 1. CISO (Chief Information Security Officer)

**Kısaca:** Kurumun bilgi güvenliği stratejisini yöneten üst düzey yöneticidir (Bilgi Güvenliği Direktörü).

**Ne yapar?**

- Güvenlik stratejisi ve programlarını oluşturur.
- Güvenlik politikalarını, standartlarını ve prosedürlerini belirler.
- Güvenlik risklerini yönetir ve uygun önlemleri seçer.
- Yasal düzenlemelere ve güvenlik gereksinimlerine uyumu (*compliance*) sağlar.
- Olay müdahale süreçlerini koordine eder.
- Güvenlik hedeflerini şirketin genel hedefleriyle uyumlu tutar.
- Tüm çalışanların katıldığı bir güvenlik bilinci kültürü oluşturur.

**Neyi korur?** Müşteri verileri, şirkete özel bilgiler ve finansal kayıtlar gibi bilgi varlıklarını; hacker saldırılarına, zararlı yazılımlara ve veri ihlallerine (*data breach*) karşı korur. Bunu yaparken diğer yöneticilerle çalışır; amaç, kurumun varlıklarını korurken verimli çalışmaya devam edebilmesidir.

**Bir olay yaşandığında:** CISO müdahale ekibine liderlik eder ve ekipler arası koordinasyonu sağlar. Hedef; zararı azaltmak, normal operasyonlara hızla dönmek ve benzer ihlallerin tekrarını önlemektir.

**Denge:** İş hedefleri ile kabul edilebilir risk seviyesi (*risk tolerance*) arasında denge kurar ve CIA üçlüsünü ([02](02-ag-ve-uygulama-guvenligi.md)) koruyan genel yaklaşımı yönetir.

---

## 2. Sızma Testi Uzmanı (Penetration Tester)

**Kısaca:** Sistemlerde, ağlarda ve uygulamalarda güvenlik açığı bulmak için **yetkili ve kontrollü** saldırı simülasyonları yapan kişidir (etik hacker).

**Neden önemli?** Gerçek saldırganların kullanabileceği açıkları, kötü niyetli kişilerden önce ve tanımlı **kapsam (scope)** içinde ortaya çıkarır. Böylece kurum saldırı olmadan önlem alabilir.

**Ne yapar?**

- Güvenlik açıklarını tespit eder ve yetkili güvenlik testleri yapar.
- Mevcut güvenlik önlemlerini değerlendirir.
- Açıkların risklerini ve olası etkilerini analiz eder.
- Bulguları raporlar, çözüm önerileri sunar.
- Yeni saldırı tekniklerini ve güvenlik teknolojilerini takip eder.
- Çalışanların oltalama (phishing) ve sosyal mühendislik gibi saldırılara karşı farkındalığının artmasına katkı verir.

**Etkisi:** Veri ihlali ve finansal kayıp riskini azaltır, müşteri ve iş ortaklarına kurumun hassas bilgileri ciddiye aldığını gösterir. Birçok sektör düzenli güvenlik değerlendirmesini zorunlu tuttuğu için yasal uyuma da katkı sağlar.

**Nerede çalışır, kimlerle çalışır?** Kurum içi güvenlik ekibinde ya da bağımsız danışmanlık firmalarında çalışabilir. Genellikle siber güvenlik yöneticisine, büyük kurumlarda CISO'ya bağlıdır. Sistem yöneticileri, yazılım geliştiriciler ve ağ mühendisleriyle iş birliği yapar.

> Sızma testi uzmanı ile [Red Team](05-tehdit-aktorleri-ve-ekipler.md) aynı şey değildir: Red Team daha geniş kapsamlı, daha gizli ve hedef odaklı bir çalışmadır.

---

## 3. SOC (Security Operations Center)

**Kısaca:** SOC (Güvenlik Operasyon Merkezi), kurumun güvenlik olaylarını sürekli izleyen, analiz eden, tespit eden ve müdahale eden merkezi birimdir ve genellikle 7/24 çalışır.

**Amaçları:**

- Tehditleri mümkün olduğunca **erken tespit etmek** ve hızlı müdahale etmek
- Sürekli izleme ve proaktif tehdit avcılığıyla zafiyetleri ve sızmaları büyümeden yakalayarak veri ihlali riskini azaltmak
- Olayları verimli yöneterek **iş sürekliliğini** korumak
- Ürettiği metrik ve analizlerle güvenlik stratejisinin gelişmesine katkı vermek

### SOC analistlerinin üç seviyesi

| Seviye | Ne yapar? |
|---|---|
| **Tier 1 – Alert Triage** (Uyarı Önceliklendirme) | Gelen güvenlik uyarılarını inceler, önceliklendirir ve temel analizi yapar. |
| **Tier 2 – Incident Investigation** (Olay İncelemesi) | Daha karmaşık olayları ayrıntılı inceler ve olay yönetimini yürütür. |
| **Tier 3 – Advanced Analysis** (İleri Seviye Analiz) | Kritik olaylar üzerinde çalışır; ileri seviye analiz ve tehdit avcılığı (*threat hunting*) yapar. |

### SOC'taki diğer roller

| Rol | Görevi |
|---|---|
| **SOC Yöneticisi** | SOC operasyonlarını, ekipleri, süreçleri ve günlük faaliyetleri yönetir. |
| **Tehdit Avcısı (Threat Hunter)** | Standart tespit mekanizmalarının fark etmediği tehditleri proaktif olarak arar. |
| **Güvenlik Mühendisi / Güvenlik Mimarı** | SOC altyapısını, güvenlik teknolojilerini ve araçları geliştirir, bakımını yapar. |

**Bir tehdit tespit edildiğinde:** SOC Yöneticisi ve Olay Müdahale Uzmanları müdahaleyi koordine eder, ekipler arası iletişimi sağlar ve kritik kararları alır. SOC genellikle CISO gibi üst düzey bir güvenlik yöneticisine bağlıdır. Açıkların kapatılması, yamaların uygulanması ve sistemlerin güvenli yapılandırılması için BT ekipleriyle; risk, olay ve genel güvenlik durumunu aktarmak için yönetimle yakın çalışır.

---

## 4. Bug Bounty Hunter

**Kısaca:** Kurumların sistemlerinde, web uygulamalarında, yazılımlarında ve diğer dijital varlıklarında güvenlik açığı arayan **bağımsız güvenlik araştırmacısıdır**. Genellikle kurumların açtığı *bug bounty programları* kapsamında çalışır ve bulduklarını programın kurallarına uygun şekilde raporlar.

**Bug bounty programı nedir?** Kurumun, güvenlik açıklarını bulmak için araştırmacılarla iş birliği yaptığı programdır. Geçerli bulgular karşılığında araştırmacı tanınırlık ve çoğu zaman maddi ödül kazanır. Program **herkese açık (public)** ya da yalnızca davet edilenlere açık (**private**) olabilir. (Aracı platformlara örnek: HackerOne, Bugcrowd, Intigriti.)

Bir program genellikle üç bileşenden oluşur:

| Bileşen | Anlamı |
|---|---|
| **Scope (Kapsam)** | Test edilmesine izin verilen sistemler ve dijital varlıklar |
| **Rules of Engagement (Test Kuralları)** | Test sırasında uyulacak kurallar, sınırlar ve izin verilen faaliyetler |
| **Ödül yapısı** | Açığın ciddiyetine ve olası etkisine göre belirlenen ödül sistemi |

> Kapsam dışındaki bir sisteme test yapmak, program olsa bile izinsiz erişim sayılabilir. Önce kuralları okuyun.

**Kurum için faydaları:**

- Gizli kalmış açıkları ortaya çıkarır ve güvenlik seviyesini yükseltir.
- Dışarıdan bir güvenlik değerlendirmesi sağlar.
- Tam zamanlı ekip kurma maliyetine girmeden geniş ve yetkin bir araştırmacı havuzuna erişim verir.
- **Sorumlu ifşa (Responsible Disclosure)** kültürünü teşvik eder: açık, kötü niyetli kişiler kullanmadan önce kuruma bildirilir ve kapatılır.

**Hunter için faydaları:**

- Gerçek ve karmaşık sistemlerde pratik yaparak beceri geliştirmek
- Açığın ciddiyetine göre maddi ödül kazanmak
- Topluluk içinde tanınırlık ve itibar kazanmak
- Daha güvenli bir dijital ekosisteme katkı sağlamak

---

## 5. Diğer Önemli Roller

| Rol | Görevi |
|---|---|
| **Güvenlik Mimarı** (Security Architect) | Kurumun güvenlik gereksinimlerine uygun **güvenlik mimarisini tasarlar**: ağ, uygulama ve bulut yapılarının güvenli kurulması için çerçeve çizer. Uygulamayı genellikle mühendisler yapar. |
| **Güvenlik Analisti** (Security Analyst) | Sistemleri 7/24 izleyerek olası tehditleri tespit eder; SOC'un temel rolüdür. |
| **Güvenlik Mühendisi** (Security Engineer) | Güvenlik sistemlerini tasarlar, kurar ve yönetir. |
| **Olay Müdahale Uzmanı** (Incident Responder) | Saldırı olduğunda tehdidi analiz eder, kontrol altına alır, zararı azaltır. |

---

## Özet Tablo

| Rol | Odak noktası |
|---|---|
| **CISO** | Strateji, risk yönetimi, uyum |
| **Sızma Testi Uzmanı** | Kontrollü testlerle açık bulmak |
| **SOC Analisti** | İzleme, analiz, müdahale |
| **Bug Bounty Hunter** | Program kurallarıyla bağımsız açık avı |
