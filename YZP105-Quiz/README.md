# YZP105-Quiz: Üniversite E-Posta Spam Tespit Sistemi Analizi

Bu depo, bir üniversite bünyesinde istenmeyen e-postaları (spam) tespit etmek amacıyla kullanılan yapay zekâ tabanlı sınıflandırma sisteminin kavramsal analizini, olasılık hesaplamalarını, karar kurallarını ve üretken yapay zekâ prompt deneylerini içermektedir.

**Hazırlayan:** Ömer Emir Yılmaz  
**Ders:** Yapay Zekaya Giriş  

---

## Depo Yapısı

* `README.md`: Problem senaryosu, sistemin amacı, girdi/çıktıları ve hatalı karar durumları.
* `hesaplamalar.md`: 200 e-postalık veri seti üzerinden adım adım olasılık hesaplamaları.
* `karar_kurallari.md`: Spam skorlarına göre belirlenen karar eşikleri, e-postalara uygulanması ve gerekçeleri.
* `prompt_deneyleri.md`: Temel ve iyileştirilmiş prompt tasarımı, 3 kurgusal e-posta testi ve karşılaştırma.
* `sonuc.md`: Yapay zekâ sistemlerinin sınırları, güven skorları ve insan kontrolü üzerine değerlendirmeler.

---

## 1. Sistemin Amacı

Bu yapay zekâ sisteminin temel amacı, üniversitedeki öğrencilerin, akademisyenlerin ve idari personelin e-posta kutularını istenmeyen reklamlardan, dolandırıcılık (oltalama / phishing) girişimlerinden ve zararlı içeriklerden otomatik olarak korumaktır. Sistem bunu yaparken akademik ve idari iletişimin kesintiye uğramamasını, önemli duyuruların (sınav tarihleri, ders notları, burs bildirimleri vb.) güvenle gelen kutusuna ulaşmasını hedefler.

---

## 2. Sistemin Girdileri ve Çıktıları

### Girdiler (Inputs)
Sistemin bir e-postayı değerlendirirken kullandığı temel veriler şunlardır:
* **E-posta İçeriği:** Konu başlığı (subject), gövde metni, kullanılan anahtar kelimeler, dil ve aciliyet/baskı içeren ifadeler.
* **Gönderici Bilgileri:** Gönderici e-posta adresi, alan adı (örneğin `.edu.tr` uzantılı kurumsal adres olup olmaması), gönderici IP itibarı ve kimlik doğrulama kayıtları (SPF, DKIM, DMARC).
* **Bağlantılar ve Ekler:** E-posta içerisindeki yönlendirme linkleri (URL yapısı, kısaltılmış veya şüpheli alan adları) ve eklenen dosya türleri (`.exe`, `.zip`, makro içeren belgeler vb.).
* **Üst Bilgi ve Gönderim Davranışı:** Aynı e-postanın kısa sürede çok sayıda alıcıya gönderilip gönderilmediği ve gönderim zamanı bilgileri.

### Çıktılar (Outputs)
Sistemin değerlendirme sonucunda ürettiği çıktılar şunlardır:
* **Spam Olasılık / Güven Skoru:** E-postanın spam olma ihtimalini gösteren sayısal değer (örneğin `%0` – `%100` arası).
* **Sınıflandırma Etiketi:** E-postaya atanan kategori (`Spam` veya `Normal`).
* **Sistem Eylemi:** Belirlenen eşik değerlerine göre uygulanan yönlendirme kararı (*Doğrudan spam klasörüne gönder*, *İnsan kontrolüne yönlendir* veya *Gelen kutusunda bırak*).

---

## 3. Sistemin Hatalı Karar Verdiği Durumlar

Sistemin 200 e-posta üzerindeki test sonuçları incelendiğinde iki temel hata türü ortaya çıkmaktadır:

| Hata Türü | Teknik Karşılığı | Örnek Sayısı | Açıklama ve Üniversite Ortamındaki Etkisi |
| :--- | :--- | :---: | :--- |
| **Normal e-postanın spam işaretlenmesi** | Yanlış Pozitif (False Positive - FP) | **16** | Gerçekte zararsız ve önemli bir e-postanın spam klasörüne düşmesidir. Öğrencilerin sınav, ödev, staj veya burs duyurularını kaçırmasına yol açabileceği için **en kritik hata türüdür**. |
| **Gerçek spam e-postanın kaçırılması** | Yanlış Negatif (False Negative - FN) | **10** | Gerçekte spam veya oltalama içeren bir e-postanın tespit edilemeyip gelen kutusuna ulaşmasıdır. Kullanıcıların şifre çaldırma, dolandırıcılık veya zararlı yazılım riskine maruz kalmasına neden olur. |

### Hatalı Kararların Başlıca Sebepleri
* **Normal e-postalarda spam benzeri dil kullanımı:** Öğrenci kulüplerinin toplu duyuruları veya dış kurumlardan gelen burs/etkinlik reklamları, büyük harf ve "son gün", "ücretsiz" gibi ifadeler içerdiğinde sistem tarafından yanlışlıkla spam olarak etiketlenebilir.
* **Gelişmiş oltalama (phishing) teknikleri:** Saldırganların üniversite bilgi işlem birimini taklit eden, düzgün Türkçe kullanan ve kurumsal görünümlü e-postalar hazırlaması sistemin bu mesajları normal sanmasına yol açabilir.

