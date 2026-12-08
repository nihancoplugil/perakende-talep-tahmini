# Perakende Mağazalarda Ertesi Gün Talep Tahmini

Bireysel bitirme projesi. Mağaza, yarın satacağı ürünü bugünden sipariş etmektedir. Bu nedenle
projede, bugün elde olan bilgilerle yarının talebi (`Talep_Yarin`) tahmin edilmiş, ardından tahminin
stok planlamasına etkisi simüle edilmiştir.

**Araçlar:** Python (pandas, NumPy, scikit-learn, LightGBM, matplotlib) · Google Colab · Looker Studio

---

## Öne çıkan sonuçlar

| Ölçüt | Değer | Dönem |
|-------|------:|-------|
| Nihai model (LightGBM) hatası, WAPE | %25,6 | Test |
| Son 7 gün ortalaması hatası, WAPE | %31,5 | Test |
| Haftalık toplamda sapma | %1,6 | Test |
| Ortalama stok değişimi (stok simülasyonu) | −%52 | Test |
| Kaçan ciro (stok simülasyonu) | 5,1 M → 1,9 M (−%64) | Test |
| Stok yetmeyen gün oranı (stok simülasyonu) | %13,3 → %10,1 | Test |

---

## Veri

Mağaza–ürün bazında günlük kayıtlar: 76.000 satır, 2022-01-01 – 2024-01-30, 5 mağaza, 20 ürün.
Veri seti Kaggle'dan alınmış yapay (sentetik) bir perakende veri setidir.

Sütunlar: Date, Store ID, Product ID, Category, Region, Inventory Level, Units Sold, Units Ordered,
Price, Discount, Weather Condition, Promotion, Competitor Pricing, Seasonality, Epidemic, Demand.

Kaynak: [Retail Store Inventory and Demand Forecasting (Kaggle, atomicd)](https://www.kaggle.com/datasets/atomicd/retail-store-inventory-and-demand-forecasting).
Lisans: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Veri dosyası depoya eklenmemiştir; yukarıdaki bağlantıdan indirilebilir. Ayrıntılar için: [data/README.md](data/README.md).

---

## Yöntem

### Zamana göre bölme

Veri rastgele değil, zamana göre bölünmüştür:

| Küme | Dönem (tahmin edilen gün) |
|------|-------|
| Eğitim | 2023-05-31 ve öncesi |
| Doğrulama | 2023-06-01 – 2023-08-30 |
| Test | 2023-09-01 – 2024-01-30 |

Model ayarları yalnızca doğrulama döneminde seçilmiştir. Test seti en sonda bir kez kullanılmıştır.

![Test dönemi: haftalık toplam talep, gerçek ve tahmin](images/haftalik_toplam_talep_test.png)

Test döneminde haftalık toplam talepte model tahmini ile gerçek değer arasındaki ortalama sapma %1,6'dır.

### Kullanılmayan değişkenler

- **Yarının `Price` ve `Competitor Pricing` değerleri:** Tahmin anında kesin olarak bilinmemektedir.
- **`Units Sold` ve `Units Ordered`:** Talebi tekrar eden bilgiler içermektedir.

### Modeller

Modeller üç aşamada geliştirilmiştir: Temel → Kampanya → Nihai (LightGBM).

Doğrulama döneminde karşılaştırılan modeller (hata ölçütü: WAPE):

| Model | Doğrulama WAPE |
|-------|---------------:|
| LightGBM | %25,0 |
| Random Forest | %25,3 |
| Doğrusal regresyon (Ridge) | %25,9 |
| Karar ağacı (sınırlı) | %26,0 |
| Karar ağacı (sınırsız) | %36,2 |

Karşılaştırma için son 7 gün ortalaması da temel yöntem olarak kullanılmıştır.

**WAPE** (ağırlıklı mutlak yüzde hata) = Σ |gerçek − tahmin| / Σ gerçek.

Seçilen LightGBM ayarı: 220 ağaç (erken durdurma ile), `num_leaves=15`, `min_child_samples=200`,
`learning_rate=0.05`, `subsample=0.8`, `colsample_bytree=0.8`.

### R² değerleri

| Model | Doğrulama R² | Test R² |
|-------|-------------:|--------:|
| Nihai model (LightGBM) | 0,409 | 0,434 |
| Fiyatlı model | 0,979 | – |

Fiyatlı model doğrulama döneminde çok daha yüksek R² vermiştir. Ancak bu model yarının fiyatını
kullandığı ve bu bilgi tahmin anında kesin olarak bilinmediği için ana model olarak seçilmemiştir.
Veride fiyat ile talep aynı gün birlikte hareket etmektedir:

![Örnek üründe fiyat ve talep](images/fiyat_ve_talep_ornek.png)

---

## Stok simülasyonu

Tahminin stok planlamasına etkisi şu kuralla simüle edilmiştir:

**stok = tahmin × 1,40**

**Mevcut durum:** veri setindeki ertesi günün stok seviyesi (`Inventory Level`).

%40'lık pay, doğrulama döneminde, stok yetmeyen gün oranını mevcut durumun üzerine çıkarmayan en
küçük pay olarak seçilmiştir.

Test dönemi sonuçları:

| Ölçüt | Mevcut durum | Tahmine dayalı stok | Değişim |
|-------|-------------:|--------------------:|--------:|
| Ortalama stok (adet) | 293,5 | 141,7 | −%52 |
| Kaçan ciro | 5,1 M | 1,9 M | −%64 |
| Stok yetmeyen gün oranı | %13,3 | %10,1 | −3,2 puan |

---

## Sınırlılıklar

- Veri sentetiktir. Gerçek bir mağazada sonuçlar farklı olabilir.
- Yarının havasının tam doğru bilindiği varsayılmıştır. Bu bilgi olmadan test hatası (WAPE) %27,4'tür.
- Yarının kampanya planının bilindiği varsayılmıştır. Bu bilgi olmadan test hatası (WAPE) %29,5'tir.
- Model seçiminde salgın günü yoktur. Salgınlı günlerin oranı: eğitim %24, doğrulama %0, test %20.
- Tek bir test dönemi kullanılmıştır. Farklı dönemlerde sonuç değişebilir.
- Stok simülasyonu tedarik süresini ve sipariş maliyetini içermemektedir.
- Nihai modelin test R² değeri 0,434'tür. Tek günlük tahminler kabadır; haftalık toplamda hatalar
  büyük ölçüde birbirini götürmektedir.

### Sonraki adımlar

- Farklı dönemlerle tekrar test
- Gerçek hava tahminiyle deneme
- Tahmine güven aralığı eklenmesi
- Gerçek bir mağazada deneme

---

## Sunum

Proje sunumu (21 sayfa): [reports/Bitirme_Projesi_Sunumu.pdf](reports/Bitirme_Projesi_Sunumu.pdf)

---

## Looker Studio panosu

4 sayfalık pano: [BAĞLANTI EKLENECEK]

---

## Depo yapısı

```
perakende-talep-tahmini/
├── notebooks/   Talep_Tahmini.ipynb (tüm analiz ve modelleme)
├── data/        veri bu depoda yok; indirme bilgisi data/README.md içinde
├── reports/     sunum (PDF)
├── images/      README'de kullanılan grafikler
├── requirements.txt
└── README.md
```

## Nasıl çalıştırılır

**Google Colab ile:**

1. `notebooks/Talep_Tahmini.ipynb` dosyasını Colab'da açın.
2. `sales_data.csv` dosyasını Kaggle'dan indirip Colab'a yükleyin.
3. Hücreleri sırayla çalıştırın.

**Kendi bilgisayarınızda:**

```bash
pip install -r requirements.txt
```

`sales_data.csv` dosyasını `data/` klasörüne koyun. Notebook'taki "0.2 Veriyi okuma" hücresinde dosya
yolunu `"../data/sales_data.csv"` olarak değiştirip notebook'u Jupyter ile çalıştırın.

Not: Looker Studio panosu için tabloları Google E-Tablo'ya aktaran adım, kişisel Google hesabı
gerektirdiği için bu sürümden çıkarılmıştır.
