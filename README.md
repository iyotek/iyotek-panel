<div align="center">

# IYOTEK Panel

### Türkiye'nin yerli ve milli 3D yazıcı yönetim ve dilimleme paneli 🇹🇷

Yazıcını yönet, modelini çiz, dilimle, bas ve telefonundan izle. Hepsi tek panelde, tamamen Türkçe.

[![İndir](https://img.shields.io/badge/İndir-Son%20sürüm-e8632b?style=for-the-badge)](https://github.com/iyotek/iyotek-panel/releases/latest)
[![Beta](https://img.shields.io/badge/Beta-ücretsiz%20lisans-2ea44f?style=for-the-badge)](#-beta-dönemi-ücretsiz-lisans)
[![Türkiye](https://img.shields.io/badge/Türkiye'de-geliştirildi-e30a17?style=for-the-badge)](#-neden-iyotek)

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square)
![Android](https://img.shields.io/badge/Android-uygulama-3DDC84?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-yalnız%20ekran-FCC624?style=flat-square)
![Sürüm](https://img.shields.io/badge/sürüm-0.8.1%20Beta-555?style=flat-square)

**[⬇ İndir](https://github.com/iyotek/iyotek-panel/releases/latest)** · **[iyotek.xyz](https://iyotek.xyz)** · **[Sorun bildir](https://github.com/iyotek/iyotek-panel/issues)**

</div>

> 🎁 **Takipçilere hediye:** Instagram'da [iyotek_3d](https://www.instagram.com/iyotek_3d/) sayfasını takip eden test kullanıcılarına **tam sürüm ücretsiz** verilecek.

---

## 🛠 0.8.1 düzeltmeleri

- **Destek uyarısı:** sanal yazıcı altı boş kalan ve havada başlayan yerleri artık bulur, baskıdan önce uyarır.
- **Renkler ve kule:** çok renkli çizimler kendi renkleriyle görünür, renk kulesi modelden uzağa, arka kenara konur.
- **Profil:** son kullandığın profil kendiliğinden seçilir.

## 🆕 0.8.0 ile gelenler

- **Dekor tasarla:** vazo, saksı, lamba, fener... Noktaları sürükleyerek kendi biçimini ver, 34 desenden biriyle kapla.
- **Figür atölyesi:** kedi, dinozor, kelebek ya da kendi çizdiğin figürle telefon standı, kablo düzenleyici, kalemlik, askı ve anahtarlık.
- **Elektronik ve robot:** Arduino, ESP32 ve Raspberry Pi kutuları, motor tutucular, pil yuvası, tekerlek ve şasi. Toplam 80 hazır model.
- **Sanal yazıcı:** dilimi basmadan önce dener ve 100 üzerinden puan verir (tahmindir).
- **Üretim:** iş emri, maliyet, kâr, fire, stok ve rapor. Sıradaki baskı yalnız sen tablanın boş olduğunu onaylayınca başlar.
- **Sade arayüz:** beş menü, her sayfada tek ana düğme.

---

## 🇹🇷 Neden IYOTEK?

Türkiye'de 3D baskı yapan herkes yıllardır yabancı programlarla, İngilizce menülerle ve markaya bağlı uygulamalarla uğraşıyor. **IYOTEK Panel bunu değiştirmek için Türkiye'de, Türk kullanıcılar için geliştirildi.** Türkiye'de bu kapsamda, yazıcı yönetimini, tasarımı, dilimlemeyi ve uzaktan takibi tek bir Türkçe panelde birleştiren başka bir yerli yazılım yok.

- **Yerli ve milli:** Baştan sona Türkiye'de tasarlandı ve kodlandı. Arayüz, rehberler ve hata mesajları Türkçe.
- **Tek panel, birçok marka:** FlashForge, Creality, Klipper, OctoPrint ve Prusa yazıcıları aynı ekrandan yönetilir.
- **Programsız tasarım:** Basit parçaları, tabelaları ve kutuları başka bir program açmadan panelde çizersin.
- **Gizlilik önce gelir:** Kamera görüntüsü, modellerin ve yazıcı bilgilerin bilgisayarından dışarı çıkmaz.
- **Sadece dilimleyici değil:** Kalibrasyon sihirbazı, filament takibi, kamera denetimi ve deneysel baskı teknikleri içeren bir Laboratuvar da var.

---

## ⬇ İndir ve kur

👉 **[Son sürümü indir](https://github.com/iyotek/iyotek-panel/releases/latest)**

| Dosya | Ne işe yarar |
|---|---|
| `IYOTEK.Panel.0.8.1.Deneme.Kurulum.exe` | Windows kurulumu. Dilimleyici içinde gelir, ayrıca program kurman gerekmez. |
| `IYOTEK.Panel.0.8.0.Deneme.apk` | Android uygulaması. Paneli telefondan açar ve bildirim gönderir. |
| `IYOTEK.Panel.0.8.0.Linux.Ekran.tar.gz` | Linux bilgisayarı ana bilgisayarın ekranı yapar; kendi başına dilimlemez. |

1. Windows kurulumunu indir ve çalıştır. *"Bilinmeyen yayıncı" uyarısı çıkarsa **Ek bilgi → Yine de çalıştır**.*
2. Panel tarayıcında `http://localhost:5000` adresinde açılır.
3. **Yazıcı ekle** ile yazıcını bağla ve hızlı başlangıç rehberini takip et.
4. İstersen Android uygulamasını kur, paneldeki **Cihaz bağla** ekranında çıkan 6 haneli kodla eşleştir.

> Yeni sürümü eskisinin üstüne kurman yeterli; modellerin, ayarların ve yazıcıların korunur. Panel yeni sürüm çıktığında seni kendisi haberdar eder.

---

## 🖨️ Desteklenen yazıcılar

| Marka | Bağlantı | Durum |
|---|---|---|
| **FlashForge** (AD5X, Adventurer 5M ailesi) | Yerel ağ (LAN) | ✅ Gerçek yazıcıda denendi |
| **Creality** (K1, K2, Ender-3 V3 ailesi) | Yerel ağ | 🧪 Deneysel |
| **Klipper** (Mainsail / Fluidd) | Yerel ağ | 🧪 Deneysel |
| **OctoPrint** | Yerel ağ | 🧪 Deneysel |
| **Prusa** (MK4, CORE One, XL, MINI) | PrusaLink | 🧪 Deneysel |

Ağ bağlantısı olmayan yazıcılarda dilimlenen dosya indirilip SD kart ya da USB bellekle aktarılır. Dilimleyicide yüzlerce markanın hazır yazıcı profili bulunur.

---

## ✨ Özellikler

### 🖥️ Yazıcı yönetimi
- Canlı durum: sıcaklıklar, ilerleme, kalan süre, katman bilgisi
- Baskıyı başlatma, duraklatma ve durdurma; tabla boş onayı
- Yazıcının IP adresi değişirse panel onu ağda kendiliğinden yeniden bulur
- **Baskı sırası:** işleri kuyruğa ekle, biri bitince sıradakine geç
- Baskı geçmişi ve filament maliyeti hesabı
- Çok renkli yazıcılarda hangi rengin hangi makaradan basılacağını seçme

### ✂️ Dilimleme
- OrcaSlicer tabanlı güçlü dilimleme motoru, kurulumla birlikte gelir
- Yüzlerce hazır yazıcı, kalite ve filament profili
- Açılır kapanır bölümlerde düzenli ayar paneli; sık kullanılanlar hep açık
- **547 dilimleyici ayarının tamamı** Türkçe adıyla ya da özgün adıyla aranabilir
- Kendi profilini kaydetme, 3MF projelerindeki ayarları okuma
- Dilimleme bittiğinde süre, gram ve maliyet hemen görünür

### 🧱 3B tabla ve çoklu tabla
- Tablaya birden çok model; her modele ayrı adet, ölçek ve renk
- Parçaları ve temizleme kulesini fareyle sürükleyerek yerleştirme; ekranda gördüğün yerleşim aynen basılır
- Otomatik dizme ve üstten bakış
- **Çoklu tabla:** tablalar yan yana görünür, "Hepsini dilimle" ile toplam süre ve gramaj tek bakışta

### 🔍 3B ön izleme ve katman komutları
- Katman kaydırıcısı, çizgi türüne ya da filament rengine göre görünüm
- **İstediğin katmana komut ekle:** duraklatma (somun ya da mıknatıs gömmek için), sıcaklık, hız, fan, akış ve ekrana mesaj

### 🎨 Çok renkli baskı
- Fırçayla boyama, yüzey doldurma ve yükseklikten boyama
- En çok 8 renk; dört makaralı yazıcılar için tek tuşla **"4 renge indir"**
- **Destek boyama:** desteği yalnızca istediğin yere koy ya da istemediğin yerden kaldır
- Temizleme kulesinin yeri, genişliği ve hacmi ayarlanabilir

### ✏️ Çiz: programsız tasarım
Basit parçalar için başka bir programa gerek yok. **Çiz** sayfası Tinkercad kolaylığında ve tamamen Türkçe.
- **Şekiller:** kutu, silindir, küre, koni, vida deliği, somun yuvası, düz şekil, hazır STL
- **Yazı ve görsel:** Türkçe karakterli yazı, logo ve resim ekleme, **resimden kabartma**
- **Düzenleme:** fareyle taşıma, köşe tutamaçlarıyla boyutlandırma, Z'de kaldırma, ölçü kutusu, ızgara ve cetvel
- **Hizalama:** seçtiğin parçaya göre kenara, ortaya ya da üstüne hizala
- **Döndürme:** döndür, öne-arkaya yatır, sağa-sola yatır; tek tuşla 90° ya da düz yap
- **Araçlar:** grup, ayna, dizi, pah, çalışma düzlemi, AutoCAD gibi çizgi ve yay
- **Negatif parça:** delik ve oyuk açma; çizimi tek parça katı hâline getirme
- **Tolerans:** Sıkı / Normal / Gevşek geçme ve geçme testi parçası
- **Yüzey deseni:** pütürlü, dalgalı ve hücreli yüzeyler
- 80 hazır model, parça kütüphanesi ve tek tuşla **Dilimleyiciye gönder**

### 🛠️ Model araçları
- **Onar:** delikleri kapatır, ters dönmüş yüzleri düzeltir
- **En iyi yön:** en az destekle basılacak yönü bulur
- **Kesme:** düz kesim ve gövdelere ayırma
- **Tablaya sığacak şekilde böl:** büyük modelleri parçalara ayırır, istersen pim delikleri ekler
- **Basitleştir:** ağır modelleri yarıya, dörtte bire ya da onda bire indirir

### 🧪 IYOTEK Laboratuvarı
Standart dilimleyicilerde bulunmayan, baskıya imza atan deneysel teknikler:
- **Renk geçişi:** iki filament katman katman karışarak birinden diğerine geçer
- **Düzlemsel olmayan (non-planar) üst yüzey:** üst yüzey dalga şeklinde basılır
- **Desenli dış duvar:** elmas, üçgen, tuğla ve örgü desenleri
- **Tuğla katman**, **ahşap damarı** efekti, **mat / parlak bantlar**
- **LW-PLA köpürtme** ayarı, **akıllı timelapse**, **bitiş melodisi**
- **4 renkli fotoğraf baskısı:** fotoğrafı dört renkle kabartmaya çevirir
- **Hazır test baskıları:** ölçüsü ayarlanabilen iki renkli kutu, renk geçişli kule ve altlık

### 🎯 Kalibrasyon ve yardım
- **Kalibrasyon sihirbazı:** sıcaklık, akış, hız ve fan kuleleri, ilk katman testi
- Sorun çözücü rehber ve hızlı başlangıç rehberi
- Panelin içinden sorun bildirme

### 🧵 Filament makaraları
- Her makaranın kalan gramı baskı bitince kendiliğinden düşer
- Filament azalınca uyarır, maliyeti baskı başına hesaplar

### 📷 Kamera ve güvenlik denetimi
- Baskıyı panelden ya da telefondan canlı izle
- Beklenmeyen bir hareket görünce uyarır ya da baskıyı duraklatır, telefona bildirim gönderir
- **Tabla boş mu?** Baskıdan önce tabla, kaydettiğin boş tabla görüntüsüyle karşılaştırılır
- **Görüntü bilgisayarından çıkmaz;** bulut yok, yapay zekâ servisi yok

### 📱 Mobil uyum ve uzaktan erişim
- **Android uygulaması:** 6 haneli kodla saniyeler içinde eşleşir, baskı bitince bildirim gelir
- Panelin her sayfası telefona uyumlu: yazıcılar, Çiz, dilimleme, ön izleme ve kamera
- Telefonda sade görünüm; istersen bütün araçlar tek dokunuşla açılır
- **Ev dışından bağlantı:** uçtan uca şifreli; site adresinden yalnızca parolayla açılır
- **İkinci bilgisayar:** aynı kurulumla başka bir bilgisayar ana bilgisayarın ekranı olur

### 🔐 Diğer
- Yedek alma ve geri yükleme
- Yeni sürüm bildirimi (hiçbir bilgi gönderilmez)
- Türkçe arayüz ve Türkçe rehberler

---

## 🔒 Gizlilik

IYOTEK Panel bilgisayarında çalışır. Modellerin, yazıcı erişim bilgilerin ve kamera görüntülerin **senin bilgisayarında kalır.** Güncelleme denetimi yalnızca sürüm numarasını okur, senden hiçbir bilgi göndermez.

---

## 🎁 Beta dönemi: ücretsiz lisans

IYOTEK Panel şu anda **beta** aşamasında. **Tam sürüm çıkana kadar isteyen herkese ücretsiz lisans** veriyoruz; takipçilerimize de ücretsiz.

İlk 60 gün cihaz sınırı yoktur. Sonrasında ücretsiz planda 1 bilgisayar, 1 telefon ve 2 yazıcı kullanılır; fazlası silinmez, bekler.

Beta sürecinde bulduğun her hata ve önerin Türkiye'nin kendi 3D baskı yazılımını büyütüyor. **[Issues](https://github.com/iyotek/iyotek-panel/issues)** sekmesinden yazabilirsin.

---

## ❓ Sık sorulan sorular

**Ayrıca OrcaSlicer kurmam gerekiyor mu?**
Hayır. Windows kurulumu dilimleyiciyi içinde getirir.

**Bambu Lab yazıcılar destekleniyor mu?**
Hayır, Bambu Lab yazıcılar şu an kapsam dışı.

**İnternet olmadan çalışır mı?**
Evet. Panel ve yazıcı aynı yerel ağda olduğu sürece internet gerekmez. Ev dışından bağlantı ve sürüm bildirimi için internet gerekir.

**Kaynak kodu açık mı?**
Hayır. IYOTEK Panel kapalı kaynaklıdır; bu depo yalnızca tanıtım ve indirme içindir.

**Güncellemeleri nasıl alırım?**
Panel yeni sürüm çıktığında seni uyarır. Yeni kurulumu bu sayfadan indirip eskisinin üstüne kurman yeterli.

---

## 📄 Lisans

IYOTEK Panel kapalı kaynaklı bir yazılımdır; kaynak kodu paylaşılmaz. Tüm hakları IYOTEK'e aittir.

Dilimleme için kurulumla birlikte gelen **OrcaSlicer**, AGPL-3.0 lisanslı, açık kaynaklı ayrı bir programdır ve değiştirilmeden kullanılır. Kaynağı: [github.com/OrcaSlicer/OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer)

---

<div align="center">

**IYOTEK** · Türkiye'de geliştirildi 🇹🇷 · [iyotek.xyz](https://iyotek.xyz)

</div>
