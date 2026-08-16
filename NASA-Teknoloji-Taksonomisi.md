# NASA Teknoloji Taksonomisi — Tam Konu Haritası

**Uydu · itki/motor · uçuş · biyoteknoloji · robotik · uzay yazılımı — her alan**

> Kaynak: NASA Technology Taxonomy (2020 & 2024). NASA'nın geliştirdiği/öğrettiği tüm
> teknolojileri 17 disipline (TX01–TX17) ayıran resmî, hiyerarşik konu ağacı. Aşağıda
> her alanın kapsamı, başlıca alt-konuları (level‑2) ve **senin yazılım / kernel / güvenlik /
> uzay yoluna bağlantısı** ("→ Bağlantı") verilmiştir. Numaralandırma NASA taksonomisini
> izler; en yetkili tam ağaç için resmî PDF'e bak (bkz. Kaynaklar).

---

## Nasıl okumalı?

Bu doküman iki işi birden yapıyor:

1. **Süzgeç** — "uzayda ne öğreniliyor?" sorusunun tam cevabı. 17 alanın hepsi burada.
2. **Yön** — her alanın altına, senin hedefin olan *kernel seviyesinde güvenlik + uydu flight
   software + uçta yapay zekâ* eksenine nasıl bağlandığını ekledim. Böylece "her konu"yu
   görürken kendi yoluna hangi kapının açıldığını da görürsün.

Taksonominin belkemiği (senin için en kritik dört alan): **TX02 Avionik/Uçuş Bilişimi**,
**TX10 Otonom Sistemler**, **TX11 Yazılım/Modelleme/Bilgi İşleme**, **TX05 Haberleşme/Seyrüsefer**.
Geri kalan 13 alan bu dördünün üzerinde çalıştığı fiziksel dünyayı tanımlar.

---

# BÖLÜM I — TAŞIMA VE ENERJİ

## TX01 · Propulsion Systems (İtki / Motor Sistemleri)

Bir aracı uzaya çıkaran ve uzayda hareket ettiren her şey. "Motor" dediğin alan burası.

- **TX01.1 Chemical Space Propulsion** — Kimyasal roket motorları: sıvı yakıt (LOX/RP‑1,
  LOX/LH2, hipergolik), katı yakıt, hibrit. İtki, Isp (özgül itki), yanma odası, nozül.
- **TX01.2 Electric Space Propulsion** — Elektrikli itki: iyon motoru, Hall etkili itici,
  elektrotermal/elektromanyetik. Düşük itki, çok yüksek verim; derin uzay ve istasyon tutma.
- **TX01.3 Aero Propulsion** — Atmosfer içi hava soluyan tahrik: turbojet/ramjet/scramjet,
  hipersonik hava-soluyan motorlar.
- **TX01.4 Advanced Propulsion** — İleri/deneysel: nükleer termal (NTP), nükleer elektrik
  (NEP), güneş yelkeni, ışın-tahrikli, "breakthrough" kavramlar.
- **TX01.X** — Yakıt depolama/transfer, tank basıncı, itki test altyapısı.

> **→ Bağlantı:** Motorun kendisi mekanik ama **kontrolü tamamen yazılımdır** — valf zamanlaması,
> yanma kararlılığı izleme, throttle profili, abort mantığı gerçek-zamanlı (RTOS) gömülü kod.
> "Engine controller" firmware'i uçuş yazılımının en güvenlik-kritik parçasıdır (FDIR + watchdog).

## TX03 · Aerospace Power and Energy Storage (Güç ve Enerji Depolama)

Uydunun/aracın elektriğini üretmek, depolamak, dağıtmak.

- **TX03.1 Power Generation and Energy Conversion** — Güneş panelleri, RTG (radyoizotop
  termoelektrik), yakıt hücreleri, nükleer güç dönüşümü.
- **TX03.2 Energy Storage** — Bataryalar (Li-ion, katı-hal), süperkapasitörler, uçuş
  volanı (flywheel), rejeneratif yakıt hücresi.
- **TX03.3 Power Management and Distribution (PMAD)** — Güç yönetimi, dağıtım baraları,
  DC/DC dönüştürücüler, hata izolasyonu, yük dengeleme.
- **TX03.X** — Kablolama, konektörler, güç kalitesi.

> **→ Bağlantı:** Uydu tasarımında **güç bütçesi** ve **güç yönetimi yazılımı** hayatidir. Uçta
> AI koştururken en büyük kısıt watt'tır — quantization ve düşük güçlü inference bu yüzden şart.
> PMAD yazılımı (yük anahtarlama, düşük-güç modları) gömülü sistemde kritik bir kontrol döngüsüdür.

## TX14 · Thermal Management Systems (Termal Yönetim)

Uzayda ne fazla ısınmak ne de donmak — dar bir sıcaklık aralığında kalmak.

- **TX14.1 Cryogenic Systems** — Kriyojenik yakıt/örnek soğutma, sıfır-kaçak depolama.
- **TX14.2 Thermal Control Systems** — Radyatörler, ısı boruları, MLI (çok katmanlı
  yalıtım), termal kaplamalar, aktif sıvı döngüleri.
- **TX14.3 Thermal Protection Systems (TPS)** — Atmosfere giriş ısı kalkanı (ablatif,
  seramik), yeniden-kullanılabilir termal koruma.
- **TX14.X** — Termal modelleme, sensör ağları.

> **→ Bağlantı:** Termal döngüler yine bir **kontrol yazılımı** problemidir: sıcaklık
> telemetrisi → ısıtıcı/soğutucu PID kontrolü → FDIR. Elektronik ve pil sıcaklığının
> yazılımla izlenmesi flight software'in temel görevlerindendir.

---

# BÖLÜM II — HESAPLAMA, YAZILIM, OTONOMİ (senin çekirdek alanın)

## TX02 · Flight Computing and Avionics (Uçuş Bilişimi ve Avionik)

**Uydunun/roketin beyni ve sinir sistemi.** Senin kernel + gömülü yolunun tam kalbi.

- **TX02.1 Avionics Component Technologies** — Radyasyona dayanıklı işlemciler (rad-hard),
  FPGA/SoC, hafıza, veri yolları (SpaceWire, MIL‑STD‑1553, CAN), sensör arayüzleri.
- **TX02.2 Avionics Systems and Subsystems** — Uçuş bilgisayarı mimarisi, yedeklilik
  (redundancy), fault-tolerant hesaplama, komut & veri işleme (C&DH), zaman servisi.
- **TX02.3 Avionics Tools, Models, and Analysis** — Doğrulama/onaylama (V&V), donanım-içi
  simülasyon (HIL), güvenilirlik analizi.
- **TX02.X** — Kablolama azaltma, kablosuz avionik.

> **→ Bağlantı:** Bu senin ana vatanın. Rad-hard işlemcide **RTOS + flight software** koşturmak,
> tek-olay-üstünlüğü (SEU) hatalarına karşı bellek koruması, watchdog, redundancy yönetimi —
> hepsi kernel/gömülü mühendisliği. F´ ve cFS tam bu katmanda çalışır. Güvenlik: secure boot,
> imzalı firmware, komut doğrulama da burada.

## TX11 · Software, Modeling, Simulation, and Information Processing (Yazılım/Modelleme/Bilgi İşleme)

Uzay sisteminin tüm yazılım disiplini ve veri işleme zinciri.

- **TX11.1 Software Development, Engineering, and Integration** — Uçuş yazılımı geliştirme,
  güvenli kodlama standartları (JPL/MISRA), statik analiz, sürüm & konfigürasyon yönetimi,
  otonom sistemler için yazılım güvencesi.
- **TX11.2 Modeling** — Fizik/sistem modelleme, dijital ikiz (digital twin), model-tabanlı
  sistem mühendisliği (MBSE).
- **TX11.3 Simulation** — Uçuş öncesi/sırası simülasyon, senaryo testleri, Monte Carlo.
- **TX11.4 Information Processing** — Onboard veri işleme, veri sıkıştırma, büyük veri,
  bilgi çıkarımı; **Artificial Intelligence** (uçta öğrenme/çıkarım) bu başlıkta öne çıkar.
- **TX11.X** — Yüksek başarımlı/kuantum hesaplama, ileri bilgi mimarileri.

> **→ Bağlantı:** Senin "onboard AI" ve "SecureSat yazılım katmanı" doğrudan burada. Uçta
> anomaly detection, görüntü önceliklendirme, veri sıkıştırma; ve tüm bunların **güvenli yazılım
> yaşam döngüsü** (imzalı build, tedarik zinciri güvenliği, V&V) ile üretilmesi.

## TX10 · Autonomous Systems (Otonom Sistemler)

İnsan müdahalesi olmadan algıla → karar ver → hareket et. Robotların ve uyduların "aklı".

- **TX10.1 Situational and Self Awareness** — Durum/çevre farkındalığı, kendi sağlığını
  bilme (health management), sensör füzyonu.
- **TX10.2 Reasoning and Acting** — Planlama, karar verme, görev yürütme, otonom navigasyon,
  öğrenme.
- **TX10.3 Collaboration and Interaction** — İnsan-makine ekipliği, çoklu-ajan/robot sürüsü
  koordinasyonu.
- **TX10.4 Engineering, Test, and Evaluation of Autonomy** — Otonominin güvenilirliği,
  doğrulanabilirliği, "güvenli AI" güvenceleri (assurance).
- **TX10.X** — Açıklanabilirlik, insan güveni.

> **→ Bağlantı:** AI'yı **karar verici değil, guardrail'lı danışman** olarak konumlama ilkesi
> tam bu alanın "assurance" tartışması. Otonomi + güvenlik kesişimi (adversarial ML, güvenli
> devreye alma) senin en özgün uzmanlık noktan olabilir.

## TX05 · Communications, Navigation & Orbital Debris (Haberleşme, Seyrüsefer, Enkaz Takibi)

Veriyi uzayla yer arasında taşıma ve konum/zaman bilgisi.

- **TX05.1 Optical Communications** — Lazer/optik haberleşme (yüksek bant genişliği).
- **TX05.2 Radio Frequency** — RF vericiler/alıcılar, antenler, modülasyon, SDR.
- **TX05.3 Internetworking** — Uzay ağları, DTN (gecikmeye dayanıklı ağ), yönlendirme.
- **TX05.4 Network PNT** — Konum, seyrüsefer, zamanlama (GPS/GNSS ötesi).
- **TX05.5 Revolutionary Communications** — Kuantum haberleşme, yeni dalga formları.
- **TX05.6 Orbital Debris Tracking & Management** — Uzay enkazı takibi ve yönetimi.
- **TX05.7 Acoustic Communication** — Akustik (sıvı/katı ortam) haberleşme.
- **TX05.X** — Yer istasyonu ağları.

> **→ Bağlantı:** CCSDS protokolleri (Space Packet, TM/TC), **SDLS (Space Data Link Security)**,
> SDR yazılımı, DTN — hepsi buraya oturur. Link katmanı saldırı yüzeyi (jamming, spoofing,
> replay) ve şifreleme/kimlik doğrulama savunması senin purple-team eksenin.

---

# BÖLÜM III — ROBOTİK, ALGILAMA, KONTROL

## TX04 · Robotic Systems (Robotik Sistemler)

Uzaya giden robotlar: gezginler (rover), robot kollar, servis robotları, insansı robotlar.

- **TX04.1 Sensing and Perception** — Kamera/LiDAR/derinlik algısı, SLAM, nesne tanıma,
  ortam haritalama.
- **TX04.2 Mobility** — Tekerlek/bacak/uçan hareket, arazi geçişi, düşük yerçekimi hareketi.
- **TX04.3 Manipulation** — Robot kol, tutucu (gripper), hassas manipülasyon, montaj.
- **TX04.4 Human-Robot Interaction** — İnsanla güvenli çalışma, teleoperasyon, arayüzler.
- **TX04.5 Autonomous Rendezvous and Docking (AR&D)** — Otonom yaklaşma/kenetlenme, yakalama.
- **TX04.6 Robotics Integration** — Sistem entegrasyonu, robot yazılım çerçeveleri.
- **TX04.X** — Yumuşak robotik, modüler robotlar.

> **→ Bağlantı:** "Uzaya giden robotların yazılımına kadar" istediğin kısım burası + TX10.
> Robot yazılım yığını: sürücüler → RTOS/Linux → algı (CV) → planlama → kontrol → güvenlik.
> ROS 2, uzay için gerçek-zamanlı türevleri; motor kontrol firmware'i; kernel seviyesi
> gerçek-zaman garantileri (PREEMPT_RT) tam senin alanın.

## TX08 · Sensors and Instruments (Sensörler ve Bilimsel Cihazlar)

Uzayı ve gök cisimlerini ölçen gözler ve kulaklar.

- **TX08.1 Remote Sensing Instruments/Sensors** — Uzaktan algılama: optik, kızılötesi,
  radar (SAR), spektrometre, dedektör dizileri.
- **TX08.2 Observatories** — Teleskoplar, ayna/optik sistemler, soğutulmuş dedektörler.
- **TX08.3 In-Situ Instruments/Sensors** — Yerinde ölçüm: örnek analizi, kütle spektrometresi,
  jeofizik/atmosfer sensörleri.
- **TX08.X** — Sensör okuma elektroniği, kalibrasyon.

> **→ Bağlantı:** Sensör verisi = uçta AI'nın hammaddesi. Sensör okuma firmware'i, veri
> yolları (SPI/I²C), zaman damgalama, veri sıkıştırma ve **payload manager** yazılımı senin
> flight software eğitiminle örtüşür.

## TX17 · Guidance, Navigation, and Control (GN&C — Güdüm, Seyrüsefer, Kontrol)

Aracın nerede olduğunu bilmesi, nereye gitmesi gerektiğini hesaplaması ve oraya yönelmesi.

- **TX17.1 Guidance** — Yörünge/iniş güdüm algoritmaları, hedefe yönelme profilleri.
- **TX17.2 Navigation** — Konum/hız kestirimi: yıldız takipçisi, IMU, GNSS, görsel odometri,
  Kalman filtreleri.
- **TX17.3 Control** — Tutum kontrolü (ADCS): reaction wheel, thruster, manyetik tork;
  kararlılık, yönelim.
- **TX17.4 GN&C Systems Engineering & Analysis** — GN&C mimarisi, test, doğrulama.
- **TX17.X** — Otonom GN&C, arıza-toleranslı kontrol.

> **→ Bağlantı:** GN&C, uydu flight software'inin en matematik-yoğun **gerçek-zamanlı kontrol
> döngüsü**. Sensör füzyonu (Kalman) + kontrol yasası + aktüatör sürücüleri; hepsi sıkı
> zamanlama garantili gömülü kod. AI burada "danışman" katman olarak (anomali/kestirim) girer.

## TX09 · Entry, Descent, and Landing (Atmosfere Giriş, İniş, Konma)

Bir aracı atmosfere sokup güvenle yüzeye indirmenin "7 dakikalık dehşet"i.

- **TX09.1 Aeroassist and Atmospheric Entry** — Isı kalkanı, aerodinamik giriş, aerofren.
- **TX09.2 Descent** — Paraşüt, retropropülsiyon, hız yönetimi.
- **TX09.3 Landing** — İniş takımı, gök-vinç (sky-crane), hassas iniş.
- **TX09.4 EDL GN&C and Hazard Detection** — Giriş/iniş güdümü, tehlike (kaya/eğim) tespiti
  ve kaçınma.
- **TX09.X** — Modelleme ve simülasyon.

> **→ Bağlantı:** EDL, gerçek-zamanlı **tehlike tespiti (bilgisayarla görü) + otonom karar**
> gerektirir — saniyeler içinde, geri dönüşü olmayan. Güvenlik-kritik yazılımın en uç örneği:
> deterministik mantık + AI destekli algı + katı FDIR.

---

# BÖLÜM IV — İNSAN, BİYOLOJİ, YAŞAM (uzay biyoteknoloji)

## TX06 · Human Health, Life Support, and Habitation (İnsan Sağlığı, Yaşam Desteği, Habitat)

İnsanın uzayda hayatta kalması ve sağlıklı kalması — **uzay biyoteknolojisinin** çekirdeği.

- **TX06.1 ECLSS & Habitation** — Çevre kontrol ve yaşam desteği: hava (O₂/CO₂), su geri
  kazanımı, atık yönetimi, basınç, habitat sistemleri; **biyorejeneratif** (bitki/mikrop
  tabanlı) yaşam desteği.
- **TX06.2 Extravehicular Activity (EVA) Systems** — Uzay giysisi, taşınabilir yaşam desteği,
  eldiven/eklem, uzay yürüyüşü.
- **TX06.3 Human Health and Performance** — Radyasyon/mikroyerçekimi etkileri, kemik/kas
  kaybı, tıbbi izleme, davranışsal sağlık, performans.
- **TX06.X** — Uzay tıbbı, telemetrik sağlık.

> **→ Bağlantı (biyoteknoloji):** Yaşam desteği = sensörle izlenen, yazılımla kontrol edilen
> kapalı-döngü biyolojik/kimyasal sistemler. Uzay biyoteknolojisi ayrıca **sentetik biyoloji,
> biyoüretim, organ/doku araştırması, mikrobiyom** çalışmalarını içerir. Yazılım tarafı:
> yaşam-destek kontrol yazılımı, tıbbi telemetri, sağlık için uçta AI (anomali/erken uyarı).

---

# BÖLÜM V — MADDE, YAPI, ÜRETİM, ALTYAPI

## TX12 · Materials, Structures, Mechanical Systems, and Manufacturing (Malzeme, Yapı, Mekanik, Üretim)

Aracın fiziksel gövdesi ve onu yapma yöntemleri.

- **TX12.1 Materials** — Hafif/kompozit/yüksek-sıcaklık malzemeler, nano-malzemeler,
  kendini-onaran malzemeler.
- **TX12.2 Structures** — Yük taşıyan yapılar, açılabilir (deployable) yapılar, esnek yapı.
- **TX12.3 Mechanical Systems** — Mekanizmalar, açılım sistemleri, contalar, aktüatörler.
- **TX12.4 Manufacturing** — Katmanlı üretim (3B baskı), **uzayda/yörüngede üretim (ISM)**,
  hassas imalat.
- **TX12.5 Cross-Cutting** — Yapısal sağlık izleme (SHM), model doğrulama.
- **TX12.X** — Sürdürülebilir malzemeler.

> **→ Bağlantı:** Yapısal sağlık izleme (SHM) = sensör ağı + veri işleme + anomali AI.
> Yörüngede üretim, robotik (TX04) ile birleşir; kontrol ve otomasyon yazılımı gerekir.

## TX07 · Exploration Destination Systems (Keşif Hedefi Sistemleri)

Ay/Mars gibi bir hedefte kalıcı olarak *yaşamak ve çalışmak* için gereken her şey.

- **TX07.1 In-Situ Resource Utilization (ISRU)** — Yerinde kaynak kullanımı: Ay/Mars
  toprağından su/oksijen/yakıt üretme, regolit işleme.
- **TX07.2 Sustainment** — Yüzey çevre koruması, toz azaltma, sürdürülebilir operasyon.
- **TX07.3 Mission Infrastructure & Logistics** — Bakım/onarım, ikmal, yörüngede servis
  (ISAM/OSAM), depolama.
- **TX07.4 Surface Construction** — Yüzeyde inşa, habitat kurulumu (robotik + otonomi ile).
- **TX07.X** — Keşif operasyon konseptleri.

> **→ Bağlantı:** ISRU ve yüzey inşası ağırlıkla **otonom robotik + kontrol yazılımı**. Uzun
> gecikmeli komuta (Dünya-Mars) otonomiyi zorunlu kılar → TX10 ile iç içe.

## TX13 · Ground, Test, and Surface Systems (Yer, Test ve Yüzey Sistemleri)

Fırlatmadan önce ve görev boyunca yerdeki tüm altyapı.

- **TX13.1 Infrastructure Optimization** — Fırlatma sahası, entegrasyon tesisleri, verimlilik.
- **TX13.2 Test and Qualification** — Titreşim/termal-vakum/EMC testleri, nitelendirme.
- **TX13.3 Assembly, Integration, and Processing** — Montaj, entegrasyon, uçuşa hazırlama.
- **TX13.4 Surface Systems** — Yüzey (Ay/Mars) operasyon altyapısı, güç/haberleşme lojistiği.
- **TX13.X** — Otomasyon, dijital altyapı.

> **→ Bağlantı:** Yer segmenti = **Ground Data System (GDS)**, mission control, telemetri
> tabanı — senin SecureSat mimarisinde en çok saldırıya uğrayan segment. Güvenli GDS yazılımı,
> kimlik doğrulama, SIEM buraya girer.

## TX15 · Flight Vehicle Systems (Uçuş Aracı Sistemleri)

Aracın bütünsel aerodinamik ve uçuş tasarımı (özellikle atmosfer içi ve fırlatıcılar).

- **TX15.1 Aerosciences** — Aerodinamik, aerotermodinamik, akış analizi.
- **TX15.2 Flight Mechanics** — Uçuş dinamiği, kararlılık, yörünge mekaniği.
- **TX15.3 Vehicle Design & Integration Tools** — Çok-disiplinli tasarım optimizasyonu (MDO),
  sistem entegrasyonu.
- **TX15.X** — Yeniden kullanılabilir araç sistemleri.

> **→ Bağlantı:** Ağırlıkla modelleme/simülasyon (TX11) ve GN&C (TX17) ile örtüşür; yazılım
> tarafı simülasyon ve uçuş dinamiği kodudur.

## TX16 · Air Traffic Management and Range Tracking (Hava Trafiği Yönetimi ve Menzil Takibi)

Hava sahası, İHA/drone entegrasyonu ve fırlatma menzili güvenliği.

- **TX16.1 Traffic Management Concepts** — Hava trafiği, İHA trafik yönetimi (UTM), otonom
  hava aracı entegrasyonu.
- **TX16.2 Communications, Navigation, and Surveillance (CNS)** — Gözetim, konum, haberleşme.
- **TX16.3 Vehicle & Range Safety Systems** — Menzil güvenliği, otonom uçuş sonlandırma (AFTS).
- **TX16.X** — Sistem entegrasyonu.

> **→ Bağlantı:** Otonom uçuş sonlandırma sistemi (AFTS) ve UTM = güvenlik-kritik gerçek-zamanlı
> yazılım + otonomi; drone/İHA güvenliği siber-güvenlikle kesişir.

---

# BÖLÜM VI — HEPSİNİ BAĞLAYAN OMURGA

Taksonominin 17 alanı fiziksel olarak farklı görünse de, hepsinin altında **aynı yazılım/otonomi/
güvenlik omurgası** çalışır. Senin yolun tam bu omurga:

| Katman | Hangi TX alanlarına dokunur |
|---|---|
| Donanıma yakın gömülü / kernel / RTOS | TX02, TX04, TX17, TX01 (motor kontrol), TX14 |
| Uçuş yazılımı çerçeveleri (F´, cFS) | TX02, TX11, TX05, TX17 |
| Otonomi & uçta AI | TX10, TX11, TX08, TX09, TX04 |
| Haberleşme & protokol güvenliği (CCSDS/SDLS) | TX05, TX13 |
| Güvenlik (secure boot, imzalı FW, SPARTA) | TX02, TX11, TX13, TX05 |
| Yer segmenti & operasyon | TX13, TX05, TX11 |
| İnsan/biyoloji kontrol yazılımı | TX06, TX07 |

**Sonuç:** "Her konuyu" öğrenmek 17 ayrı kariyer değil; fiziksel alanları *tanıyıp*, altındaki
**yazılım–otonomi–güvenlik omurgasında derinleşmek**. Bu doküman haritan; SecureSat yol haritası
(ayrı sunumda) ise bu omurgada ilerleme planın.

---

## Kaynaklar

- NASA 2024 Technology Taxonomy (resmî): <https://www.nasa.gov/otps/2024-nasa-technology-taxonomy/>
- NASA 2020 Technology Taxonomy (PDF): <https://www.nasa.gov/wp-content/uploads/2015/03/2020_nasa_technology_taxonomy_lowres.pdf>
- NASA TechPort (proje/teknoloji veritabanı): <https://techport.nasa.gov/>
- Uzay yazılımı: NASA F´ <https://github.com/nasa/fprime> · cFS <https://github.com/nasa/cFS>
- Uzay haberleşme standartları: CCSDS <https://ccsds.org/>
- Uzay siber-güvenlik çerçevesi: SPARTA <https://sparta.aerospace.org/>

*Not: Level‑2 başlıkları NASA 2020/2024 taksonomisini izler; TX01–TX06 resmî belgeden birebir
doğrulanmıştır, TX07–TX17 için en yetkili tam alt-ağaç (level‑3'e kadar) yukarıdaki resmî PDF'tedir.*
