# Fizik 2. sınıf, 1. dönem

Ders çalışma sitesi: **https://fwkn1806.github.io/fizik2-1dersler/**

Üç ders var: **Elektronik I**, **Diferansiyel Denklemler** ve **Fizmat**. Üçünün formülleri tek bir yerde, **Formül kütüphanesi**nde durur.

## Sayfalar

- **Ana sayfa** (`index.html`): "fizik" kelimesinin iki noktasından dalgalar yayılır ve üst üste biner. Alttaki dalga boyu ayarı hem bütün sitenin rengini hem de bu dalgaların sıklığını değiştirir. Dört düğmeden derslere ve kütüphaneye girilir, kaldığın yer düğmenin üstünde yazar.

### Elektronik I

- **Giriş** (`elektronik/`): Işıklı bir pano. Kelime ışık ışık yazılıdır, üstünden aralarında üçte bir periyot olan üç dalga geçer.
- **Ders** (`elektronik/ders/`): 10 haftalık konu anlatımı, simülasyonlar, çözümlü örnekler, testler, hesaplayıcılar ve devre kurulan bir sandbox.
- **Oyna** (`elektronik/ders/#oyna`): *Arıza dedektifi*, *Hangi lamba yanar?*, *Günün direnci* ve *63 refleksi*. Devreler sandbox ile aynı çözücüyle hesaplanır.

### Diferansiyel Denklemler

- **Giriş** (`diferansiyel/`): Bir denklemin çözüm ailesi. Renklerin her sınırı ayrı bir çözümdür ve hepsi aynı eğriye yaklaşır. i'lerin noktaları o eğrinin üstünde yüzer.
- **Ders** (`diferansiyel/ders/`): 18 konu. Her konuda anlatım, elle oynanan bir deney ve adım adım açılan örnekler var. 3.13'ün 11 alıştırması çözümlü.
- **Alan** (`diferansiyel/ders/#alan`): Kendi denklemini yazarsın, yön alanı çizilir. Tıkladığın yerden geçen çözümü, eğri ailesini ve istediğin açıdaki yörüngeleri gösterir.
- **Hesapla** (`diferansiyel/ders/#hesap`): İntegral çarpanı, sabit katsayılı denklem, Wronskian, Clairaut ve Lagrange. Hepsi adımlarını yazar.

### Fizmat

- **Giriş** (`fizmat/`): Düz şeritlerin kompleks bir fonksiyondan geçmiş hâli. Şeritler iki nokta arasında sarmal çizer, noktalardan biri i'nin noktasıdır.
- **Ders** (`fizmat/ders/`): Vektörlerden köşegenleştirmeye 7 hafta, 26 konu. Her konuda anlatım, elle oynanan bir deney, adım adım açılan örnekler ve videodaki yerine giden bağlantılar var.
- **Düzlem** (`fizmat/ders/#duzlem`): Kompleks fonksiyon, vektör alanı ya da matris yazarsın, üstüne istediğini çizersin, düzlem bükülünce nereye gittiğini görürsün. Alanlarda çemberin dolanımını ve akısını hesaplar.
- **Hesapla** (`fizmat/ders/#hesap`): Vektör, nabla, kompleks sayı, matris ve analitik fonksiyon. Hepsi adımlarını yazar.

### Formül kütüphanesi

- **Raflar** (`kutuphane/`): Üç dersten 167 formül, her biri bir kitap. Kitabı çekince açılır, formülün her parçasına (harfler, üsler, integral sınırları, kesir çizgisi, eşittir) tıklayınca ne olduğu, birimi ve neden orada olduğu yazar. Sayısal formüllerde bir harfi sürgüyle değiştirip sonucu grafikte görürsün. Arka yaprakta başka yazılışları, sık yapılan yanlış ve adım adım bir örnek var.
- **Semboller** (`kutuphane/#semboller`): "Bu harf neydi?" sorusu için. Bir harfe tıklayınca hangi derste ne anlama geldiği ve hangi kitaplarda geçtiği çıkar.
- Her kitabın kendi adresi vardır, örneğin `kutuphane/#ohm`. Derslerdeki her konunun sonunda o konunun kitapları durur.

Girişlerde çözülecek bir şey yoktur, düğmeye basıp derse geçersin. Destekleyen tarayıcılarda yeni sayfa bastığın yerden açılır. Her sayfa tek dosyadır, kurulum gerektirmez. Eski bulmacalı girişler deponun geçmişinde durur (`bd17c88`).

## Bilmen gerekenler

- İlerleme, oyun rekorları ve kaydedilen devreler yalnız kullandığın tarayıcıda saklanır. Devreleri başka cihaza **Proje > Devre kodunu kopyala** ile taşıyabilirsin.
- Diyot, transistör ve op-amp modelleri basitleştirilmiştir (ders notlarındaki 0,7 V modeli). Gerçek devre tasarımı için kullanma.
- Girişlerdeki resimler hazır görsel değildir, sayfada hesaplanır: iki kaynağın girişimi, aralarında 120° olan üç sinüs, y′ + 0,9y = g(x) denkleminin çözümleri ve w = ln((z − a)/(z − b)) dönüşümü. Hareket azaltma ayarı açıksa resim durur.
- Diferansiyel dersindeki çözüm eğrileri RK4 yöntemiyle çizilir, tekil noktalarda dururlar.
- Diferansiyel Denklemler dersi, Adil Mısır'ın *Diferansiyel Denklemler* kitabındaki konu sırasını izler. Kitabın metni ve şekilleri sitede yoktur, anlatım ve örnekler bu siteye aittir. Kitapta tutmayan sonuçlar ilgili konuda "Dikkat" notuyla, sayfa numarasıyla yazılıdır.
- Fizmat dersinin sırası, Pamukkale Üniversitesi Fizik Bölümü'nün [FIZ 201 videolarının](https://www.youtube.com/playlist?list=PLtDGxeDFduqDwDC0sutsGT7O30ngrrFn9) ilk yedisini (Vektörler 1'den Matrisler 2'ye) izler. Slaytların metni ve şekilleri sitede yoktur, anlatım ve örnekler bu siteye aittir. Bu, dersin resmî sayfası değildir. Slaytlarda tutmayan yerler ilgili konuda "Dikkat" notuyla yazılıdır.
- Fizmat'taki örneklerin sonuçları SymPy ile, matris ve nabla hesaplayıcıları NumPy ve SymPy ile karşılaştırılarak sınandı.
- Kütüphanedeki formüller ve örnekler SymPy ve SciPy ile yeniden hesaplanarak sınandı. Açtığın kitaplar yalnız kullandığın tarayıcıda işaretlenir.
- İntegral çarpanı hesaplayıcısı her denklemi çözemez. Çözemediğinde hangi kalıpları denediğini yazar.

## Lisanslar

Diferansiyel, Fizmat ve kütüphane sayfalarındaki formül yazı tipi "Dif Mat", IBM Plex Math'in yalnız gereken işaretleri içeren, büyük kök işaretleri daraltılmış hâlidir (© IBM Corp., SIL Open Font License 1.1). Başlık ve metin yazı tipleri Unbounded ve IBM Plex Sans, Google Fonts'tan gelir.
