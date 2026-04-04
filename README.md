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
> ```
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
