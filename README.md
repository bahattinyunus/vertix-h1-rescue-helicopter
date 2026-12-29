![VERTİX-H1 Banner](images/banner.png)

<div align="center">

# VERTİX-H1: Advanced Helicopter Design & Analysis Platform

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)](https://github.com/bahattinyunus/teknofest_helikopter_tasarim)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**A comprehensive engineering suite for conceptual helicopter design, aerodynamic performance analysis, and mission profile simulation.**

</div>

---

## 🚁 Proje Özeti

**VERTİX-H1**, modern döner kanatlı hava aracı tasarımı ve geliştirme süreçlerinin en kritik aşaması olan kavramsal tasarım fazı için özel olarak geliştirilmiş, yüksek doğruluklu ve çok disiplinli bir analiz ve simülasyon platformudur. Bu proje, Türkiye'nin havacılık ve uzay alanındaki yetkinliklerini artırmayı hedefleyen TEKNOFEST Havacılık, Uzay ve Teknoloji Festivali kapsamında ortaya konmuş vizyoner bir mühendislik çalışmasıdır. Projenin temel amacı, karmaşık mekanik sistemlerin ve aerodinamik etkileşimlerin dijital ikizlerini oluşturarak, tasarımcıların fiziksel prototipleme aşamasına geçmeden önce optimum konfigürasyonları belirlemelerine olanak tanımaktır. Geleneksel deneme-yanılma yöntemlerinin aksine, VERTİX-H1, matematiksel modelleme gücünü kullanarak tasarım döngüsünü hızlandırır, maliyetleri düşürür ve nihai ürünün güvenilirliğini artırır. Bu platform, sadece bir hesaplama aracı olmanın ötesinde, havacılık mühendisliği öğrencileri ve profesyonelleri için teorik bilgilerin pratik uygulamaya dönüştürüldüğü bir eğitim ve AR-GE merkezi olarak konumlandırılmıştır.

Platform, helikopter aerodinamiğinin temel taşları olan Momentum Teorisi ve Bıçak Elemanı Teorisi (Blade Element Theory - BET) gibi kanıtlanmış fiziksel prensipleri, modern hesaplamalı yöntemlerle birleştirir. Bu sentez sayesinde, bir helikopterin statik hovering (havada asılı kalma) durumundan, zorlu tırmanma manevralarına, yüksek hızlı seyir uçuşlarından, maksimum menzil görevlerine kadar tüm operasyonel zarfı içinde sergileyeceği performans limitleri matematiksel bir hassasiyetle belirlenir. Sistem, atmosferik koşulların, motor verimliliğinin ve rotor geometrisinin uçuş kinematiği üzerindeki karmaşık etkilerini simüle edebilme yeteneğiyle, kavramsal tasarımdan detaylı mühendislik tasarımına geçişte vazgeçilmez bir köprü vazifesi görmektedir.

## 📐 Teknik Yetenekler

VERTİX-H1, tasarımcıya geniş bir yelpazede, derinlemesine ve çok katmanlı analiz imkanları sunarak, mühendislik kararlarının veri odaklı ve bilimsel temellere dayanmasını sağlar.

### Aerodinamik Analiz

Platformun aerodinamik analiz modülü, rotor sisteminin verimliliğini belirleyen temel parametreleri mikroskobik düzeyde inceler. Disk yüklemesi (Disk Loading) ve güç katsayıları (Power Coefficients) üzerinden yapılan hesaplamalar, rotorun kaldırma kuvveti üretirken harcadığı enerjiyi optimize etmeyi hedefler.
*   **İndüklenmiş Güç (Induced Power)**: Bir helikopterin havada tutunabilmesi için rotor diskinden aşağıya doğru büyük bir hava kütlesini ivmelendirmesi gerekir. Bu işlem fiziksel olarak bir iş yapılmasını gerektirir ve buna indüklenmiş güç denir. VERTİX-H1, disk yüklemesine bağlı olarak bu gücün değişimini analiz eder ve özellikle düşük hızlarda (hovering) motor gücünün büyük kısmını tüketen bu bileşeni minimize edecek rotor çapı ve kanat profili önerilerinde bulunur.
*   **Profil Gücü (Profile Power)**: Rotor kanatları havada dönerken, kanat yüzeylerinde oluşan viskoz sürtünme kuvvetlerini yenmek zorundadır. Bu direnç, kanadın formuna, yüzey pürüzlülüğüne ve hücum açısına bağlıdır. Platform, kanat profilinin (airfoil) aerodinamik katsayılarını (Cd0) kullanarak profil gücünü hesaplar ve kanat tasarımının aerodinamik saflığını değerlendirir.
*   **Parazit Güç (Parasite Power)**: Helikopter ileri uçuşa geçtiğinde, gövde, iniş takımları, rotor göbeği ve diğer, kaldırma kuvveti üretmeyen bileşenler hava akımına karşı direnç oluşturur. Hızın küpüyle orantılı olarak artan bu direnç, yüksek hızlı uçuşlarda baskın güç tüketim kalemi haline gelir. VERTİX-H1, gövde aerodinamiğini eşdeğer düz plaka alanı (Equivalent Flat Plate Area) üzerinden analiz ederek, yüksek hız performansını kısıtlayan faktörleri ortaya çıkarır.

### Güç ve Performans

VERTİX-H1, motorun sağladığı güç ile rotorun talep ettiği güç arasındaki hassas dengeyi, farklı irtifa ve atmosferik koşullar altında simüle eder.
*   **Hovering Performansı**: Helikopterin en kritik uçuş rejimi olan hovering, hem Yer Etkisi (In Ground Effect - IGE) hem de Yer Etkisi Dışı (Out of Ground Effect - OGE) durumlarında analiz edilir. IGE durumunda rotorun yere yakınlığı nedeniyle oluşan aerodinamik yastıklama etkisinin güç tasarrufu sağladığı, OGE durumunda ise indüklenmiş hızın artmasıyla güç talebinin yükseldiği detaylı olarak modellenir.
*   **Tırmanma (Climb)**: Helikopterin dikey eksende irtifa kazanma yeteneği, mevcut fazla güç (Excess Power) kapasitesine doğrudan bağlıdır. Analiz modülü, maksimum sürekli güç (Max Continuous Power) ve kalkış gücü (Take-off Power) limitlerini gözeterek, aracın ulaşabileceği maksimum dikey tırmanma hızını (Rate of Climb) hesaplar.
*   **İrtifa Tavanı**: Atmosfer yoğunluğunun irtifayla azalması, motor gücünün düşmesine ve rotor verimliliğinin azalmasına neden olur. Platform, helikopterin tırmanabileceği maksimum yüksekliği belirleyen Servis Tavanı (Service Ceiling) ve tırmanma hızının sıfıra indiği Mutlak Tavan (Absolute Ceiling) değerlerini, standart atmosfer modelleri üzerinden hassas bir şekilde belirler.

### Görev Profili

Bir hava aracının başarısı, sadece uçabilmesiyle değil, belirli bir görevi ne kadar etkin bir şekilde yerine getirebildiğiyle ölçülür. VERTİX-H1, bu operasyonel kapasiteyi belirleyen metrikleri irdeler:
*   **Maksimum Menzil (Range)**: Belirli bir yakıt kapasitesi ve yük konfigürasyonu ile aracın kat edebileceği en uzak mesafe hesaplanırken, seyir hızı ve irtifası optimize edilir. Breguet Menzil Denklemi'nin helikopterlere uyarlanmış versiyonları kullanılarak, rüzgar etkileri ve rezerv yakıt gereksinimleri de hesaba katılır.
*   **Havada Kalış Süresi (Endurance)**: Arama-kurtarma veya gözetleme görevleri gibi havada uzun süre kalmayı gerektiren senaryolar için, minumum güç gerektiren uçuş hızları (Bucket Speed) belirlenir ve maksimum havada kalış süresi analiz edilir.
*   **Özgül Yakıt Tüketimi (SFC)**: Turboşaft motorların verimlilik karakteristiği olan SFC (Specific Fuel Consumption), irtifa ve güç ayarına bağlı olarak değişkenlik gösterir. Platform, bu değişkenliği dinamik olarak modelleyerek, görev süresi boyunca toplam yakıt tüketimini en aza indirecek uçuş profillerini önerir.

## 🧮 Matematiksel Model

VERTİX-H1'in simülasyon motoru, rastgele tahminler yerine, on yıllardır havacılık literatüründe kabul görmüş ve deneysel verilerle doğrulanmış standart fiziksel ve matematiksel modeller üzerine kuruludur.

### Momentum Teorisi

Rotor aerodinamiğinin en temel yaklaşımı olan Momentum Teorisi (veya Disk Aktüatör Teorisi), rotor diskini bir basınç sıçraması yaratan ideal bir disk olarak kabul eder. Bu teori, akışkanın (havanın) viskozitesiz ve sıkıştırılamaz olduğu, akışın daimi ve irrotasyonel olduğu varsayımlarına dayanır. Bu basitleştirmelere rağmen, Momentum Teorisi, indüklenmiş hızın ve ideal güç gereksiniminin hesaplanmasında son derece başarılı sonuçlar verir. VERTİX-H1, bu teoriyi temel alarak, sistemin enerji dengesini kurar ve ideal güç değerini hesapladıktan sonra gerçek dünya kayıplarını ampirik düzeltme faktörleri ile denkleme dahil eder.

### Bıçak Elemanı Yöntemi (BEM)

Momentum teorisinin rotor kanatlarının geometrisini ihmal eden eksikliğini gidermek için, Bıçak Elemanı Yöntemi (Blade Element Method) kullanılır. Bu yöntemde, her bir rotor kanadı, kökten uca kadar küçük segmentlere (elemanlara) bölünür. Her bir eleman, sanki sonsuz uzunlukta bir kanat parçasıymış gibi kabul edilerek, üzerindeki yerel hücum açısı ve hava hızı vektörleri hesaplanır. Taşıma (Lift) ve sürükleme (Drag) kuvvetleri her bir eleman için ayrı ayrı hesaplandıktan sonra, kanat boyunca entegre edilerek toplam rotor itkisi (Thrust) ve tork (Torque) değerleri elde edilir. Bu yöntem, kanat burulması (twist), sivrilme (taper) ve kanat profili değişimlerinin performansa etkisini mikroskobik düzeyde analiz etmeyi mümkün kılar.

### ISA Atmosfer Modeli

Havacılık hesaplamalarında, performans verilerinin standartlaştırılması ve karşılaştırılabilir olması için Uluslararası Standart Atmosfer (International Standard Atmosphere - ISA) modeli kullanılır. VERTİX-H1, bu modeli kullanarak, deniz seviyesinden stratosfere kadar irtifaya bağlı olarak hava yoğunluğu, statik basınç ve sıcaklık değişimlerini matematiksel olarak simüle eder. Bu sayede, helikopterin sıcak bir yaz gününde deniz seviyesindeki performansı ile soğuk bir kış gününde yüksek irtifadaki performansı arasındaki farklar, gerçekçi bir uçuş zarfı oluşturacak şekilde öngörülebilir.

## 🏗️ Proje Mimarisi

Yazılım mühendisliği prensipleri gözetilerek tasarlanan VERTİX-H1, sürdürülebilirlik ve genişletilebilirlik odaklı, modüler bir dosya yapısında organize edilmiştir.

### Hesaplama Modülü (`Hesaplamalar/`)

Burası projenin beynidir. Çekirdek matematiksel algoritmaların, fiziksel modellerin ve iterative çözümleyici kodlarının bulunduğu dizindir.
*   `performance_calculator.py`: Helikopterin tüm uçuş mekaniği denklemlerini içeren ana analiz motorudur. Nesne tabanlı programlama (OOP) yaklaşımı ile yazılmış sınıflar, helikopteri bir nesne olarak modeller ve yöntemleri aracılığıyla performans çıktılarını üretir.

### CAD & Tasarım (`CAD/`)

Sanal dünyada hesaplanan verilerin fiziksel gerçekliğe dönüştüğü yerdir. Helikopterin 3 boyutlu katı modelleri, montaj dosyaları, teknik resimleri ve yüzey modellemeleri bu dizinde barındırılır. SolidWorks, CATIA veya Fusion 360 gibi endüstri standardı yazılımlar kullanılarak oluşturulan bu modeller, aerodinamik analizler için gerekli olan geometrik verileri (ıslak alan, kesit profili vb.) sağlar.

### Analiz Raporları (`Analiz/` & `Raporlar/`)

Simülasyon sonuçlarının ham veriden anlamlı bilgiye dönüştüğü çıktılar burada saklanır. Hesaplama motoru tarafından üretilen performans grafikleri (Güç-İrtifa eğrileri, Menzil-Yük grafikleri), CSV formatındaki veri setleri ve bu verilerin yorumlandığı detaylı teknik raporlar bu dizinlerde arşivlenir. Bu belgeler, tasarım gözden geçirme (Design Review) toplantılarının temel girdilerini oluşturur.

## 🛠️ Kurulum ve Kullanım

Projeyi yerel geliştirme ortamınıza entegre etmek ve analizlere başlamak için aşağıdaki adımları takip ediniz. Python tabanlı bu ekosistem, platform bağımsız olarak (Windows, Linux, MacOS) çalışabilecek şekilde tasarlanmıştır.

Öncelikle, kaynak kodları GitHub deposundan yerel makinenize klonlayın:

```bash
git clone https://github.com/bahattinyunus/teknofest_helikopter_tasarim.git
```

Proje dizinine geçiş yapın:

```bash
cd teknofest_helikopter_tasarim
```

Numerik hesaplamalar ve görselleştirme için gerekli olan `numpy` ve `matplotlib` kütüphanelerini yükleyin. Bu kütüphaneler, sırasıyla matris operasyonları ve grafik çizimi için endüstri standardıdır:

```bash
pip install numpy matplotlib
```

Kurulum tamamlandıktan sonra, performans analiz modülünü şu komutla çalıştırabilir ve terminal ekranında analiz sonuçlarını anlık olarak görüntüleyebilirsiniz:

```bash
python Hesaplamalar/performance_calculator.py
```

## 🔄 Geliştirme Süreci

VERTİX-H1, yaşayan bir yazılım projesi olarak sürekli gelişim halindedir. Bu süreç, modern yazılım geliştirme metodolojileri ile disipline edilmiştir.

### Versiyonlama

Proje, değişikliklerin takibi ve uyumluluğun korunması amacıyla anlamsal sürümleme (Semantic Versioning - SemVer) prensiplerine sıkı sıkıya bağlıdır. Her sürüm numarası, yapılan değişikliğin niteliğini (yama, küçük özellik, büyük değişiklik) ifade edecek şekilde `MAJOR.MINOR.PATCH` formatında güncellenir. Bu sayede kullanıcılar ve geliştiriciler, hangi sürümün hangi özellikleri içerdiğini ve geriye dönük uyumluluk durumunu net bir şekilde anlayabilirler.

### Test

Havacılık yazılımlarında hata toleransı sıfıra yakındır. Bu nedenle, projeye eklenen her yeni özellik veya yapılan her kod değişikliği, zorlu test süreçlerinden geçer. Birim testleri (Unit Tests), her bir fonksiyonun yalıtılmış ortamda beklenen çıktıyı verip vermediğini kontrol ederken; entegrasyon testleri, farklı modüllerin (örneğin aerodinamik modülü ile motor modülü) birbiriyle uyumlu çalışıp çalışmadığını doğrular.

## 👨‍💻 Yazar Hakkında

<div align="center">

### Bahattin Yunus Çetin

**IT Architect**

Trabzon Of'ta Üniversite Öğrencisi

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/bahattinyunus/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat-square&logo=github)](https://github.com/bahattinyunus)

</div>

---

<div align="center">
  <i>"Bilgiyi tasarıma, tasarımı geleceğe dönüştürüyoruz."</i>
</div>
