# PM2.5 Tahmin Modeli - Transformer + LSTM

Bu proje, İstanbul PM2.5 hava kalitesi verilerini kullanarak gelecekteki PM2.5 değerlerini tahmin etmek için **Transformer + LSTM** tabanlı bir zaman serisi modelini içermektedir.

## İçerik
- Veri: [UCI Machine Learning Repository - PRSA Data](https://archive.ics.uci.edu/ml/datasets/Beijing+PM2.5+Data)
- Özellikler: PM2.5, PM10, CO, NO2, SO2, O3, sıcaklık, basınç, rüzgar hızı, yön
- Model: TransformerEncoder + LSTM + Linear Regression
- Değerlendirme metrikleri: RMSE, MAE, MAPE

## Kurulum
```bash
git clone <repo-url>
cd <repo-folder>
pip install -r requirements.txt
```

## Kullanım
```bash
python main.py
```

## Sonuçlar
Test setinde elde edilen performans (mevcut model):

- RMSE: 67.48 µg/m³

- MAE : 42.97 µg/m³

- MAPE: 78.3 %

## İyileştirme Planı
Mevcut modelin sınırlılıkları ve geliştirme yolları:

1. Veri ön işleme ve outlier temizliği: Ani PM2.5 sıçramaları ve eksik değerler performansı düşürüyor.

2. Ek özellikler:

- Lag features (1h, 3h, 6h önceki değerler)

- Rolling mean/std (hareketli ortalama ve standart sapma)

- Mevsimsel bilgiler (ay, saat, hafta sonu)

3. Model parametre optimizasyonu:

- Transformer: d_model, nhead, num_layers ayarları

- LSTM: hidden_size, num_layers

- Eğitim: SEQ_LEN, BATCH_SIZE, learning_rate, EPOCHS

4. Çok adımlı tahmin: t+1 yerine t+1…t+K adımlarını tahmin edebilmek

5. Daha iyi değerlendirme metrikleri: MAPE yerine SMAPE ve MAE ile performans ölçümü

## Görselleştirme
- Kod içinde test seti tahminleri ile gerçek değerler grafiği çizilmektedir.
