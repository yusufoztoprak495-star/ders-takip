# Yeni özellikler: konuşulanlar ve yapılacaklar

Tarih: 23 Aralık 2026
Durum: Kararlar verildi. Kod yazılmadı, uygulama planı hazırlanmadı.

## Özet

| Sıra | Özellik | Ne yapar | Ön koşul |
| --- | --- | --- | --- |
| 1 | Arka plan fotoğrafı | Kullanıcı arka plana kendi fotoğrafını koyar | Yok |
| 2 | Beraber Çalış | İki kişi online odada birbirini görür, ortak sayaçla çalışır | Firebase projesi açılacak |

Sıra öneridir: arka plan daha küçük bir iştir ve dışarıda hesap açmayı gerektirmez. İki özellik birbirinden bağımsızdır, ayrı ayrı yapılır.

## Konuşulanlar ve kararlar

- **Beraber Çalış nasıl olacak?** Herkes kendi sayacıyla çalışırken diğerini görür. Ayrıca iki taraf da ortak çalışma başlatabilir. Günlük ve haftalık süreler görünür.
- **Altyapı:** Firebase seçildi. Supabase ücretsiz projede kullanılmayınca uykuya geçtiği için, cihazdan cihaza bağlantı da iki kişi aynı anda açık olmadan çalışmadığı için elendi.
- **Cihaz:** Yalnızca telefon. Veriler her cihazda ayrı durduğu için birden çok cihazın süreleri birleşmezdi, bu karar o sorunu kaldırır.
- **Bilgisayardaki eski kayıtlar:** Telefona kendiliğinden geçmez. Ayarlar'dan yedek indirilip telefonda yüklenir. Yükleme telefondaki verinin yerine geçer, önce telefonun yedeği alınmalıdır.
- **Galeri endişesi:** Uygulamada açık çıkarsa galerideki tüm fotoğraflara ulaşılabilir mi? Hayır. Galeri erişimi hiç istenmez, uygulamaya yalnızca seçilen fotoğraf gelir. Küçültülmüş kopyası cihazda kalır, çünkü saklanmazsa arka plan her açılışta kaybolur. Ayrıntısı "Galeri güvenliği" bölümünde.
- **Kapsam:** Şimdilik yalnızca yapılacaklar yazıldı. Kod ve uygulama planı sonraki adım.

---

## Özellik 1: Arka plan fotoğrafı

### Amaç

Kullanıcı arka plana kendi seçtiği bir fotoğrafı koyabilsin. Örnek: Boğaziçi'ni hedefleyen biri okulun fotoğrafını koyar ve çalışırken hedefini görür.

### İstenen (kesinleşen karar)

- Arka plan elle, bir fotoğrafla değiştirilebilecek.

Aşağıdaki "nasıl" kısımları öneridir, değiştirilebilir.

### Şu an nasıl çalışıyor

- Her temanın kendi çizilmiş arka planı var (`components/Backdrop.jsx`). Kartlar bu çizimin üstünde durur.
- Hata defteri için fotoğraf küçültme (`lib/imageCompress.js`) ve fotoğraf saklama (`data/images.js`) zaten var. Bu özellik onları kullanır, yeni kütüphane gerekmez.

### Yapılacaklar

#### 1. Fotoğraf seçme

**Ne:** Ayarlar'da "Arka plan" bölümü.

**Nasıl:**
- "Fotoğraf seç" düğmesi telefonda galeriyi, bilgisayarda dosya penceresini açar.
- Seçilen fotoğraf önce önizlemede görünür, "Kaydet" deyince uygulanır.
- "Fotoğrafı kaldır" temanın kendi arka planına döndürür.
- Fotoğraf olmayan ya da açılamayan dosyada anlaşılır bir Türkçe hata çıkar, eski arka plan kalır.

#### 2. Gösterme

**Ne:** Fotoğraf bütün sayfalarda ekranı kaplar.

**Nasıl:**
- Temanın çizimi yerine fotoğraf gelir. Temanın renkleri, kartları ve yazıları aynı kalır.
- Tek fotoğraf dört temada da geçerlidir.
- Fotoğraf oranı bozulmadan ekranı doldurur, taşan kısım kesilir. Sayfa kayarken fotoğraf sabit durur.
- Açılışta fotoğraf yüklenene kadar temanın düz rengi görünür.

#### 3. Okunabilirlik

**Ne:** Yazılar her fotoğrafın üstünde okunmalı.

**Nasıl:**
- Fotoğrafın üstüne temanın zemin renginde yarı saydam bir örtü gelir. Koyu temada fotoğraf kararır, açık temada açılır.
- "Örtü" kaydırıcısı fotoğrafın ne kadar belirgin olacağını ayarlar. Okunmayı bozacak kadar düşürülemez.
- İsteğe bağlı "Bulanıklık" kaydırıcısı.
- Kart içinde olmayan yazılar (sayfa başlıkları gibi) doğrudan fotoğrafın üstünde kalır, bunlar ayrıca kontrol edilir.

#### 4. Konum

**Ne:** Yatay bir fotoğraf telefonda dar kesilir, okul kadrajın dışında kalabilir.

**Nasıl:**
- Önizlemede fotoğrafın önemli noktasına dokunulur, kesme o noktaya göre yapılır.
- Önizleme telefon ve bilgisayar görünümünü birlikte gösterir.

#### 5. Saklama ve yedek

**Ne:** Fotoğraf cihazda kalır, internete gönderilmez.

**Nasıl:**
- Fotoğraf uzun kenarı yaklaşık 1920 piksele küçültülür. Hata defterindeki 1400 piksel sınırı büyük ekranda bulanık kalabilir.
- Boyut, yedekteki fotoğraf sınırına (yaklaşık 1,1 MB) sığacak şekilde ayarlanır, sığmazsa kalite düşürülür.
- Örtü, bulanıklık ve konum ayarları da yedeğe girer. Yeni alanlar yedek denetimine eklenir, yoksa geri yüklenmez.
- Yeni fotoğraf seçilince eskisi silinir, yer kaplamaz.
- "Örnek verilerle dene" şu an bütün fotoğrafları siliyor. Arka plan fotoğrafı bundan etkilenmemeli.
- Arka plan içermeyen eski bir yedek yüklenince mevcut arka plan korunur.

#### 6. Hafif mod

- Hafif mod arka planı tamamen kapatıyor. Fotoğraf da kapanır, Ayarlar'da bunun nedeni yazılır. Hafif mod kapanınca fotoğraf geri gelir.

#### 7. Galeri güvenliği

**Ne:** Uygulama galeriye hiçbir zaman erişemez, yalnızca kullanıcının seçtiği tek fotoğrafı alır.

**Nasıl:**
- Yalnızca tarayıcının standart dosya seçicisi kullanılır (`<input type="file" accept="image/*">`). Galeriyi telefon gösterir, uygulamaya yalnızca seçilen dosya verilir. Klasör ya da toplu galeri erişimi isteyen bir yöntem kullanılmaz.
- Çoklu seçim kapalıdır.
- Orijinal dosya saklanmaz. Fotoğraf yeniden çizilip küçültülür, yalnızca bu kopya cihazda kalır. Böylece konum ve çekim tarihi gibi gizli bilgiler de silinir. Bu testle denetlenir.
- Fotoğraf hiçbir sunucuya gönderilmez. Beraber Çalış eklenince de Firebase'e gitmez.
- "Fotoğrafı kaldır" kopyayı cihazdan gerçekten siler.
- Ayarlar'da kısa açıklama yazar: "Yalnızca seçtiğin fotoğraf alınır ve bu cihazda kalır. Galerine erişilmez."
- Yedek dosyası bu fotoğrafı içerir. Yedek indirirken bu belirtilir.
- Bilinen sınır: aynı `github.io` adresi altındaki diğer siteler tarayıcıda aynı depoyu paylaşır. O adreste güvenilmeyen kod yayınlanmamalıdır.

#### 8. Belgeler

- README özellik listesine, `SECURITY.md` ve `CLAUDE.md` kurallarına eklenir.

### Nasıl denenecek

- Yatay, dikey, çok büyük ve çok küçük fotoğraf. Telefonda çekilmiş, yan dönebilen fotoğraf.
- Çok açık ve çok koyu fotoğrafla dört temada okunabilirlik.
- Telefon ve masaüstü genişliği, internetsiz açılış.
- Yedek al, başka tarayıcıda yükle, arka plan aynı gelsin.
- Hata defteri fotoğraflarının bozulmadığı.

### İlk sürümde olmayacaklar

- Hazır üniversite fotoğrafları. Telif izni gerekir, kullanıcı kendi fotoğrafını seçer.
- İnternet adresinden fotoğraf ekleme. Güvenlik ayarı dış görselleri engelliyor.
- Tema başına ayrı fotoğraf, birden çok fotoğraf arasında dönme, video.

---

## Özellik 2: Beraber Çalış

### Amaç

İki kişi aynı odaya girer, birbirinin çalışıp çalışmadığını ve ne kadar çalıştığını görür, isterse aynı sayaçla birlikte çalışır.

### İstenenler (kesinleşen kararlar)

- Ortak çalışmayı iki taraf da başlatabilecek.
- Ortak çalışma dışında, diğer kişi kendi başına çalışıyorsa bu görünecek.
- Diğer kişinin günlük ve haftalık çalışma süresi görünecek.
- Altyapı Firebase olacak.
- Yalnızca telefondan kullanılacak. Süreler telefondaki kayıtlardan hesaplanır, cihaz birleştirme gerekmez.

Aşağıdaki "nasıl" kısımları öneridir, değiştirilebilir.

### Yapılacaklar

#### 1. Online altyapı

**Ne:** İki cihaz arasında bilgi taşıyan küçük bir online veritabanı.

**Nasıl:**
- Firebase Realtime Database kullanılır: değişiklik karşı tarafa anında düşer, ayrı sunucu yazmak gerekmez.
- Firebase projesini proje sahibi kendi Google hesabıyla açar.
- Kullanıcı üye olmaz. Uygulama arka planda anonim giriş yapar (cihaza şifresiz bir kimlik verir).
- Bağlantı ayarları `.env` dosyasından okunur. Repoya yalnızca boş `.env.example` girer. Yayın için aynı değerler GitHub Actions'a tanımlanır.
- Firebase'in web ayarları derlenen sitede görünür, bu normaldir. Korumayı veritabanı kuralları sağlar (madde 7).

#### 2. Oda kurma ve katılma

**Ne:** Menüde "Beraber Çalış" sayfası. Oda iki kişiliktir.

**Nasıl:**
- "Oda aç" bir kod ve davet linki üretir. Diğer kişi adını yazıp kodla ya da linkle katılır.
- Kod tahmin edilemeyecek kadar uzun ve rastgele olur. İkinci kişi girince oda kapanır, üçüncü kişi giremez.
- "Odadan çık" o kişinin odadaki bilgilerini siler. Kendi çalışma kayıtlarına dokunmaz.

#### 3. Diğer kişinin durumunu görme

**Ne:** Karşı taraf ne yapıyor?

```
Arkadaşın   Çalışıyor
Matematik · Türev      18:42 kaldı
Bugün 3 sa 10 dk · Bu hafta 14 sa
```

**Nasıl:**
- Durumlar: Çalışıyor, Molada, Boşta, Çevrimdışı (son görülme saatiyle).
- Pomodoro başlayınca, bitince ya da iptal edilince durum kendiliğinden gönderilir.
- Kalan saniye sürekli gönderilmez. Başlangıç zamanı ve süre bir kez gönderilir, karşı taraf kalanı kendi hesaplar. Böylece telefonun ekranı kapansa da sayaç doğru görünür.
- Bitiş zamanı geçmiş bir sayaç "Çalışıyor" diye gösterilmez.

#### 4. Günlük ve haftalık süre

**Ne:** Diğer kişinin bugün ve bu hafta toplam çalışma süresi.

**Nasıl:**
- Toplam, cihazdaki çalışma kayıtlarından hesaplanır. Pomodoro da elle eklenen çalışma da sayılır.
- Kayıt eklenince, silinince ya da düzenlenince yeni toplam gönderilir. Tek tek kayıtlar gönderilmez, yalnızca toplam gider.
- Seçili hedef ne olursa olsun (YKS, DGS, üniversite) bütün çalışmalar toplanır.
- Hafta pazartesi başlar, pazar biter. Haftalık Program sayfasındaki "ayın 4 haftası" düzeninden farklıdır.
- Toplam, ait olduğu günle birlikte gönderilir. Karşı taraf uygulamayı açmadıysa dünün süresi "bugün" diye görünmez.

#### 5. Ortak çalışma

**Ne:** İki kişinin aynı anda biten ortak sayacı. İki taraf da başlatabilir.

**Nasıl:**
1. Biri süreyi ve kendi dersini seçip "Ortak çalışma başlat"a basar. Sayaç onda hemen başlar.
2. Diğerinde "Ortak çalışma başladı, katıl" kartı çıkar. Dersini seçip katılır. Dersler farklı olabilir.
3. Sayaç ikisinde aynı anda biter, ardından ikisinde de aynı uzunlukta mola başlar.
4. Herkesin çalışması kendi günlüğüne kaydedilir.

Kurallar:
- Sayaç karşı tarafta kendiliğinden başlamaz, katılmak gerekir. Yoksa başında olmayan kişiye çalışma yazılır.
- Geç katılan yalnızca katıldığı andan sonrasını kazanır.
- Biri bırakırsa diğeri devam eder.
- Kendi sayacı çalışan kişi, onu bitirmeden ya da iptal etmeden ortak çalışmaya katılamaz.
- İkisi aynı anda başlatırsa ilk ulaşan geçerli olur, diğerine katılma kartı çıkar.
- Cihaz saatleri farklı olabilir, bu yüzden sayaç veritabanının saatine göre hesaplanır.

#### 6. Gizlilik

**Ne:** Karşı tarafa yalnızca gerekli bilgi gider.

- **Gider:** ad, durum, ders ve konu adı, sayaç zamanları, günlük ve haftalık toplam, son görülme.
- **Gitmez:** denemeler, netler, notlar, hata defteri, fotoğraflar, planlar, çalışma kayıtlarının ayrıntısı.
- "Paylaşımı durdur" düğmesi olur.
- Odaya girmeyen kullanıcı için hiçbir bağlantı kurulmaz.

#### 7. Güvenlik

- Veritabanı kuralları: odayı yalnızca üyeleri okur, herkes yalnızca kendi bilgisini yazar. Ortak sayacı iki üye de yazabilir.
- Alan türleri ve metin uzunlukları kurallarda sınırlanır.
- Sitenin güvenlik ayarı (CSP) şu an dışarı bağlantıyı tamamen kapatıyor. Yalnızca gereken Firebase adreslerine izin verilir.

#### 8. İnternet yokken

- Uygulamanın kalanı bugünkü gibi internetsiz çalışır.
- Beraber Çalış sayfası "Bağlantı yok" der. Bağlantı gelince son durum gönderilir.
- Başlamış ortak sayaç bağlantı kopsa da devam eder ve çalışma kaydedilir.

#### 9. Belgeler

- README ve `SECURITY.md` içindeki "sunucu yok" ve "veriler hiçbir sunucuya gönderilmez" ifadeleri güncellenir.
- `CLAUDE.md` içine yeni yapı ve kurallar eklenir.

### Nasıl denenecek

- İki ayrı tarayıcıyla: oda açma, katılma, durum görme, iki yönden ortak çalışma başlatma, geç katılma, bırakma.
- Üçüncü kişinin odaya girememesi ve dışarıdan verinin okunamaması.
- Telefonda ekran kapalıyken ve internet kesilip gelince.
- Gece 12'de ve pazartesi günü toplamların doğru sıfırlanması.
- Dört temada telefon genişliğinde görünüm. Masaüstünde yalnızca sayfanın bozulmadığına bakılır.

### İlk sürümde olmayacaklar

- Sohbet, ikiden fazla kişi, sıralama tablosu.
- Uygulama kapalıyken gelen bildirim.
- Cihazlar arası veri eşitleme.

---

## Sonraki adım

Arka plan fotoğrafı için uygulama planı hazırlanır, onaydan sonra kodlanır. Ardından Firebase projesi açılır ve Beraber Çalış'a geçilir.
