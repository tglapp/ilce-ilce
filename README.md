# İlçe İlçe

<img src="icon.svg" width="120" alt="İlçe İlçe logosu">

81 ilin yapbozu. Türkiye haritasından bir il seçilir, o ilin ilçeleri boş haritada yerine oturtulur. Tamamlanan il haritada renklenir.

## Çalıştırma

Kurulum ya da derleme yok, düz HTML ve JavaScript.

- **GitHub Pages:** Settings > Pages > Source: "Deploy from a branch", dal: `main`, klasör: `/ (root)`.
- **Bilgisayarda:** `python3 -m http.server` komutunu bu klasörde çalıştırıp `http://localhost:8000` adresini aç. `index.html` dosyasına çift tıklamak yetmez, tarayıcı `ilceler.json` dosyasını o şekilde yüklemez.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `index.html` | Oyunun tamamı: görünüm, kod ve menüdeki il haritası |
| `ilceler.json` | 81 ilin 973 ilçesinin sınırları |
| `icon.svg` | Logo, tarayıcı sekmesi simgesi |
| `icon-180.png` | iPhone ana ekran simgesi |
| `icon-512.png`, `icon-1024.png` | Mağaza ve tanıtım için büyük logo |

`ilceler.json` satır biçimi: `[plaka, sıra, ad, renk, ton, etiketX, etiketY, svgYolu]`. Koordinatlar her il için ayrı ölçeklidir. `sıra` değişirse oyuncuların yarım kalan oyunları bozulur.

## Kurallar ve alınan kararlar

- Her oyunda 3 ipucu var. Üçüncü yanlışta harita sıfırlanır.
- Tepsideki parçalar renksizdir, çünkü renk ipucu oluyordu. Parça yerine oturunca renklenir.
- Boş haritada ilçe sınırları görünmez, yalnızca ilin dış hattı vardır. "Sınırları göster" seçeneği açar.
- Tepside yukarı ya da çapraz çekmek veya kısa basılı tutmak parçayı kaldırır, yana kaydırmak tepsiyi kaydırır. Tarayıcının kendi kaydırması bilerek kapalıdır, parçayı elden alıyordu.
- Haritanın iyice dışına bırakılan parça yanlış sayılmaz.
- Açılışta menü gelir ve il seçmek zorunludur.
- İl bulma modu bilerek kaldırıldı, benzeri çok. Oyunun farkı ilçeler.

## Kayıt

İlerleme tarayıcının `localStorage` alanında, `tr-yapboz-1` anahtarında durur. Cihazlar arasında taşınmaz. Eski kayıtlar için İstanbul, Ankara ve İzmir'in anahtarları `ist`, `ank`, `izm`; diğer iller `i` + plaka (ör. `i69`).

## Veri ve lisans

İl ve ilçe sınırları © [OpenStreetMap katkıcıları](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Sınırlar sadeleştirildi. Veri şu derlemelerden alındı:

- İlçeler (2020): [izzetkalic/geojsons-of-turkey](https://github.com/izzetkalic/geojsons-of-turkey)
- İller: [cihadturhan/tr-geojson](https://github.com/cihadturhan/tr-geojson)

İlçe adları [turkey-neighbourhoods](https://www.npmjs.com/package/turkey-neighbourhoods) listesiyle karşılaştırıldı. Yazı tipleri Google Fonts'tan yüklenir (Barlow, Barlow Condensed).

Logo, Uşak ilinin ilçe sınırlarından üretildi (yukarıdaki veri).

Kodun lisansı henüz seçilmedi.
