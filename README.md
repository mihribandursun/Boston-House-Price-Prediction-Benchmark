# Boston Housing Price Prediction 🏠

Bu proje, ünlü **Boston Housing** veri setini kullanarak ev fiyatlarını tahmin etmek amacıyla geliştirilmiştir. Proje kapsamında üç farklı makine öğrenmesi algoritması (Linear Regression, SVR ve Decision Tree) karşılaştırmalı olarak analiz edilmiş ve hiperparametre optimizasyonu ile modellerin performansı artırılmıştır.

## 📊 Proje Özeti ve İş Akışı

Proje boyunca izlenen adımlar şunlardır:
1.  **Keşifsel Veri Analizi (EDA):** Veri setindeki değişkenlerin birbirleriyle olan ilişkileri (Korelasyon matrisi) ve dağılımları incelenmiştir. Özellikle `RM` (Oda Sayısı) ve `LSTAT` (Düşük Gelirli Nüfus Oranı) değişkenlerinin hedef değişken `MEDV` (Ev Fiyatı) üzerindeki güçlü etkileri gözlemlenmiştir.
2.  **Veri Ön İşleme (Preprocessing):** * Veri seti %75 Eğitim ve %25 Test olarak bölünmüştür.
    * **StandardScaler** kullanılarak veriler ölçeklendirilmiştir (SVR ve Linear Regression modelleri için kritik bir adım).
3.  **Modelleme ve Hiperparametre Optimizasyonu:**
    * Modeller önce varsayılan (default) parametrelerle eğitilmiştir.
    * **GridSearchCV** kullanılarak SVR ve Decision Tree modelleri için en iyi parametreler aranmıştır.

## 📈 Model Performans Karşılaştırması

Yapılan deneyler sonucunda elde edilen en iyi R2 skorları aşağıdadır:

| Model | R2 Score | Notlar |
| :--- | :--- | :--- |
| **SVR (Tuned)** | **0.8131** | **En İyi Performans!** GridSearchCV (C: 10, epsilon: 0.01) |
| **Decision Tree (Tuned)** | **0.7468** | `max_depth` ve `min_samples_leaf` optimizasyonu ile geliştirildi. |
| **Decision Tree (Default)** | 0.7290 | Budama yapılmadığı için overfitting eğilimi gösterdi. |
| **Linear Regression** | 0.6850 | Verideki karmaşık (non-linear) ilişkileri yakalamakta sınırlı kaldı. |

## 🛠 Kullanılan Teknolojiler

* **Python 3.x**
* **Pandas & NumPy:** Veri manipülasyonu.
* **Matplotlib & Seaborn:** Veri görselleştirme.
* **Scikit-Learn:** Makine öğrenmesi modelleri, ölçeklendirme ve model seçimi.

## 🔍 Sonuçların Analizi

* **Neden SVR kazandı?** Boston veri setindeki özellikler ile fiyatlar arasındaki ilişki tam olarak doğrusal değildir. SVR, **RBF Kernel** kullanarak bu karmaşık ve eğrisel yapıları diğer modellerden daha iyi modellemiştir.
* **Hiperparametre Etkisi:** SVR modeli varsayılan ayarlarda %65 başarı gösterirken, `GridSearchCV` ile parametrelerin optimize edilmesi başarıyı **%81** seviyesine çıkarmıştır. 
* **Decision Tree:** Ağaç tabanlı modeller yüksek varyanslı olma eğilimindedir. Yapılan kısıtlamalarla modelin genellenebilirliği artırılmış olsa da, bu veri setinde SVR'ın esnekliğine ulaşamamıştır.

