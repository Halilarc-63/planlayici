# Planlayıcı: GitHub Pages ile yayınlama rehberi

Bu pakette uygulamanın tüm dosyaları hazır:

- `index.html`: uygulamanın kendisi
- `manifest.webmanifest`: "Ana ekrana ekle" için uygulama bilgileri
- `sw.js`: internet olmadan açılmayı sağlayan dosya
- `icons/`: uygulama simgeleri
- `.nojekyll`: GitHub'ın dosyaları olduğu gibi yayınlaması için (silme)

## 1. GitHub hesabı
1. github.com adresine git, hesabın yoksa **Sign up** ile ücretsiz aç. Varsa giriş yap.

## 2. Depo (repository) oluştur
1. Sağ üstte **+** → **New repository**.
2. **Repository name:** `planlayici` (küçük harf, boşluk yok).
3. **Public** seçili olsun (ücretsiz GitHub Pages için gerekir).
4. **Create repository**'ye bas.

## 3. Dosyaları yükle
1. Yeni açılan sayfada **uploading an existing file** bağlantısına tıkla.
2. Zip dosyasını bilgisayarında **klasöre çıkar**. İçindeki her şeyi (`index.html`, `manifest.webmanifest`, `sw.js`, `icons` klasörü, `.nojekyll`) tarayıcıya sürükle.
   - `.nojekyll` dosyası bazı bilgisayarlarda gizli görünür. Görünmüyorsa bu dosya olmadan da çalışır, sorun olmaz.
3. Sayfanın altında **Commit changes**'e bas.

## 4. GitHub Pages'i aç
1. Depoda **Settings** → soldan **Pages**.
2. **Source:** *Deploy from a branch*.
3. **Branch:** `main`, klasör `/ (root)` seç → **Save**.
4. 1-2 dakika bekle, sayfayı yenile. En üstte adresin çıkar:
   `https://KULLANICI-ADIN.github.io/planlayici/`

## 5. Telefonda "uygulama" gibi yükle
- **Android (Chrome):** Adresi aç → sağ üst ⋮ menü → **Uygulamayı yükle** ya da **Ana ekrana ekle**.
- **iPhone (Safari):** Adresi aç → **Paylaş** simgesi → **Ana Ekrana Ekle**.

## 6. Eski verilerini taşı (önemli)
Tarayıcılar verileri adrese göre ayrı saklar. claude.ai'daki sayfada girdiğin dersler ve hedefler yeni adrese **kendiliğinden geçmez**.
1. Eski sayfada **Ayarlar → Dışa aktar** → metni kopyala.
2. Yeni adreste **Ayarlar → İçe aktar** → metni yapıştır.

## 7. Güncelleme yapmak
Yeni bir `index.html` aldığında depoda dosyaya gir, **Add file → Upload files** ile aynı adlı dosyayı yükle. Uygulama internet varken kendini yeniler. Değişiklik görünmüyorsa sayfayı bir kez kapatıp aç.

## Bilmen gerekenler
- Depo **herkese açık** olduğu için kodu herkes görebilir. Şu an içinde şifre ya da anahtar yok, sorun değil. İleride yapay zekâ anahtarını **asla** bu depoya koyma.
- Veriler hâlâ her kişinin kendi telefonunda duruyor. Hesap ve bulut senkron bir sonraki adımda.
- iPhone'da bir süre kullanılmayan uygulamaların verisi silinebilir. Önemli verileri dışa aktarıp bir yere yedekle.
