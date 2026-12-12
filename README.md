# İstanbul Airbnb Veri Analizi

İstanbul'daki Airbnb ilanlarının fiyat ve kullanım oranlarını inceleyen, ilçe bazında harita üzerinde gösteren bir **Streamlit** uygulaması.

## Özellikler

- Fiyat verisinde IQR yöntemiyle aykırı değer temizliği
- Doğrusal regresyon ile fiyat tahmini (enflasyon oranı varsayımıyla)
- Kenar çubuğundan ilçe seçimi
- Folium ile ilanların harita üzerinde gösterimi

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `airbnb1.py` | Streamlit uygulaması ve model |
| `listings1.csv` | Ham ilan verisi |
| `temiz_veri2.csv`, `deneme1.csv` | Temizlenmiş veri |

## Çalıştırma

```bash
pip install -r requirements.txt
streamlit run airbnb1.py
```

## Kullanılan teknolojiler

Python, pandas, scikit-learn, Streamlit, Folium
