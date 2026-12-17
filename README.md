# Super Apple Quest — Mustafa'nın iPear 18 Pro Macerası

**Super Apple Quest**, tamamen tarayıcı üzerinde çalışan (HTML5 Canvas + Vanilla JavaScript + Web Audio API), 16-bit piksel sanat estetiğine sahip yatay kaydırmalı (side-scroller) bir **Arcade Platform** oyunudur.

---

## 1. Proje Fikri ve İmza Etkileşim

Oyunda oyuncu, **Mustafa** karakterini kontrol ederek günlük hayatında vakit geçirmeyi en çok sevdiği parodi mekânlardan (**Gimsan Market**, **Starbeans Kahve Molası**, **Burger Boss Durağı**, **Pear Ekosistem Koridoru** ve **Büyük Final Sahnesi**) geçer. Yol boyunca karşısına çıkan **Droid-Bot**, **Zamzun Ultra** ve katlanabilen **Z-Fuld** düşmanlarını Mario tarzı üstlerine zıplayarak etkisiz hale getirir.

* **Kardeşi Yusuf Hedefi:** İlk 4 bölümün sonunda Mustafa'yı kardeşi **Yusuf** bekler. Mustafa onun yanına ulaştığında bölüm tamamlanır ve `Enter` tuşuyla bir sonraki bölüme geçilir.
* **Final Hedefi — iPear 18 Pro:** 5. bölümün sonunda Dev Boss'u aşarak parlayan **iPear 18 Pro**'ya ulaşan oyuncu oyunu kazanır.
* **İmza Etkileşim (Gerçek Sesli Tepkiler & Üst Yorum Kutusu Modu):**
  * Mustafa hasar aldığında, düşman ezdiğinde, seviye başladığında/bittiğinde veya Game Over olduğunda kendi özgün ses kayıtlarıyla tepki verir.
  * Oyuncular anasayfadaki **"Seslendirmeyi Diyalog Olarak Göster"** seçeneğini açarak etkileşim seslerini kapatabilir; bu modda konuşmalar ekranın üst kısmındaki özel piksel **Yorum Kutusu** içinde retro 8-bit efekt sesi eşliğinde görüntülenir.

---

## 2. Zorluk Seviyeleri, Checkpoint ve Oyun Mekaniği

Oyunda başlangıçta iki farklı zorluk modu bulunur:

| Özellik | `Give me Story` (Hikâye & Keşif) | `Give me Pear Man` (Yüksek Ödül) |
| :--- | :--- | :--- |
| **Amaç** | Mekanikleri ve ileri bölümleri rahatça görmek | Yüksek skor ve gerçek arcade meydan okuması |
| **Düşman Hasarı** | 12 HP | 28 HP |
| **Mustafa Vuruş Hasarı** | 75 DMG | 100 DMG |
| **Düşman Sağlığı (Normal / Z-Fuld / Boss)** | 75 / 150 / 225–300 HP | 100 / 200 / 400–500 HP |
| **Adaptif Bölüm Süreleri** | 135 / 130 / 125 / 120 / 130 sn | 85 / 80 / 80 / 75 / 85 sn |
| **Checkpoint Sayısı (Bölüm 1–5)** | 1 / 1 / 1 / 1 / 0 (Finalde yok) | 1 / 1 / 2 / 2 / 0 (Finalde yok) |
| **Etraftaki Ödül Sayısı & Skor Çarpanı** | Temel ödüller (`1.0x`) | Ekstra Pear ödülleri + bonuslar (`1.75x`) |

### Checkpoint ve Kesintisiz Süre (Persistent Timer) Kuralı
* **Checkpoint Bayrakları:** Bölümlerdeki ışıklı bayrak direklerinden geçildiğinde checkpoint aktifleşir ve oyuncu can kaybettiğinde (boşluğa düştüğünde veya HP sıfırlandığında) başa dönmek yerine son aktif checkpoint noktasından yeniden doğar.
* **Kesintisiz Süre:** Oyuncu öldüğünde ve kalan canıyla yeniden doğduğunda **bölüm süresi yenilenmez**; tam olarak öldüğü andaki kalan saniyeden devam eder.
* **Süre Bitimi:** Süre sıfırlandığında kalan cana bakılmaksızın oyun doğrudan sona erer (**Game Over**).

### Toplanabilir Eşyalar ve Güçlendirmeler
* **Gimsan 330ml İçecek (`soda.png`):** `+25 HP` can doldurur.
* **Gimsan Çiğ Köfte Dürüm (`durum.png`):** `+45 HP` can doldurur.
* **Starbeans Latte Kahve (`latte.png`):** `+30 HP` can ve **5 saniye Kafein Hızı** (`1.28x` koşu hızı) verir.
* **Burger Boss Menü (`burger.png`):** `+60 HP` büyük can yenilemesi sağlar.
* **Pear Watch (`smartwatch.png`):** Adaptif süre sayacına **`+12 saniye` ek süre** ve `+250` bonus puan ekler.
* **PearPods Pro (`headphones.png`):** 1 düşman darbesini hasarsız emen **Gürültü Engelleme Kalkanı (ANC)** ve `+250` bonus puan verir.

---

## 3. Görsel Dil, Renkler, Tipografi ve Varlık Kaynakları

* **Görsel Tarz:** Tüm karakterler, düşmanlar ve toplanabilir eşyalar **16-bit HD piksel sanat (pixel-art)** tarzında yapay zekâ araçlarıyla sıfırdan üretilmiş, ardından arka planları şeffaf RGBA `.png` formatına dönüştürülmüştür (`assets/sprites/`).
* **Özgünlük ve %100 Parodi Yaklaşımı:** İnternetten indirilmiş stok fotoğraf, gerçek kişi yüzü veya tescilli marka/logo kullanılmamıştır. Tüm eşya, mekân ve düşman adları görsellerle birebir uyumlu parodi tasarımlardır (*Soda 330 mL Classic*, *Gimsan Market*, *Starbeans Kahve*, *Burger Boss*, *Pear Watch*, *PearPods Pro*, *iPear 18 Pro*, *Droid-Bot*, *Zamzun* ve *Z-Fuld*).
* **Renk Paletleri:** 5 bölümün her biri farklı atmosfer paletine sahiptir (Gimsan Lacivert/Gümüş, Starbeans Zümrüt Yeşili/Ahşap, Burger Boss Bordo/Kehribar, Pear Ekosistem Gece Mavisi/Cam, Final Neon Bordo/Altın).
* **Yazı Tipi (Açık Lisans):** Arayüz ve oyun içi HUD metinlerinde Türkçe karakter destekli **[Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans)** (Google Fonts — **SIL Open Font License 1.1**) kullanılmıştır; çevrimdışı durumlar için `Courier New` / `system-ui` yedeği mevcuttur.
* **Ses Kaynakları:**
  * `assets/sounds/` klasöründeki sesli replikler proje sahibi tarafından özgün olarak hazırlanıp kesilmiştir.
  * Zıplama, düşman ezme, checkpoint, kalkan engelleme, diyalog efekti, seviye tamamlama, Game Over ve arka plan 8-bit chiptune müziği harici dosya olmadan **Web Audio API** ile gerçek zamanlı sentezlenir.

---

## 4. Teknik Mimari, Güvenlik ve Kullanılan Teknolojiler

Proje harici bir oyun motoru veya sunucu bağımlılığı olmadan saf web standartlarıyla geliştirilmiştir ve **GitHub Pages** üzerinde doğrudan çalışır:

* **HTML5 Canvas 2D & 4K Retina Ölçekleme:** Mantıksal çözünürlük `1280x720` olarak tasarlanmıştır; `window.devicePixelRatio` çarpanıyla (`3x`'e kadar) fiziksel ekran çözünürlüğüne keskin şekilde ölçeklenir.
* **Sabit Zaman Adımlı Oyun Döngüsü (Fixed Timestep):** `requestAnimationFrame` içinde `60 FPS` (`1000 / 60 ms`) sabit adım biriktiricisi (accumulator) kullanılır; böylece 60 Hz, 120 Hz veya 144 Hz ekranlarda fizik hızı birebir aynı kalır.
* **Fizik ve Çarpışma (AABB):** 2 boyutlu tile haritası (`12x90` karo) üzerinde AABB çarpışma kontrolü, tek yönlü platformlar, yatay hareketli platformlar, checkpoint tetikleme, **Coyote Time** (kenardan düştükten sonra 7 kare zıplama toleransı) ve **Jump Buffer** (yere değmeden 8 kare önce zıplama girişi hafızası) uygulanmıştır.
* **Modern HTML5 Arayüz Bileşenleri:** Anasayfadaki *Nasıl Oynanır*, *Mustafa'nın Sevdikleri & Nefret Ettikleri* ve *Skor Tablosu* pencereleri yerel `<dialog closedby="any">` elementi ve tarayıcı uyumluluk yedeğiyle (`showModal()`) oluşturulmuştur.
* **Güvenlik ve Gizlilik:**
  * Tüm dinamik skor tablosu satırları XSS riskine karşı `document.createElement` ve `textContent` ile güvenli biçimde oluşturulur.
  * Sayfada sıkı bir **Content-Security-Policy (CSP)** meta başlığı bulunur.
  * Kişisel e-posta adresi paylaşılmaz; skor bildirimi **GitHub Issue** bağlantısı üzerinden yapılır.
  * Depodaki sistem ve geçici dosyaları (`.DS_Store` vb.) hariç tutmak için `.gitignore` eklenmiştir.
* **Kalıcı Veri (`localStorage`):** En yüksek skor, seçili zorluk, genel ses düzeyi ve diyalog/ses modu `saq_*` anahtarlarıyla tarayıcıda saklanır.
* **Mobil Uyumluluk:** Dokunmatik cihazlarda ve dar ekranlarda otomatik açılan şeffaf sol/sağ/zıpla/duraklat kontrolleri ve dokunmatik geçiş butonları mevcuttur.

---

## 5. Kontroller ve Çalıştırma

### Kontroller
* **Hareket:** `A / D` veya `Sol / Sağ Ok`
* **Zıplama:** `Space`, `W` veya `Yukarı Ok` *(basılı tutarak daha yükseğe zıplanır)*
* **Seviye Geçişi / Devam:** `Enter`
* **Duraklat:** `P` | **Ses Aç/Kapat:** `M`
* **Mobil:** Ekrandaki dokunmatik yön ve zıplama butonları

### Kurulum, Yayınlama ve Skor Tablosu Güncelleme
Herhangi bir derleme (build) adımı gerekmez:
1. `index.html` dosyasını doğrudan modern bir tarayıcıda açabilir veya depoyu **GitHub Pages** üzerinden yayınlayabilirsiniz.
2. Skor bildirimi butonu `https://github.com/Lightning-S99/Super-Apple-Quest/issues/new` adresine bağlıdır; oyuncular tek tıkla otomatik doldurulmuş rekor bildirimi açabilir.
3. GitHub Issue üzerinden gönderilen doğrulanmış yeni yüksek skorları `index.html` içindeki `LEADERBOARD_DATA` dizisine ekleyip commit atmanız yeterlidir.
