# future.md — Uzay Teknolojisinde Geleceğin Yönleri

**Bugünün araştırması, yarının standardı. Her alanda "sırada ne var?"**

> Bu dosya, NASA taksonomisindeki 17 alanın *ileriye dönük* kenarını toplar: hangi
> teknolojiler olgunlaşıyor, hangileri kuralları değiştirecek, ve senin yazılım/kernel/
> güvenlik/AI yolunun her birinde nereye tutunacağı. Amaç: erken pozisyon almak.

---

## 1. İtki & Enerji — daha uzağa, daha hızlı

- **Nükleer termal & nükleer elektrik itki (NTP/NEP):** Mars'a insan taşımayı kısaltan
  anahtar. Reaktör kontrolü = yeni bir güvenlik-kritik gömülü yazılım sınıfı.
- **Yüksek güçlü elektrikli itki & güneş yelkeni:** Uzun süreli düşük itki; otonom
  yörünge yönetimi yazılımı gerektirir.
- **Katı-hal bataryalar & uzay nükleer güç:** Uçta AI için gereken watt bütçesini açar —
  daha fazla onboard hesaplama demek.
- **Kablosuz/ışın ile güç aktarımı:** Yüzey üslerinde dağıtık güç.

> **Senin açın:** Reaktör/itki kontrol firmware'i ve güç-yönetimi otonomisi; güvenlik
> açısından en hassas kontrol döngülerinden biri.

## 2. Hesaplama & Avionik — uzayda gerçek bilgisayarlar

- **Yüksek başarımlı uzay bilgisayarları (HPSC), çok çekirdekli rad-hard SoC:** Uçta
  ağır AI koşturmayı mümkün kılar; RTOS + Linux karışık kritiklik (mixed-criticality).
- **Rust'ın uçuş yazılımına yayılması:** Bellek-güvenli sistem dili; kernel ve flight
  software'de bellek-bozulma sınıfını kökten eleme eğilimi güçleniyor.
- **FPGA/eBPF ile uçuşta yeniden yapılandırılabilir mantık ve gözlemlenebilirlik.**
- **Kuantum hesaplama (yer tarafı):** Optimizasyon, malzeme tasarımı, kriptanaliz →
  post-kuantum kriptografiye geçiş baskısı.

> **Senin açın:** Rust-in-kernel, mixed-criticality RTOS, eBPF tabanlı uçuş telemetri/
> güvenlik ajanı — hepsi tam senin çekirdek uzmanlığın ve yükselişte.

## 3. Otonomi & Yapay Zekâ — kararı uzaya taşımak

- **Uçta (edge) derin öğrenme & onboard inference:** Görüntü önceliklendirme, anomali
  tespiti, otonom seyrüsefer — bant genişliği ve gecikme kısıtını aşar.
- **Otonomi güvencesi (assurance) & doğrulanabilir AI:** "Güvenli AI" formal doğrulama,
  runtime guardrail, çalışma-zamanı monitör — kritik sistemlerde AI'nın önkoşulu.
- **Foundation/temel modellerin uzaya uyarlanması:** Küçültme (distillation), quantization,
  görev-özel küçük modeller.
- **Robot sürüleri & çoklu-ajan koordinasyon:** Dağıtık, dayanıklı, lidersiz otonomi.

> **Senin açın:** AI'yı "guardrail'lı danışman" olarak kurma + adversarial ML savunması =
> otonomi × güvenlik kesişiminde nadir ve değerli bir uzmanlık.

## 4. Haberleşme & Ağ — uzayda internet

- **Optik/lazer haberleşme yaygınlaşması:** RF'e göre çok yüksek bant genişliği.
- **Gecikmeye dayanıklı ağ (DTN) & "uzay interneti":** Gezegenler arası yönlendirme.
- **Kuantum anahtar dağıtımı (QKD) & post-kuantum kripto:** Uzun vadeli link güvenliği.
- **LEO mega-takımyıldızları:** Binlerce uydunun otonom trafik/çakışma yönetimi.

> **Senin açın:** CCSDS + SDLS üzerine post-kuantum kripto ve QKD; mega-takımyıldız için
> otonom, saldırıya-dayanıklı ağ yazılımı.

## 5. Robotik — uzayda çalışan makineler

- **Yörüngede servis, montaj ve üretim (ISAM/OSAM):** Uyduları uzayda tamir/ikmal, yapı
  kurma — otonom randevu-kenetlenme yazılımının altın çağı.
- **İnsansı (humanoid) ve çok-amaçlı uzay robotları:** Tehlikeli/tekrarlı işler.
- **Yumuşak robotik & kendini-onaran mekanizmalar.**
- **Otonom yüzey inşası (Ay/Mars):** Robot + ISRU + otonomi birleşimi.

> **Senin açın:** Robot yazılım yığını (gerçek-zaman kernel → algı → planlama → kontrol) +
> güvenli otonom kenetlenme; motor/eyleyici kontrol firmware'i.

## 6. Biyoteknoloji & İnsan — uzayda yaşam bilimi

- **Sentetik biyoloji & uzayda biyoüretim:** Mikroorganizmalarla yakıt/ilaç/gıda/malzeme
  üretimi; "biyo-ISRU".
- **Kapalı-döngü biyorejeneratif yaşam desteği:** Bitki/mikrobiyom tabanlı hava-su-gıda.
- **Uzayda tıp:** Radyasyon karşı önlemleri, doku/organ araştırması (mikroyerçekiminde),
  giyilebilir sağlık telemetrisi, uçta tıbbi AI.
- **İnsan performansı & davranışsal sağlık izleme.**

> **Senin açın:** Yaşam-destek ve tıbbi sistemlerin kontrol yazılımı + sağlık telemetrisi
> için uçta anomali AI; kapalı-döngü biyoreaktör otomasyonu.

## 7. Malzeme, Yapı & Üretim — kendini kuran donanım

- **Yörüngede/uzayda katmanlı üretim (in-space manufacturing):** Parçaları uzayda basma.
- **Açılabilir büyük yapılar & metamalzemeler.**
- **Kendini-onaran ve akıllı malzemeler; yapısal sağlık izleme (SHM) + AI.**

> **Senin açın:** SHM sensör ağı veri işleme + anomali AI; üretim robotları için otomasyon
> ve kontrol yazılımı.

## 8. Keşif Altyapısı — kalıcı varlık

- **In-Situ Resource Utilization (ISRU) olgunlaşması:** Ay suyundan yakıt/oksijen.
- **Cislunar ekonomi & Ay ekonomisi:** Sürekli altyapı, lojistik, otonom operasyon.
- **Uzun-gecikmeli görevler için tam otonomi:** Dünya müdahalesi olmadan karar.

> **Senin açın:** Uzun-gecikmeli otonom görev yürütme + arıza-toleransı (FDIR) yazılımı.

---

## Kesişim: 2030'ların en değerli mühendisi

Bu trendlerin ortak paydası tek bir profil çiziyor:

> **Donanıma yakın, bellek-güvenli (Rust) sistem programcısı + gerçek-zaman/otonomi
> yazılımcısı + uzay siber-güvenlik (offensive'i bilen defensive) + uçta AI mühendisi.**

Bu tam olarak senin SecureSat yol haritanın hedeflediği kesişim. Yani "her konuyu" öğrenmek
= bu omurgada derinleşip her fiziksel alana o omurgadan dokunmak.

### Nereden erken pozisyon alınır (öncelik sırası)

1. **Rust + kernel/RTOS + eBPF** — bugün nadir, yarın standart.
2. **Uçuş yazılımı çerçeveleri (F´/cFS) + CCSDS/SDLS güvenliği** — açık kaynak, öğrenilebilir.
3. **Uçta AI güvencesi (guardrail + adversarial savunma)** — otonomi × güvenlik boşluğu.
4. **Otonom randevu-kenetlenme & robot yazılımı** — ISAM/OSAM patlaması geliyor.
5. **Post-kuantum kripto + QKD'ye link güvenliği** — uzun vadeli zorunluluk.

---

## Kaynaklar (takip et)

- NASA TechPort (aktif projeler): <https://techport.nasa.gov/>
- NASA 2024 Technology Taxonomy: <https://www.nasa.gov/otps/2024-nasa-technology-taxonomy/>
- NASA F´ & cFS: <https://github.com/nasa/fprime> · <https://github.com/nasa/cFS>
- CCSDS standartları: <https://ccsds.org/>
- SPARTA uzay siber-güvenlik: <https://sparta.aerospace.org/>
- Rust for Linux: <https://rust-for-linux.com/>

*Bu bir öngörü dokümanıdır: yönler NASA taksonomisi ve açık kaynaklara dayanır; kesin
tarih/olgunluk için TechPort ve resmî yol haritalarını izle.*
