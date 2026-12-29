# Kur’an İlim Yolculuğum

Türkçe arayüzlü, mobil uyumlu çevrimiçi Kur’an okuma ve öğrenme uygulaması.

## Netlify
Statik site. Build command boş; publish directory `.`. GitHub main dalındaki her gönderim otomatik yayımlanır.

## Türkçe Kur’an veri kaynakları
- **Mevcut ayet ve meal akışı:** AlQuran Cloud `tr.diyanet` edisyonu.
- **Alternatif Türkçe API:** https://kuranapp.com/ — sure listesi, Arapça metin, Diyanet/Diyanet Vakfı/Elmalılı mealleri ve ses uç noktaları sunduğunu belgeliyor. API anahtarı gerektirmediğini ve CORS desteğini belirtiyor.
- **Ek Türkçe meal ve kısa tefsir verisi:** https://mimyayin.com.tr/kuran/baglan/ — sure başına JSON; Arapça, üç Türkçe meal ve kısa Türkçe tefsir sunduğunu belirtiyor. Kullanım notu: metni değiştirmeden kullanmak ve kaynak/sürüm atfı yapmak gerekiyor.
- Bu API'lerin erişilebilirliği, veri doğruluğu ve kullanım şartları uygulama sahibi tarafından ayrıca izlenmelidir.

## Öğrenme içeriği
Kur’an ilimleri ve konu rehberleri başlangıç seviyesinde eğitim notlarıdır. Ayet numaraları araştırma başlangıç noktasıdır; tek başına tefsir veya fetva yerine geçmez. Nüzul rivayeti, hadis ve tefsir alıntısı gibi ayrıntılar kaynak kontrolü yapılmadan kesin bilgi olarak sunulmaz.

## Özellikler
- 114 sure listesi ve arama
- Arapça ayet ve Türkçe meal
- Ayet ses kaydı (Arapça okuyucu)
- Son okuma konumu, sure tamamlama takibi, ayet kaydetme ve kişisel notlar
- 20'den fazla konu rehberi ve 20 Kur’an ilimleri dersi; her birinde hedef, ayet örnekleri, çalışma ve düşünme sorusu

Kişisel kayıtlar cihazdaki tarayıcıda saklanır; cihazlar arasında otomatik eşitlenmez.
