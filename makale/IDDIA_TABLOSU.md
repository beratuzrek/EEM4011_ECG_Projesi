# İDDİA TABLOSU

**Hedef dergi:** Biomedical Signal Processing and Control (Elsevier, Q1)

**Çalışmanın kapsamı:** ECGSYN kullanılarak üretilen 45 sentetik EKG kaydında, genlik eşiğine dayalı D1 ve türev enerjisine dayalı D2 R-tepesi tespit yöntemlerinin kontrollü gürültü ve filtreleme koşullarında karşılaştırılması.

## Katkı cümlesi

This study compares amplitude-threshold and derivative-energy R-peak detectors on 45 ECGSYN-generated recordings, quantifying heart-rate estimation error and R-peak detection performance under controlled noise and filtering conditions.

## İddia ve kanıt tablosu

| İddia | Kanıt (ölçüm/deney) | Şekil veya tablo | Durum |
|---|---|---|---|
| 1. İlk 15 sentetik kayıtta filtresiz D1 HR MAE = 19,259 bpm ve D2 HR MAE = 0,032 bpm. | İlk 15 kayıttaki filtresiz HR MAE ölçümleri. | `tablo_asama2.csv` | Var |
| 2. Aynı 15 kayıtta 50 Hz notch sonrasında D1 HR MAE = 6,645 bpm ve D2 HR MAE = 0,000 bpm (üç ondalığa yuvarlanmış). | Aynı kayıtlarda filtre öncesi ve sonrası HR MAE ölçümleri. | `tablo_asama2.csv`, `tablo_asama2_filtreli.csv`; `sekil2_welch.png` frekans içeriğini gösterir. | Var |
| 3. Bağımsız 15 sentetik test kaydında D1 HR MAE = 0,082555 ± 0,317019 bpm; D2 HR MAE = 0,000655 ± 0,001360 bpm. | Sabit parametrelerle bağımsız sentetik testin Colab çıktısı. | Aşama 3 Colab sonuçları mevcut; makale için özet tablo henüz hazırlanmamış. | Var (ölçüm); yapılacak (sunum tablosu) |
| 4. Yöntemlerin gerçek EKG kayıtlarındaki performansı ve yayımlanmış bir R-tepesi tespit yöntemiyle ortak veri üzerindeki karşılaştırması henüz belirlenmemiştir. | Gerçek EKG ve yayımlanmış baseline ile karşılaştırma deneyi yapılmadı. | `___` | Yapılacak |

## Kanıt sınırları

- Başlangıç ve bağımsız test deneyleri farklı sentetik kayıt gruplarında yapılmıştır; doğrudan eşleştirilmiş iyileşme karşılaştırması değildir.
- Filtrenin etkisi, aynı 15 kayıttaki filtreli ve filtresiz ölçümlerle değerlendirilmelidir.
- Bulgular yalnızca kullanılan sentetik sinyaller ve kontrollü deney koşulları için geçerlidir.
- Gerçek EKG kayıtlarında başarı veya klinik kullanıma ilişkin iddia bulunmamaktadır.
- Yayımlanmış bir yöntemle ortak veri üzerindeki karşılaştırma henüz yapılmamıştır.

## Eksik kanıt için planlanan deneyler

1. Gerçek, uzman anotasyonlu EKG kayıtlarında D1 ve D2 için HR MAE, duy
