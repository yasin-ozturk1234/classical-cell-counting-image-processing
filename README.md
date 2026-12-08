# Klasik Görüntü İşleme Yöntemleriyle Hücre Sayımı

## 1. Proje Hakkında

Bu proje, Cell Tracking Challenge veri setindeki Fluo-N2DH-GOWT1 floresan mikroskopi görüntülerinde klasik görüntü işleme yöntemleri kullanılarak hücre segmentasyonu ve sayımı yapılmasını amaçlamaktadır.

Çalışmada derin öğrenme kullanılmadan; görüntü iyileştirme, filtreleme, eşikleme, morfolojik işlemler ve bağlı bileşen analizi yöntemleri karşılaştırılmıştır.

## 2. Veri Seti ve Deneysel Tasarım

- **Veri seti:** Fluo-N2DH-GOWT1
- **Kullanılan sekanslar:** Sequence 01 ve Sequence 02
- **Görüntü boyutu:** 1024 × 1024 piksel
- **Rastgele tohum (Seed):** 29030
- **Geliştirme kümesi:** 10 görüntü
- **Doğrulama kümesi:** 5 görüntü
- **Bağımsız test kümesi:** 15 görüntü

Test görüntüleri üç ayrı beş karelik blok hâlinde değerlendirilmiştir.

## 3. Nihai Yöntem

Kontrollü deneyler sonucunda üç farklı görüntü işleme pipeline'ı geliştirilmiş ve doğrulama kümesindeki en düşük MAE değerine göre Pipeline A seçilmiştir.

**Pipeline A işlem adımları:**

1. Gri seviye görüntüye dönüştürme
2. %1–%99 yüzdelikleri arasında kontrast germe
3. Gaussian Blur (5×5)
4. Sabit eşikleme (T=50)
5. Morphological Closing (5×5)
6. 8 bağlantılı Connected Component Labeling
7. Minimum bileşen alanı: 20 piksel

## 4. Nihai Test Sonuçları

| **Metrik** | **Baseline** | **Pipeline A** |
|---|---:|---:|
| MAE | 35,33 | 4,13 |
| RMSE | 38,90 | 4,38 |
| Bias | +35,33 | +4,13 |
| Tam doğru sayım oranı | %0 | %0 |
| Ortalama işlem süresi | 0,011023 sn | 0,053639 sn |

Pipeline A, bağımsız test kümesinde Baseline yöntemine kıyasla MAE değerini yaklaşık %88,3 azaltmıştır.

Bununla birlikte Pipeline A'nın test görüntülerinde sistematik fazla sayım yaptığı ve tam doğru sayım oranının %0 olduğu göz önünde bulundurulmalıdır. Ayrıca Pipeline A, Baseline yöntemine göre yaklaşık 4,87 kat daha uzun işlem süresine sahiptir.

Doğrulama kümesinde Pipeline A için elde edilen MAE 1,6, RMSE 2,0 ve ortalama işlem süresi yaklaşık 0,042576 saniyedir.

## 5. Depo Yapısı

Proje dosyaları, çalışma aşamalarına ve dosya türlerine göre aşağıdaki şekilde düzenlenmiştir:

```text
classical-cell-counting-image-processing/
│
├── Final/
│   ├── README.md
│   ├── Classical_Cell_Counting_Image_Processing.ipynb
│   └── ... (temel nihai deney ve test dosyaları)
│
├── On_Test/
│   ├── README.md
│   └── ... (ön test aşamasına ait dosyalar)
│
├── Teknik_Rapor/
│   ├── README.md
│   ├── Yasin_Ozturk_Goruntu_Isleme_Teknik_Rapor_Guncel.docx
│   ├── Yasin_Ozturk_Goruntu_Isleme_Teknik_Rapor_Guncel.pdf
│   └── Hucre_Sayimi_Ozet_Video.mp4
│
├── deney_sonuclari/
│   ├── README.md
│   └── ... (ek CSV ve JSON deney sonuçları)
│
├── rapor_gorselleri/
│   ├── README.md
│   └── ... (deney ve test görselleri)
│
└── README.md
```

### Klasörlerin İçerikleri

- **Final/**: Nihai Jupyter Notebook ve temel nihai deney/test dosyaları.
- **On_Test/**: Ön test aşamasında gerçekleştirilen kontrollü deneyler, doğrulama çalışmaları ve ilgili dosyalar.
- **Teknik_Rapor/**: Güncel teknik raporun PDF ve Word sürümleri, çalışmanın özet videosu ve klasör açıklamalarını içeren README dosyası.
- **deney_sonuclari/**: Yoğunluk dönüşümü, filtreleme, segmentasyon, morfoloji ve pipeline karşılaştırmalarına ait ek CSV ve JSON sonuçları.
- **rapor_gorselleri/**: Deney, yöntem karşılaştırması ve test değerlendirmelerine ait görseller.

Nihai çalışmanın Jupyter Notebook dosyasına [buradan ulaşabilirsiniz](https://github.com/yasin-ozturk1234/classical-cell-counting-image-processing/blob/main/Final/Classical_Cell_Counting_Image_Processing.ipynb).

## 6. Kullanılan Teknolojiler

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## 7. Tekrarlanabilirlik

Deneylerde kullanılan görüntü seçimleri, parametreler, doğrulama sonuçları, kilitlenmiş test tahminleri ve performans ölçümleri depoda ilgili klasörlerde sunulmuştur.

Veri setinin kendisi GitHub deposuna eklenmemiştir. Deneylerin yeniden çalıştırılabilmesi için veri setinin ayrıca temin edilmesi gerekmektedir.

## 8. Çalışmanın Sürüm ve Dosya Sürecine İlişkin Not

Projenin önceki çalışma aşamasında oluşturulan dosyalarda bozulma ve bütünlük sorunları yaşanmıştır. Bu nedenle çalışma, aynı veri seti, veri seçimleri ve deneysel sonuçlar esas alınarak yeniden düzenlenmiş ve dosyaların daha düzenli biçimde sunulabilmesi amacıyla yeni bir GitHub deposu oluşturulmuştur.

Bu depo, çalışmanın yeniden düzenlenmiş ve kontrol edilmiş dosyalarını içermektedir. Önceki çalışmanın deneysel sonuçları değiştirilmeden, mevcut dosya yapısı ve raporlama süreci yeniden oluşturulmuştur.

## 9. Yapay Zekâ Kullanım Beyanı

Bu çalışmanın hazırlanma sürecinde yapay zekâ araçlarından destek alınmıştır. Bu araçlar; Python kodlarının geliştirilmesi ve hata ayıklanması, görüntü işleme yöntemlerinin açıklanması, deney sonuçlarının yorumlanması ve teknik raporun düzenlenmesi aşamalarında yardımcı olarak kullanılmıştır.

Veri setinin seçimi, deneysel çalışmaların yürütülmesi, yöntemlerin uygulanması, sonuçların kontrol edilmesi ve nihai değerlendirmelerin yapılması proje çalışmasının bir parçası olarak gerçekleştirilmiştir. Yapay zekâ araçlarından alınan çıktılar doğrudan doğrulanmış bilimsel sonuçlar olarak kabul edilmemiş; çalışma kapsamında kontrol edilerek değerlendirilmiştir.

Yapay zekâ araçlarının kullanımı, çalışmanın yöntem ve sonuçlarına ilişkin sorumluluğu ortadan kaldırmamaktadır. Nihai içerik ve değerlendirmelerden çalışmanın yazarı sorumludur.
