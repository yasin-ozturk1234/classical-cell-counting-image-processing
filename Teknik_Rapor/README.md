# Teknik Rapor – Hücre Sayımı ve Görüntü İşleme

Bu klasör, Fluo-N2DH-GOWT1 veri seti kullanılarak gerçekleştirilen hücre sayımı projesinin teknik raporlarını ve çalışmayı destekleyen ek materyalleri içermektedir.

## İçerik

- **Teknik Rapor (PDF):** Çalışmanın yöntemlerini, deney sonuçlarını ve performans değerlendirmelerini içeren nihai rapor.
- **Teknik Rapor (Word):** PDF raporunun düzenlenebilir DOCX sürümü.
- **Özet Video:** Hücre sayımı sürecini ve elde edilen sonuçları gösteren kısa video.

## Çalışmanın Kapsamı

Bu çalışmada klasik görüntü işleme yöntemleri kullanılarak mikroskobik görüntülerde hücre segmentasyonu ve sayımı gerçekleştirilmiştir.

Kontrast germe, filtreleme, eşikleme, morfolojik işlemler ve bağlı bileşen analizi farklı deneyler kapsamında değerlendirilmiştir.

## Nihai Sonuçlar

Doğrulama aşamasında en düşük MAE değerini elde eden Pipeline A, nihai yöntem olarak seçilmiştir. Bağımsız test kümesinde baseline yönteme kıyasla MAE değerinde %88,3 iyileşme elde edilmiştir.

## Kod ve Deney Dosyaları

Çalışmanın Jupyter Notebook dosyası, deney sonuçları ve değerlendirme görselleri GitHub deposunun diğer klasörlerinde bulunmaktadır.

Ana notebook: `Final/Classical_Cell_Counting_Image_Processing.ipynb`

Bu klasördeki dosyalar, projenin nihai teknik raporunu ve sonuçlarını belgelemektedir.
