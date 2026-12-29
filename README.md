<img src="logo.svg" width="72" alt="">

# Kredi Defteri

Kredinin gerçek maliyetini tek sayfada gösteren hesaplayıcı. Krediyi bir kez gir, bütün bölümler aynı krediden hesaplansın.

| Bölüm | Cevapladığı soru |
| --- | --- |
| Kredinin gerçek bedeli | Toplam ne öderim, yıllık maliyet kaç, bugün kapatsam ne olur? |
| Ev bütçesi | Bu eve ne kadar kredi çıkar, ne kadar nakit gerekir, taksit gelirime uyar mı? |
| Ara ödeme | Vade mi kısalsın, taksit mi düşsün? |
| Borç mu, mevduat mı | Kenardaki para nerede daha çok kazandırır? |
| Teklif kıyası | Hangi bankanın teklifi gerçekten ucuz? |
| Kurallar | Yasal sınırlar ve imza öncesi kontrol listesi |

## Kullanım

`index.html` dosyasını aç. Kurulum ve internet gerekmez. Telefon, tablet ve bilgisayara uyar; Safari'de Paylaş > Ana Ekrana Ekle ile kendi simgesiyle açılır. Girilen sayılar yalnızca o cihazda saklanır.

## Hesap yöntemi

- Taksit: vergili aylık faizle eşit taksit formülü.
- Yıllık maliyet: peşin masraflar düşüldükten sonra ele geçen paraya göre bileşik oran.
- Konutta erken ödeme tazminatı en yüksek yasal oranla alınır (kalan vade 36 aya kadar %1, üstü %2).
- Mevduat: 32 günlük vade, stopaj sonrası getiri yenilenir.

Kurallar 29 Aralık 2026'da kontrol edildi (BDDK 11364, 11604, 11620). Girişteki sayılar örnektir. Bilgi amaçlıdır, yatırım tavsiyesi değildir.

## Kaynak

Konu başlıkları için [petrolandeco, Kredi ve Borç Hesapları El Kitabı](https://petrolandeco.com/2026/12/kredi-ve-borc-hesaplari-el-kitabi.html) sayfasından yararlanıldı. Metin, tasarım ve kod bu depo için yazıldı. Yazı tipi: Figtree, SIL Open Font License.
