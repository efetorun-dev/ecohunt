# EcoHunt — Hafta 1 teslimatı (v0.1.6)

## Çalıştırma
- Klasörü bilgisayara çıkarın.
- PWA/kamera/GPS izinleri için klasörü bir yerel sunucu üzerinden açın (ör. VS Code Live Server: `http://localhost:5500`).
- `index.html` dosyasını açın. Dosyaya çift tıklayarak (`file://`) açmak kamera, GPS ve Service Worker özelliklerini kısıtlar.
- Harita altlığı ve Leaflet ilk yüklemede internet bağlantısı ister.

## Hafta 1 kapsamı
- Mobil uyumlu saha arayüzü, Gözcü ve Saha Operatörü demo rolleri.
- Beş kat ve avlu şematik krokileri; LAB bölümünden kat görseli (PNG/JPG/WebP) içe aktarma.
- Dış mekân Leaflet/OSM tabanlı harita, GeoJSON poligon içe aktarma, geofence test modu ve canlı GPS izleme anahtarı.
- Kamera ile fotoğraf çekimi; destekleyen tarayıcılarda QR kamera taraması, ayrıca açıkça etiketlenmiş demo QR seçeneği.
- Fotoğraf maskeleme, pin akışı, temizlik doğrulama prototipi, anti-cheat kontrolleri.
- localStorage tabanlı yerel veri, CSV/JSON dışa aktarma, teknik test paneli ve temel PWA shell.

## Bilinen sınırlar
- Gerçek okul krokileri ve doğrulanmış okul GeoJSON sınırı saha ekibinden bekleniyor.
- QR kodları prototipte statik örnek tokenlardır; gerçek güvenlik için sunucu tarafından üretilen, imzalı ve süreli token gerekir.
- Roller yalnızca istemci tarafında demo amaçlıdır; gerçek yetkilendirme backend/RLS ile yapılmalıdır.
- Kayıtlar cihazda tutulur; backend/senkronizasyon henüz yoktur.
- Fotoğraf analizi sezgiseldir; gerçek temizlik kanıtı veya bağımsız bilimsel ölçüm değildir.
- Harita karoları ve ilk Leaflet indirmesi internet gerektirir; offline modda saha haritası garanti edilmez.
- Kamera ve GPS gerçek cihaz/izinle ayrıca test edilmelidir.

## Okul krokisi gizliliği
Okul planları hassas olabilir. Yalnızca proje ekibinin kullanma izni bulunan görselleri kullanın; bu prototip görselleri yalnızca yerel tarayıcı depolamasında saklar.
