# NDL Proforma

NDL lift proforma portalı. Kullanıcılar e-posta ve şifreyle giriş yapar; proformalar ve cari kartlar her hesaba özel tutulur. Ürün kütüphanesi ve proformayı kesen firmalar herkes için ortaktır ve yalnızca yönetici tarafından değiştirilir.

- **Pano:** menünün ilk sayfası. Sol üstteki logo sayfayı baştan yükleyip Pano'yu açar (açık taslak korunur).
- **Genel arama:** üst çubuktaki arama kutusu sayfa değiştirmeden, hemen altında hızlı sonuçlar gösterir: proformalar, cari kartlar ve ürünler (eşleşen kısım işaretlenir; oklar ve Enter ile seçilir, `/` tuşu aramaya gider). Boşken son proformalar listelenir. Bir sonuç seçilince proforma Kayıtlar'da ayrıntısı açık hâlde, cari kart Cari'de, ürün Ürünler'de açılır; *Kayıtlar'da detaylı ara* aramayı Kayıtlar'a taşır. Tablet ve telefonda üst çubuktaki büyüteç düğmesiyle açılır. Proforma sayısı, bu ayki tutar, cari ve lift sayısı, son 6 ayın grafiği, en çok teklif verilen modeller, son proformalar ve en çok çalışılan cariler.
- **Hesap ayarları:** sağ üstteki profil menüsünden açılır. Ad, soyad (zorunlu), unvan, telefon ve profil fotoğrafı; iki aşamalı doğrulama, şifre değiştirme ve çıkış. Adı ve soyadı girilmemiş hesap, ilk girişte bunları tamamlamadan devam edemez; kayıt formunda da istenir.
- **Taslak özeti:** sağ üstteki *Toplam* düğmesi, oluşturulmamış (ya da kaydedilmemiş değişikliği olan) son proformanın özetini açar: cari, firma, marka ve dil, kalınan adım, kalemler ve toplam. *Önizle* proformanın A4 sayfasını PDF görünümünde bir pencerede açar (telefonda yakınlaştırılabilir); *Devam et* proforma oluşturucuda kalınan adıma götürür; *Temizle* taslağı boşaltır (kayıtlı proformada yalnızca kaydedilmemiş değişiklikleri atar, *Geri al* ile geri gelir). Proforma oluşturulunca taslak sıfırlanır. Proforma sayfasındaki *Yeni proforma* düğmesi de açık taslağı kapatıp boş bir proforma açar.
- **Duyurular:** yönetici *Yönetim* sayfasından duyuru yayınlar (bilgi / uyarı / önemli); tüm aktif kullanıcılar sayfanın en üstünde görür. Kullanıcı bir duyuruyu kapatabilir; yönetici duyuruyu yayından kaldırabilir ya da silebilir.
- **Üyelik ve onay:** yeni kayıtlar yönetici onayını bekler; yönetici *Yönetim* sayfasından hesapları onaylar, dondurur ya da siler. İlk kaydolan hesap yönetici olur.
- **Şifreler:** şifreler yalnızca tek yönlü özet (bcrypt) olarak saklanır; yönetici dahil hiç kimse bir şifreyi göremez. Yönetici, şifresini unutan kullanıcıya sıfırlama e-postası gönderebilir ya da geçici bir şifre verebilir. Geçici şifre verildiğinde kullanıcının açık oturumları kapanır; daha önce açılmış bir oturum da o andan itibaren hiçbir veriye erişemez. Kullanıcı ilk girişte kendi şifresini belirlemeden devam edemez.
- **İki aşamalı doğrulama:** *Hesap ayarları* → *İki aşamalı doğrulama* → *Kurulumu başlat*. Telefondaki kimlik doğrulama uygulamasıyla (Google Authenticator, Microsoft Authenticator, 1Password vb.) karekod okutulur ve uygulamadaki kod girilir. Açıldıktan sonra her girişte şifreye ek olarak bu kod sorulur. **Yönetici yetkileri yalnızca iki aşamalı doğrulamayla açılmış oturumda çalışır**; yönetici kurulumu yapana kadar uygulamayı kullanıcı olarak görür. Telefonunu kaybeden kullanıcının doğrulamasını yönetici *Yönetim → Hesaplar*'dan sıfırlar; yöneticinin kendi doğrulaması Supabase panelinden (*Authentication → Users* → kullanıcı → MFA kaydını sil) sıfırlanır.
- **Firmalar:** proformayı kesen firmalar (ör. Düelsan, Ahkos Otomotiv) ortak bir listede tutulur: unvan, adres, logo, başlık yazıları, garanti notu, menşe, numara öneki ve banka bilgileri. Başlık yazıları, garanti notu ve menşe İngilizce ve Türkçe ayrı girilir; Türkçesi boş bırakılırsa Türkçe proformada İngilizcesi basılır. Yalnızca yönetici ekler ve değiştirir. Firma bilgileri proforma oluşturulurken proformaya kopyalanır; firma sonradan değişse de kesilmiş proforma değişmez.
- **Markalar (NDL / DLP):** her proforma bir markaya aittir; 1. adımda firmanın altında seçilir (son kullanılan marka yeni proformada hazır gelir). Ürün kodları ve adları seçilen markayla (NDL 5010 ↔ DLP 5010), proformanın sağ üstündeki logo da o markanınkiyle basılır (`ndl.jpg`, `dlp.jpg`).
- **Proforma dili:** arayüz Türkçedir; proforma çıktısı (önizleme, PDF, Excel) **Türkçe** ya da **İngilizce** basılır. Dil, cari kart seçilince kartın ülkesine göre (Türkiye → Türkçe) ya da kartta seçili dile göre gelir; *Belge Bilgileri*'nde değiştirilebilir. Başlıklar, belge başlığı (ör. PROFORMA FATURA), ürün ve opsiyon adları, açıklamalar ve banka bilgileri başlıkları seçilen dilde basılır. Listedeki şartlar ve aynı kalıptaki şartlar dil değişince kendiliğinden çevrilir (ör. *100% ADVANCE PAYMENT* ↔ *%100 PEŞİN ÖDEME*, *45 DAYS* ↔ *45 GÜN*, *4 WEEKS AFTER PAYMENT* ↔ *ÖDEMEYİ TAKİBEN 4 HAFTA*); serbest yazılmış metin olduğu gibi kalır ve uyarı verilir.
- **Proforma:** firma, marka ve cari kart seçimi (firma ve cari zorunlu; yeni proforma boş başlar) → seçili markanın kütüphanesinden lift seçimi (kapasite, kapak türü, platform boyutu veya özel boyut, powerpack voltajı, opsiyonlar, fiyat) → belge bilgileri, şartlar ve **HS kodları** → önizleme ve oluşturma. Proformayı oluşturan kişinin adı ve soyadı (ve unvanı) **Hazırlayan** olarak proformaya kaydedilir; çıktıda gösterilip gösterilmeyeceği her proformada seçilir (her yeni proforma gösterilecek şekilde açılır; gizliyse 3. adımda uyarı çıkar). Hazırlayan bilgisi olmayan eski proformalarda proformanın sahibi basılır. HS kodlarını (GTİP) kullanıcı girer; bir proformaya birden çok kod eklenebilir ve proformada virgülle ayrılarak basılır. Daha önce kullanılan kodlar öneri olarak gelir.
- **Sistem numarası:** her proformaya oluşturulduğu anda veritabanı bir numara verir (ör. PI2026/0007). Önek seçilen firmadan gelir (ör. DU2026/0012, AH2026/0013); sıra numarası tüm firmalarda ortaktır, sırayla artar ve sonradan değiştirilemez. Düzenlenen proforma numarasını korur.
- **Çıktı:** A4 PDF ve formüllü Excel (.xlsx). Ürün, opsiyon ve yedek parça fotoğrafları önizlemede, PDF'te ve Excel'de *IMAGE* sütununda görünür (opsiyonlar ana ürünün fotoğrafının altında). Hiçbir kalemin fotoğrafı yoksa sütun gösterilmez.
- **Kayıtlar:** her proformanın bir **aşaması** vardır: *Hazırlandı*, *Müşteriye İletildi*, *Müzakere Sürecinde* (süreçte); *Onaylandı*, *Siparişe Dönüştü* (olumlu); *Reddedildi*, *İptal Edildi* (olumsuz). Aşama listeden değiştirilir, anında kaydedilir ve tarihiyle aşama geçmişine yazılır (*Geri al* ile hemen geri alınabilir). Üstteki *Teklif Süreci* şeridi her aşamadaki proforma sayısını ve tutarını gösterir; tıklanınca liste o aşamaya süzülür. Liste aşamaya göre gruplu (gruplar açılıp kapanır) ya da tarihe göre görüntülenir. Süreçteki tekliflerde geçerlilik (opsiyon) süresi dolanlar ve 3 gün içinde dolacaklar işaretlenir. **Detaylı arama** numara, alıcı, adres, cari kodu, ürün kodu ve adı, GTİP, şartlar ve hazırlayanda arar; birden çok kelime yazılırsa hepsi eşleşir, Türkçe karakter ve büyük/küçük harf fark etmez. Cari kart ve sıralama (tarih, tutar, numara, alıcı) her zaman görünür; *Detaylı filtreler* altında para birimi, marka, proforma dili, içerdiği ürün, tutar aralığı ve tarih aralığı vardır. Etkin filtreler etiket olarak gösterilir ve tek tek kaldırılabilir. Her satırda proformanın markası ve dili görünür; *Düzenle* ile değiştirme (aşama korunur), *Tekrarla* ile yeni numaralı kopya. Her cari kartın altında o cariye ait proformalar aşamalarıyla listelenir.
- **Ürünler:** ortak ve sabit ürün kütüphanesi (NDL 2026 kataloğuyla başlar), **NDL** ve **DLP** olarak iki görünümdedir. İki marka aynı ürünleri aynı kod numarası ve ölçülerle kullanır; tek kayıt iki markada da görünür, kod seçili markayla gösterilir. Yalnızca bir markada satılan ürün kartında *Marka* alanından işaretlenir. Her ürünün İngilizce ve Türkçe adı vardır (katalog ürünlerinin Türkçe adları öneri olarak gelir; yönetici düzeltebilir). Lift, opsiyon ve yedek parça fotoğrafları katalogdan alınmıştır (`img/lifts`, `img/options`, `img/spares`). Diğer kullanıcılar yalnızca görüntüler; ürün eklemek, silmek, değiştirmek ve fotoğraf yüklemek yöneticiye aittir.
- **Cari:** cari kart oluşturma ve düzenleme; kartta varsayılan para birimi, şartlar ve proforma dili (ülkeye göre, Türkçe ya da İngilizce)
- **Örnek şablon:** yeni hesaplar boş bir proformayla başlar. İsteyen *Örnek şablonu aç* ile hayali bir firma ve yer tutucu fiyatlarla doldurulmuş bir örnek görebilir; bu şablon gerçek bir müşteri ya da teklif içermez.

Statik bir sitedir (GitHub Pages). Giriş ve veri için [Supabase](https://supabase.com) kullanır; derleme adımı yoktur.

## Kurulum (bir kez, ~10 dakika)

1. **Supabase projesi açın.** supabase.com → *New project*. Bölge olarak Avrupa'dan birini (ör. Frankfurt) seçin. Veritabanı şifresini kendiniz belirleyin ve saklayın.
2. **Tabloyu kurun.** Supabase → *SQL Editor* → *New query* → bu depodaki [`schema.sql`](schema.sql) dosyasının tamamını yapıştırın → *Run*.
3. **Site adresini tanıtın.** Supabase → *Authentication* → *URL Configuration*:
   - *Site URL*: `https://KULLANICI-ADINIZ.github.io/ndl-proforma/`
   - *Redirect URLs*: aynı adresi ekleyin.
   Onay ve şifre yenileme e-postalarındaki bağlantılar bu adrese döner.
4. **Bağlantı bilgilerini yazın.** Supabase → *Project Settings* → *API* sayfasından **Project URL** ve **anon / publishable** anahtarı kopyalayın. GitHub'da [`config.js`](config.js) dosyasını açın → kalem simgesi → iki değeri tırnakların içine yapıştırın → *Commit changes*.
5. Birkaç dakika sonra siteyi açın, **Hesap oluşturun**, e-postanızdaki onay bağlantısına tıklayın.

> `config.js` boşken site **demo modunu** önerir: hesaplar ve veriler yalnızca o tarayıcıda tutulur. Arayüzü denemek içindir.

## Güvenlik

- `anon` / `publishable` anahtar tarayıcıda kullanılmak için tasarlanmıştır ve herkese açık olabilir. Verileri `schema.sql`'deki satır düzeyi güvenlik (RLS) kuralları korur: her kullanıcı yalnızca kendi satırlarını görür ve değiştirir.
- `service_role` / `secret` anahtarı **asla** bu depoya yazmayın.
- Firma unvanı, adres ve banka bilgileri koda yazılmaz; yönetici *Firmalar* sayfasından girer ve veritabanında saklanır.
- Proforma tutarı ve “Hazırlayan” adı sunucuda belirlenir; uygulamanın gönderdiği değer yerine kalemlerden ve hesabın profilinden yazılır.
- Denetim kayıtları ve kullanım oturumları 2 yıl saklanır; daha eskileri her gece silinir. Bunun için Supabase'de *Database → Extensions → pg_cron* açık olmalı ve `schema.sql` eklenti açıldıktan sonra bir kez daha çalıştırılmalıdır.
- Supabase'in ücretsiz e-posta servisi saatte birkaç e-postayla sınırlıdır. Ekip büyürse *Authentication → SMTP Settings* altından kendi e-posta sunucunuzu bağlayın.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `index.html` | Sayfa iskeleti ve kütüphaneler. Kendi dosyalarımız `?v=…` sürüm etiketiyle çağrılır; her yayında bu sayı artırılır ki tarayıcı eski ve yeni dosyaları karıştırmasın (GitHub Pages dosyaları 10 dakika önbellekte tutar) |
| `styles.css` | Tasarım (SF Pro sistem fontu, açık/koyu tema, telefon yerleşimi) |
| `app.js` | Arayüz: giriş, menü, sayfalar, olaylar |
| `proforma.js` | Fiyat hesabı, proforma sayfası, PDF ve Excel üreticileri |
| `store.js` | Supabase oturumu ve kullanıcıya özel kayıt (ya da demo) |
| `catalog.js` | NDL 2026 kataloğu: modeller, kapasiteler, platform ölçüleri, opsiyonlar, yedek parçalar ve Türkçe ad önerileri (yalnızca katalogdan; fiyat ve müşteri bilgisi yok). DLP aynı kayıtları DLP koduyla kullanır |
| `img/lifts/`, `img/options/`, `img/spares/` | Katalogdan alınmış ürün fotoğrafları (ürün başına bir JPEG; dosya adı ürün kimliğidir) |
| `img/thumbs/` | Aynı fotoğrafların liste ve önizleme için 200 px kopyaları (PDF/Excel ve ürün kartı asıllarını kullanır) |
| `config.js` | Supabase bağlantı bilgileri |
| `schema.sql` | Veritabanı tabloları, satır kuralları (RLS), ortak ürün kütüphanesi ve firmalar, proforma numarası, onay, duyuru, denetim kayıtları ve yönetici fonksiyonları |
| `duelsan.jpg` | Eski (firmasız) proformaların logosu |
| `ndl.jpg`, `dlp.jpg` | Marka logoları (proformanın sağ üstü) |

## Yerelde çalıştırma

```bash
python3 -m http.server 8000
```

Ardından `http://localhost:8000` adresini açın.
