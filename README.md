# Kelimece — Türkçe Wordle

Bağımlılıksız bir Türkçe kelime oyunu. 6 denemede 5 harfli gizli kelimeyi bul.
Tarayıcıda doğrudan çalışır; GitHub Pages'te yayınlandığında **Android ve iPhone'da uygulama gibi** ana ekrana eklenebilir ve internet olmadan oynanabilir (PWA).

## Özellikler

- 6 deneme, 5 harfli gizli kelime
- Türkçe alfabeye uygun ekran klavyesi (ç, ğ, ı, i, ö, ş, ü) ve fiziksel klavye desteği
- Türkçe büyük harf kuralı: `i → İ`, `ı → I`
- Aynı harften birden fazla olduğunda doğru renklendirme
- Harf çevirme, sarsma, zıplama animasyonları
- İstatistikler: oyun sayısı, başarı yüzdesi, seri, en iyi seri, tahmin dağılımı (`localStorage`)
- Sonucu 🟩🟨⬛ emoji ızgarası olarak kopyalama (yayındayken site bağlantısıyla birlikte)
- "Nasıl oynanır" penceresi ve onaylı yeni oyun butonu
- Mobil uyumlu koyu tema, çentikli ekranlar için güvenli alan desteği
- Geniş kelime dağarcığı: 1.076 cevap kelimesi ve toplam 5.281 geçerli tahmin
- **PWA desteği:** Android ve iPhone'da ana ekrana eklenince tam ekran açılır, çevrimdışı çalışır
- Uygulama ikonları, manifest ve service worker (çevrimdışı önbellek) dahil

## Dosya Yapısı

| Dosya | Açıklama |
| ----- | -------- |
| `index.html` | Oyunun tamamı: HTML, CSS, JavaScript ve kelime listeleri |
| `manifest.webmanifest` | PWA bilgileri: uygulama adı, ikonlar, tam ekran ayarı |
| `sw.js` | Service worker: dosyaları önbelleğe alır, çevrimdışı açılışı sağlar |
| `icon-192.png`, `icon-512.png` | Uygulama ikonları |
| `icon-maskable-512.png` | Android uyarlanabilir (maskable) ikon |
| `apple-touch-icon.png` | iPhone/iPad ana ekran ikonu |
| `README.md` | Bu açıklama |
| `LICENSE` | MIT lisansı |
| `.nojekyll` | GitHub Pages'in dosyaları olduğu gibi sunmasını sağlar |

Tüm dosyalar depo kökünde olmalıdır; hiçbir dosyayı alt klasöre taşımayın.

## Yerelde Çalıştırma

1. `index.html` dosyasına çift tıkla; oyun tarayıcıda açılır.
2. PWA özelliklerini (service worker, çevrimdışı önbellek, kurulum) test etmek için basit bir yerel sunucu kullan:

   ```bash
   python -m http.server 8000
   ```

   Ardından tarayıcıda `http://localhost:8000` adresine git.

> Not: Service worker yalnızca `https://` veya `http://localhost` üzerinde çalışır.
> Dosyayı çift tıklayarak (`file://`) açtığında oyun yine çalışır; ancak ana ekrana
> yükleme ve çevrimdışı önbellek yalnızca GitHub Pages adresinde (HTTPS) etkin olur.

## GitHub Pages ile Yayınlama

### 1) Tarayıcıdan (en kolay yol)

1. GitHub'da **New repository** ile yeni bir depo oluştur (örnek ad: `kelimece`), **Public** seç.
2. Depo sayfasında **Add file → Upload files** ile şu dosyaların **tamamını** sürükleyip **Commit changes** de:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `README.md`, `LICENSE` ve `.nojekyll`.
   (Daha önce yalnızca `index.html` yüklediysen yeni dosyaları eklemen ve `index.html`'in yeni sürümüyle değiştirmen gerekir.)
3. **Settings → Pages** bölümüne git.
4. **Build and deployment → Source** olarak **Deploy from a branch** seç.
5. **Branch** olarak `main`, klasör olarak `/(root)` seç ve **Save**'e bas.
6. 1-2 dakika sonra oyun şu adreste yayında olur:
   `https://<kullanici-adin>.github.io/kelimece/`

### 2) Komut satırından

```bash
git init
git add .
git commit -m "Kelimece: Türkçe Wordle"
git branch -M main
git remote add origin https://github.com/<kullanici-adin>/kelimece.git
git push -u origin main
```

Ardından yukarıdaki **Settings → Pages** adımlarını bir kez uygula.

> İpucu: Depo adını `<kullanici-adin>.github.io` yaparsan site doğrudan
> `https://<kullanici-adin>.github.io/` adresinde açılır. Diğer adlarda adres
> `https://<kullanici-adin>.github.io/<depo-adi>/` biçiminde olur.

Her `git push` sonrası site 1-2 dakika içinde otomatik güncellenir.
Oyun ve PWA dosyaları göreli yol kullandığı için depo adı ne olursa olsun sorunsuz çalışır.

## Telefona Yükleme (Android ve iPhone)

Site GitHub Pages'te yayına girdikten sonra (`https://<kullanici-adin>.github.io/kelimece/`):

### Android (Chrome)

1. Siteyi Chrome'da aç.
2. Sağ üstteki **⋮** menüsünden **Uygulamayı yükle** (veya **Ana ekrana ekle**) seçeneğine dokun.
3. Onayla; **Kelimece** ikonu ana ekranına ve uygulama çekmecesine eklenir.
4. Alternatif: Oyun içindeki **?** (Nasıl Oynanır) penceresinde Chrome uygun olduğunda çıkan **Uygulamayı Yükle** butonunu kullanabilirsin.

### iPhone / iPad (Safari)

1. Siteyi **Safari**'de aç (Chrome'da değil).
2. Alt taraftaki **Paylaş** simgesine (kare içinde yukarı ok) dokun.
3. **Ana Ekrana Ekle** → **Ekle**'ye dokun.
4. **Kelimece** ikonu ana ekrana eklenir; dokunduğunda tam ekran, uygulama gibi açılır.

### İkisinde de

- Uygulama tam ekran (adres çubuğu olmadan) açılır ve çentik/çubuk için güvenli alanı hesaba katar.
- İlk açılıştan sonra dosyalar önbelleğe alınır; **internet olmadan da oynanabilir**.
- İstatistikler ve seri cihazda (`localStorage`) saklanır.
- Site güncellendiğinde uygulama bir sonraki açılışta (internet varken) yeni sürümü alır.
- Mağazalarda (Play Store / App Store) listelenmez; kurulum tarayıcıdan "Ana ekrana ekle" ile yapılır.

## Nasıl Oynanır

- Her satıra 5 harfli geçerli bir Türkçe kelime yaz ve **GİR** ile onayla.
- 🟩 Yeşil: harf doğru yerde.
- 🟨 Sarı: harf kelimede var ama yanlış yerde.
- ⬛ Gri: harf kelimede hiç yok.
- 6 denemede kelimeyi bulursan kazanırsın.

## Özelleştirme

Her şey `index.html` içindedir:

- **Kelime listesi:** `ANSWERS` (gizli cevap olabilecek, sık kullanılan kelimeler) ve `EXTRA` (kabul edilen ek tahminler).
  Yeni kelime eklemek için listeye 5 harfli, küçük harfli bir kelime yazman yeterli.
  Cevaplar TDK Güncel Türkçe Sözlük'te yer alan 5 harfli kelimeler arasından, sıklık listelerine göre özenle seçilmiştir;
  argo, küfür ve uygunsuz kelimeler listeye alınmamıştır.
- **Tema renkleri:** `<style>` içindeki `:root` değişkenleri (`--correct`, `--present`, `--absent`, `--bg` ...).
- **Deneme sayısı:** `ROWS` sabiti (6 önerilir; tahta ve istatistikler buna göre çalışır).
- **Klavye düzeni:** `KEY_ROWS` dizisi.
- **Uygulama adı, ikonlar, renkler:** `manifest.webmanifest` (ikonları değiştirirsen aynı dosya adlarını koruyabilirsin).
- **Çevrimdışı önbellek:** `sw.js` içindeki `VERSION` değeri. İkon, manifest veya `sw.js` gibi önbelleğe alınan dosyaları değiştirdiğinde `VERSION` değerini artır (ör. `kelimece-v2`) ki eski önbellek temizlensin. `index.html` zaten her açılışta ağdan taze sürümü kontrol eder.

Şu an listede 1.076 cevap kelimesi ve 4.205 ek geçerli tahmin olmak üzere toplam **5.281** kelime vardır.
Kelime listesi kaynakları: TDK Güncel Türkçe Sözlük derlemesi (`CanNuhlar/Turkce-Kelime-Listesi`) ve Türkçe sıklık listesi (`hermitdave/FrequencyWords`).

## Lisans

MIT — ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsin.
