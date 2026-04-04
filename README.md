# VakıfBank Sentiment Analysis

> **VakıfBank Stajı** | NLP · Doğal Dil İşleme · Duygu Analizi
>
> Türkçe bankacılık yorumları (Google Play, Twitter/X, VakıfBank müşteri verileri) üzerinde gerçekleştirilen kapsamlı bir **sentiment analizi** projesidir. Proje, VakıfBank stajı kapsamında geliştirilmiştir.
>
> ---
>
> ## Proje Hakkında
>
> Bu çalışmada, Türkçe bankacılık sektörüne ait kullanıcı yorumları toplanarak ön işleme tabi tutulmuş ve farklı makine öğrenmesi / derin öğrenme modelleriyle sınıflandırılmıştır. Yorumlar **olumlu**, **olumsuz** ve **nötr** olmak üzere üç sınıfa ayrılmıştır.
>
> ## Veri Kaynakları
>
> - Google Play Store yorumları
> - - Twitter / X paylaşımları
>   - - VakıfBank müşteri geri bildirimleri
>    
>     - ## Kullanılan Teknolojiler
>    
>     - | Kategori | Teknolojiler |
>     - |---|---|
>     - | Dil | Python |
> | Modeller | BERTurk, Logistic Regression |
> | Kütüphaneler | HuggingFace Transformers, scikit-learn, pandas, numpy |
> | Ortam | Google Colab |
>
> ## Proje Yapısı
>
> ```# VakıfBank: Kullanıcı Yorumlarından Sentiment Analizi ile Problemlerin Tespiti
>
> > **VakıfBank AR-GE ve İnovasyon | Eylül 2025**
> > NLP · Duygu Analizi · Makine Öğrenmesi · BERT
>
> VakıfBank kullanıcılarının Twitter/X ve Google Play üzerinden paylaştığı geri bildirimleri toplayıp BERT tabanlı sentiment analizi ile **pozitif**, **negatif** ve **nötr** olarak sınıflandıran ve şikayet/memnuniyet konularını kategorize eden bir NLP projesidir.
>
> ---
>
> ## Proje Kapsamı ve Amacı
>
> Bu projenin amacı; VakıfBank kullanıcılarının farklı platformlarda paylaştığı geri bildirimleri toplayıp temizleyerek BERT tabanlı sentiment analizi ile sınıflandırmak, yorumları ana ve alt kategorilere ayırarak şikayet ve memnuniyet konularını detaylı biçimde ortaya koymak ve görselleştirilmiş çıktılarla yöneticilere **veri destekli karar alma** imkânı sağlamaktır.
>
> ### Tespit Edilen Problemler
>
> | # | Problem | Açıklama |
> |---|---|---|
> | 1 | Verilerin Dağınık Yapısı | Kullanıcı yorumları farklı platformlara dağılmış, bütüncül analiz yapılamamaktadır |
> | 2 | Veri Erişiminin Karmaşıklığı | Farklı kaynaklardaki verilerin toplanması güçtür |
> | 3 | Karmaşık Dil Kullanımı | Argo, emoji, kısaltma ve hatalı yazım analizi zorlaştırmaktadır |
> | 4 | Şikayetlerin Geç Fark Edilmesi | Problemler geç tespit edildiği için müşteri memnuniyeti olumsuz etkilenmektedir |
>
> ---
>
> ## Proje Hedefleri
>
> - Farklı kaynaklardaki verileri tek noktada toplayıp bütüncül analiz yapılabilir hale getirmek
> - NLP teknikleriyle karmaşık, argo ve hatalı yazılmış yorumları anlamlandırmak
> - BERT tabanlı duygu analizi kullanarak kullanıcı yorumlarını doğru biçimde sınıflandırmak
> - Kategorize edilmiş içgörüler üreterek müşteri memnuniyetini artırmaya yönelik aksiyonları desteklemek
>
> ---
>
> ## Proje Süreci
>
> | Hafta | Aşama |
> |---|---|
> | 1. Hafta | Twitter & Google Play'den veri toplama |
> | 2. Hafta | Veri setinin analize hazır hale getirilmesi (ön işleme, vektörleştirme) |
> | 3. Hafta | BERT tabanlı duygu analizi, kategorizasyon, bulguların değerlendirilmesi ve raporlanması |
>
> ---
>
> ## Yol Haritası
>
> **1. Dataset Oluşturma** — Twitter ve Google Play'den yorumların VakıfBank filtresiyle otomatik çekilmesi
> **2. Veri Ön İşleme** — Emojiler, URL'ler, gereksiz noktalama işaretleri kaldırıldı; Türkçe yorumlar seçildi; veri dengelendi
> **3. Modelleme ve Analiz** — BERT tabanlı sentiment analizi ile yorumlar Pozitif / Negatif / Nötr olarak sınıflandırıldı; yorumlar kategori bazlı ayrıldı
> **4. Çıktı ve Öngörü** — En sık yaşanan problemler görselleştirildi, birimlere raporlandı ve aksiyon alındı
>
> ---
>
> ## Kullanılan Teknolojiler ve Modeller
>
> | Kategori | Detay |
> |---|---|
> | Dil | Python |
> | NLP Modelleri | BERT (Türkçe), SVM, Logistic Regression, Naive Bayes |
> | Kütüphaneler | HuggingFace Transformers, scikit-learn, pandas, numpy |
> | Ortam | Google Colab |
> | Görselleştirme | Matplotlib, Seaborn |
>
> ### Model Karşılaştırması
>
> Proje kapsamında **SVM**, **Naive Bayes** ve **Logistic Regression** modelleri karşılaştırılmıştır. Performans metrikleri açısından **SVM küçük sınıflarda öne çıkmış** ve en iyi sonucu vermiştir.
>
> ---
>
> ## Veri Kaynakları
>
> - Twitter / X — VakıfBank ile ilgili kullanıcı paylaşımları
> - Google Play Store — Uygulama yorumları
> - VakıfBank müşteri geri bildirimleri
> - Eksik verileri tamamlamak için mevcut yorumlardan **sentetik veri** üretildi
>
> ---
>
> ## Sonuç ve Bulgular
>
> - Yorumlar olumlu / olumsuz / nötr olarak başarıyla sınıflandırıldı
> - Bankacılık işlemlerinde yoğun şikayet konuları çıkarıldı
> - Müşteri deneyimini olumsuz etkileyen noktalar belirlendi
> - Proje çıktıları görselleştirilerek karar destek sürecine aktarıldı
>
> ---
>
> ## Gelecek İyileştirme Alanları
>
> - **Veri Zenginleştirme:** Ekşi Sözlük, Şikayetvar, AppStore gibi kaynakların eklenmesi
> - **Model Optimizasyonu:** RoBERTa, DistilBERT gibi modellerle performans artırımı
> - **Gerçek Zamanlı İzleme:** Grafana veya Kibana ile canlı dashboard'lar
> - **MLOps Entegrasyonu:** Ölçeklenebilir pipeline ile kurumsal sistemlere entegrasyon
> - **Chatbot Entegrasyonu:** Şikayet tespit edildiğinde müşteriye anında dönüş
>
> ---
>
> ## İletişim
>
> **Özge Günay**
> [LinkedIn](https://www.linkedin.com/in/ozgegunayy) · ozgegunay64@gmail.com
>
> *Bu proje VakıfBank AR-GE ve İnovasyon birimi stajı kapsamında Eylül 2025'te hazırlanmıştır.*
> vakifbank-sentiment-analysis/
> ├── genel_bankacılık_sentiment_analizi/   # Ana analiz notebook'ları
> ├── vakifbank_all_dataset/                # VakıfBank verisi
> ├── twitter_dataset/                      # Twitter verisi
> ├── google_play_dataset/                  # Google Play verisi
> └── corrected_data/                       # Temizlenmiş veri
> ```
>
> ## Sonuçlar
>
> Farklı veri kaynakları ve modeller karşılaştırılarak en iyi performans gösteren model belirlenmiş; sonuçlar raporlanmıştır.
>
> ---
>
> *Bu proje VakıfBank stajı kapsamında hazırlanmıştır.*
