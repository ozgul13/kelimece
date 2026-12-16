# Kelimece — Türkçe Wordle

Tek dosyalık, bağımlılıksız bir Türkçe kelime oyunu. 6 denemede 5 harfli gizli kelimeyi bul.
Tarayıcıda doğrudan çalışır ve GitHub Pages'te yayınlanmaya hazırdır.

## Özellikler

- 6 deneme, 5 harfli gizli kelime
- Türkçe alfabeye uygun ekran klavyesi (ç, ğ, ı, i, ö, ş, ü) ve fiziksel klavye desteği
- Türkçe büyük harf kuralı: `i → İ`, `ı → I`
- Aynı harften birden fazla olduğunda doğru renklendirme
- Harf çevirme, sarsma, zıplama animasyonları
- İstatistikler: oyun sayısı, başarı yüzdesi, seri, en iyi seri, tahmin dağılımı (`localStorage`)
- Sonucu 🟩🟨⬛ emoji ızgarası olarak kopyalama (yayındayken site bağlantısıyla birlikte)
- "Nasıl oynanır" penceresi ve onaylı yeni oyun butonu
- Mobil uyumlu koyu tema
- Geniş kelime dağarcığı: 1.076 cevap kelimesi ve toplam 5.281 geçerli tahmin

## Dosya Yapısı

| Dosya | Açıklama |
| ----- | -------- |
| `index.html` | Oyunun tamamı: HTML, CSS, JavaScript ve kelime listeleri |
| `README.md` | Bu açıklama |
| `LICENSE` | MIT lisansı |
| `.nojekyll` | GitHub Pages'in dosyaları olduğu gibi sunmasını sağlar |

## Yerelde Çalıştırma

1. `index.html` dosyasına çift tıkla; oyun tarayıcıda açılır.
2. İstersen basit bir yerel sunucuyla da açabilirsin:

   ```bash
   python -m http.server 8000
   ```

   Ardından tarayıcıda `http://localhost:8000` adresine git.

## GitHub Pages ile Yayınlama

### 1) Tarayıcıdan (en kolay yol)

1. GitHub'da **New repository** ile yeni bir depo oluştur (örnek ad: `kelimece`), **Public** seç.
2. Depo sayfasında **Add file → Upload files** ile `index.html`, `README.md`, `LICENSE` ve `.nojekyll` dosyalarını sürükleyip **Commit changes** de.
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
Oyun göreli yol kullanmadığı için depo adı ne olursa olsun sorunsuz çalışır.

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

Şu an listede 1.076 cevap kelimesi ve 4.205 ek geçerli tahmin olmak üzere toplam **5.281** kelime vardır.
Kelime listesi kaynakları: TDK Güncel Türkçe Sözlük derlemesi (`CanNuhlar/Turkce-Kelime-Listesi`) ve Türkçe sıklık listesi (`hermitdave/FrequencyWords`).

## Lisans

MIT — ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsin.
