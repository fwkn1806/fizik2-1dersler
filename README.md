# Fizik 2. sınıf, 1. dönem

Ders çalışma sitesi: **https://fwkn1806.github.io/fizik2-1dersler/**

## Sayfalar

- **Giriş** (`index.html`): "fizik" kelimesinin iki noktası kaçıp çift sarkaç olur. Yakalayıp yerine koyunca Elektronik I açılır. Alttaki dalga boyu ayarı bütün sitenin rengini değiştirir.
- **Elektronik I girişi** (`elektronik/index.html`): "elektronik" kelimesindeki i'nin noktası bir LED'dir. 9 V pille doğru direnci takınca yanar, yanlış dirençle patlar. LED'in rengi giriş sayfasındaki dalga boyundan gelir.
- **Elektronik I dersi** (`elektronik/ders/index.html`): 10 haftalık konu anlatımı, simülasyonlar, çözümlü örnekler, testler, hesaplayıcılar ve devre kurulan bir sandbox. Haftalar tek bir sinüs dalgasının üstünde duran ışıklardır, her haftanın konusunu anlatan hareketli bir sahnesi vardır.
- **Oyna** (`elektronik/ders/#oyna`): dersle ilgili dört oyun. Arızalı elemanı ifade ve ölçümle bulduğun *Arıza dedektifi*, diyotlu devrelerde *Hangi lamba yanar?*, her gün yenilenen *Günün direnci* ve zaman sabitini yakaladığın *63 refleksi*. Devreler sandbox ile aynı çözücüyle hesaplanır.

İki girişi de uğraşmadan geçmek için sol alttaki çipe basmak yeter.

Her sayfa tek dosyadır, kurulum gerektirmez.

## Bilmen gerekenler

- Test ilerlemesi, oyun rekorları ve kaydedilen devreler yalnız kullandığın tarayıcıda saklanır. Devreleri başka cihaza **Proje > Devre kodunu kopyala** ile taşıyabilirsin.
- Diyot, transistör ve op-amp modelleri basitleştirilmiştir (ders notlarındaki 0,7 V modeli). Gerçek devre tasarımı için kullanma.
- LED bulmacasında iletim gerilimleri tipik değerlerdir (kırmızı 1,8 V, mavi 3,0 V), pilin iç direnci yok sayılır.
- Giriş sayfasındaki sarkaç sürtünmesiz çift sarkaç denklemleriyle, RK4 yöntemiyle hesaplanır.
