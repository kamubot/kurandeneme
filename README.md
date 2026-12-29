# Kur’an İlim Yolculuğum

Türkçe arayüzlü, mobil uyumlu çevrimiçi Kur’an okuma ve öğrenme uygulaması.

## Yayın
Netlify statik yayın: build komutu boş, publish directory `.`. GitHub `main` dalındaki her gönderim otomatik yayımlanır.

## Uygulama özellikleri
- 114 surenin Türkçe adları, arama ve Mekkî/Medenî bilgisi
- Arapça ayet, Türkçe meal ve Türkçe çeviriyazı okunuş
- Ayet ses kaydı (Arapça tilavet; Türk okuyucu kaydı değildir)
- Ayet seviyesinde kısa tefsir alanı (API yanıtında mevcutsa)
- Sure içi kelime/meal araması ve sure:ayet hızlı geçişi
- Son okuma yeri, tamamlanan sureler, favori ayetler, kişisel notlar
- 20 Kur’an ilimleri dersi ve 26 konu rehberi
- Hadis başvuru kaynaklarına bağlantılar; kaynaksız hadis metni gösterilmez

## Veri kaynakları
- Kur’an metni, Diyanet Vakfı meali, okunuş ve ses alanları: İdamedya Kur’an API, https://idamedya.org/api/ (metin, meal, okunuş ve ses hakları kaynak sahiplerine aittir; içerik değiştirilmeden kullanılmalı ve kaynak gösterilmelidir).
- Kısa Türkçe tefsir ve ek meal verileri: mim açık JSON, https://mimyayin.com.tr/api/kuran/v1/ (veriler değiştirilmeden kullanılmalı; Tanzil.net, QuranEnc.com ve sürüm atfı yapılmalıdır).
- İkincil yedek meal: AlQuran Cloud API.

## Sınırlamalar ve doğruluk
- Okunuş alanı Türkçe harflerle birebir fonetik yazım değil, Türkçe kullanıcıya yönelik çeviriyazıdır; doğru mahreç ve tecvid eğitiminin yerini tutmaz.
- Ses kaydı Arapça okuyucuya aittir; Türk okuyucu kaydı değildir.
- Tefsir yalnız API'nin ilgili ayet için döndürdüğü metin mevcutsa gösterilir.
- Hadis içerikleri otomatik üretilmez; kullanıcı resmî başvuru kaynaklarına yönlendirilir.
- Ders ve konu rehberleri başlangıç düzeyinde eğitim notlarıdır; fetva veya akademik tefsir yerine geçmez.
- Kişisel kayıtlar cihazın tarayıcısında saklanır; cihazlar arasında eşitlenmez.
