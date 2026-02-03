# 📊 Müşteri Kayıp (Churn) Analizi ve Tahminlemesi

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Library](https://img.shields.io/badge/Library-Scikit_Learn-orange)

Bu proje, müşteri verilerini analiz ederek, müşterilerin hizmeti bırakma (churn) olasılıklarını tahmin etmeyi ve bu kayıpların nedenlerini veri bilimi teknikleriyle açıklamayı amaçlamaktadır.

## Proje Hakkında

Müşteri kaybı (Churn), işletmelerin en kritik metriklerinden biridir. Bu projede, müşterilerin demografik bilgileri, hesap detayları ve hizmet kullanım verileri incelenerek aşağıdaki sorulara yanıt aranmıştır:
* Hangi müşteri profili ayrılmaya daha meyilli?
* Sözleşme türü ve ödeme yöntemleri churn oranını nasıl etkiliyor?
* Makine öğrenmesi ile bir müşterinin ayrılacağı önceden tahmin edilebilir mi?

## Veri Seti ve Özellikler

Analizde kullanılan veri seti, müşteri davranışlarına dair çeşitli öznitelikler içermektedir.

* **Demografik Veriler:** Cinsiyet, Yaşlılık Durumu, Medeni Hal vb.
* **Hizmet Bilgileri:** Telefon hizmeti, İnternet servisi, Güvenlik paketleri vb.
* **Hesap Bilgileri:**
  * `Tenure`: Müşterinin şirkette kaldığı süre (Ay).
  * `Contract`: Sözleşme tipi (Aylık, 1 Yıllık, 2 Yıllık).
  * `PaymentMethod`: Ödeme yöntemi.
  * `MonthlyCharges`: Aylık fatura tutarı.
  * `Churn`: Hedef değişken (Evet/Hayır).

## Kullanılan Teknolojiler

Proje **Python** dili kullanılarak geliştirilmiştir.

* **Veri Analizi & Manipülasyon:** `Pandas`, `NumPy`
* **Veri Görselleştirme:** `Matplotlib`, `Seaborn`
* **Makine Öğrenmesi:** `Scikit-Learn` (Logistic Regression, Random Forest, Decision Tree vb.)

## Proje Akışı

1.  **Veri Keşfi (EDA):** Veri setinin yapısı incelendi, eksik veriler kontrol edildi ve aykırı değerler analiz edildi.
2.  **Veri Görselleştirme:** Churn oranlarının kategorik ve sayısal değişkenlere göre dağılımı grafiklerle gösterildi.
3.  **Veri Ön İşleme:**
    * Kategorik değişkenler (Dummy Variables / One-Hot Encoding) sayısal verilere dönüştürüldü.
    * Veri seti Eğitim (Train) ve Test setlerine ayrıldı.
    * Özellik ölçeklendirme (Feature Scaling) uygulandı.
4.  **Modelleme:** Farklı sınıflandırma algoritmaları kurularak müşterilerin churn durumu tahmin edildi.
5.  **Model Değerlendirme:** Modeller `Accuracy`, `Precision`, `Recall` ve `F1-Score` metriklerine göre karşılaştırıldı.

## Kurulum ve Kullanım

Projeyi yerel bilgisayarınızda çalıştırmak için:

1.  Repoyu klonlayın:
    ```bash
    git clone [https://github.com/Sudeguslu/Data-Analys-Churn.git](https://github.com/Sudeguslu/Data-Analys-Churn.git)
    ```
2.  Proje dizinine gidin:
    ```bash
    cd Data-Analys-Churn
    ```
3.  Gerekli kütüphanelerin yüklü olduğundan emin olun (Örnek):
    ```bash
    pip install pandas numpy seaborn matplotlib scikit-learn
    ```
4.  Jupyter Notebook dosyasını (`.ipynb`) çalıştırarak analizi inceleyebilirsiniz.

## Sonuçlar

Yapılan analizler sonucunda, sözleşme süresi kısa olan ve elektronik çek ile ödeme yapan müşterilerin churn oranının daha yüksek olduğu gözlemlenmiştir. Eğitilen modeller arasında en yüksek doğruluk oranına sahip model seçilerek tahminleme yapılmıştır.

---
**Yazar:** [Sude Güçlü](https://github.com/Sudeguslu)
