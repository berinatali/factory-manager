# 🏭 Factory Manager

Endüstri mühendisliği kavramlarını oyunlaştıran bir fabrika yönetim simülasyonu. Hammadde al, üret, sat ve 30 günde en yüksek kârı elde et.

**▶ Oyna (v2, görsel sürüm):** https://berinatali.github.io/factory-manager
**▶ Oyna (v1, GDevelop prototipi):** GDEVELOP-LINKI

## Oyun nasıl oynanır?
Karakterle adalar arasında gez ve istasyonlarda işlem yap:

| İstasyon | İşlem |
|---|---|
| Depo | 10 TL karşılığında 5 hammadde al |
| Üretim | 2 hammadde ile 1 ürün üret |
| Satış | Ürünü belirlediğin fiyattan sat |

Kontroller: ok tuşları veya A/D ile yürü, Boşluk ile zıpla, E ile işlem yap. Telefonda ekrandaki tuşları kullan.
Üst taraftaki butonlarla fiyatı değiştirebilir, işçi alabilir, bakım yapabilir ve günü bitirebilirsin.

## Kullanılan endüstri mühendisliği kavramları
- **Talep-fiyat ilişkisi:** Fiyat arttıkça günlük talep düşer.
- **Kapasite planlama:** Günlük üretim limiti işçi sayısına bağlıdır.
- **Stok yönetimi:** Hammadde ve ürün stoğu para akışını etkiler.
- **Bakım:** Makine her gün yıpranır, sağlığı 0 olursa üretim durur.
- **Sabit maliyet:** Her gün kira ve işçi gideri kesilir.
- **Performans analizi:** Gün sonunda kâr ve sipariş karşılama oranı gösterilir.
- **Yerleşim ve zaman:** İstasyonlar arası yürümek süre harcar.

## Sürümler
- **v1:** GDevelop'ta oyun mantığını kurduğum prototip (değişkenler, olaylar, butonlar).
- **v2:** Karakterli, adalı görsel sürüm (HTML, CSS, JavaScript).

## Geliştirme süreci
Oyunun fikrini, kurallarını ve endüstri mühendisliği mantığını ben belirledim. v1 prototipini GDevelop'ta kendim kurdum. v2 görsel sürümü Claude (Anthropic) ile birlikte geliştirdim.

## Sonraki adımlar
- Python ile 1000 günlük simülasyon yapıp en kârlı fiyat ve işçi sayısını bulmak
- Sonuçları grafiklerle görselleştirmek

## Teknolojiler
HTML, CSS, JavaScript (Canvas), GDevelop

## Hazırlayan
Berina Atali, Endüstri Mühendisliği öğrencisi
