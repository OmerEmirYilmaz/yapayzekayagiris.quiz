#  Olasılık Hesaplamaları

Bu dosyada, üniversite spam tespit sisteminin 200 e-posta üzerinde elde ettiği test sonuçları kullanılarak istenen dört olasılık değeri işlem basamaklarıyla birlikte hesaplanmıştır.

---

##  Verilen Veri Tablosu

| E-posta Türü | Spam Olarak İşaretlenen | Spam Olarak İşaretlenmeyen | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçek Spam** | 30 *(Doğru Pozitif - TP)* | 10 *(Yanlış Negatif - FN)* | **40** |
| **Normal E-posta** | 16 *(Yanlış Pozitif - FP)* | 144 *(Doğru Negatif - TN)* | **160** |
| **Toplam** | **46** | **154** | **200** |

---

## 1. Rastgele Seçilen Bir E-postanın Spam Olma Olasılığı

Tüm veri seti (200 e-posta) içerisinden rastgele seçilen bir e-postanın gerçekte spam olma olasılığı hesaplanır.

* **İstenen Durum Sayısı (Toplam Gerçek Spam):** 40
* **Tüm Olası Durumlar (Toplam E-posta):** 200

**İşlem Basamakları:**

$$P(\text{Gerçek Spam}) = \frac{\text{Toplam Gerçek Spam Sayısı}}{\text{Toplam E-posta Sayısı}}$$

$$P(\text{Gerçek Spam}) = \frac{40}{200} = \frac{4}{20} = \frac{1}{5} = 0{,}20 = \%20$$

**Sonuç ve Yorum:** Rastgele seçilen bir e-postanın gerçekte spam olma olasılığı **%20**'dir (yani her 5 e-postadan 1'i gerçek spamdir).

---

## 2. Gerçek Bir Spam E-postanın Sistem Tarafından Spam Olarak İşaretlenme Olasılığı

Bu hesaplama bir koşullu olasılıktır ve makine öğrenmesinde **Duyarlılık (Recall)** metriğine karşılık gelir. Sadece **gerçek spam** olan e-postalar (40 adet) üzerinden hesaplama yapılır.

* **İstenen Durum Sayısı (Gerçek Spam olup Spam İşaretlenen):** 30
* **Koşul Kümesi (Toplam Gerçek Spam):** 40

**İşlem Basamakları:**

$$P(\text{Spam İşaretlenen} \mid \text{Gerçek Spam}) = \frac{\text{Gerçek Spam ve Spam İşaretlenen}}{\text{Toplam Gerçek Spam}}$$

$$P(\text{Spam İşaretlenen} \mid \text{Gerçek Spam}) = \frac{30}{40} = \frac{3}{4} = 0{,}75 = \%75$$

**Sonuç ve Yorum:** Sistem, gelen gerçek spam e-postaların **%75**'ini doğru şekilde yakalayabilmekte; geri kalan **%25**'ini (10 e-postayı) ise gözden kaçırmaktadır.

---

## 3. Normal Bir E-postanın Yanlışlıkla Spam Olarak İşaretlenme Olasılığı

Bu hesaplama, **Yanlış Pozitif Oranı (False Positive Rate - FPR)** olarak bilinir. Sadece **normal e-postalar** (160 adet) üzerinden hesaplama yapılır.

* **İstenen Durum Sayısı (Normal olup Spam İşaretlenen):** 16
* **Koşul Kümesi (Toplam Normal E-posta):** 160

**İşlem Basamakları:**

$$P(\text{Spam İşaretlenen} \mid \text{Normal E-posta}) = \frac{\text{Normal Olup Spam İşaretlenen}}{\text{Toplam Normal E-posta}}$$

$$P(\text{Spam İşaretlenen} \mid \text{Normal E-posta}) = \frac{16}{160} = \frac{1}{10} = 0{,}10 = \%10$$

**Sonuç ve Yorum:** Normal e-postaların **%10**'u hatalı şekilde spam klasörüne düşmektedir. Her 10 normal e-postadan 1'inin kaybolma riski taşıması, bir üniversite e-posta sistemi için oldukça yüksek bir hata oranıdır.

---

## 4. Spam Olarak İşaretlenen Bir E-postanın Gerçekten Spam Olma Olasılığı

Bu hesaplama makine öğrenmesinde **Kesinlik (Precision)** metriğine karşılık gelir. Sadece sistem tarafından **spam olarak işaretlenen** e-postalar (46 adet) üzerinden hesaplama yapılır.

* **İstenen Durum Sayısı (Spam İşaretlenen ve Gerçekten Spam Olan):** 30
* **Koşul Kümesi (Toplam Spam İşaretlenen):** 46

**İşlem Basamakları:**

$$P(\text{Gerçek Spam} \mid \text{Spam İşaretlenen}) = \frac{\text{Gerçek Spam ve Spam İşaretlenen}}{\text{Toplam Spam İşaretlenen}}$$

$$P(\text{Gerçek Spam} \mid \text{Spam İşaretlenen}) = \frac{30}{46} = \frac{15}{23} \approx 0{,}6522 = \%65{,}22$$

**Sonuç ve Yorum:** Sistem bir e-postayı spam olarak işaretlediğinde, bu kararın gerçekten doğru çıkma olasılığı yaklaşık **%65,22**'dir. Geriye kalan yaklaşık **%34,78**'lik kısım yanlış alarmdan oluşmaktadır.

---

## Hesaplamaların Özet Tablosu

| Hesaplanan Olasılık | Formül / Kesir | Ondalık | Yüzde |
| :--- | :---: | :---: | :---: |
| Rastgele e-postanın spam olması | 40 / 200 | 0,20 | **%20** |
| Gerçek spamın yakalanması (Recall) | 30 / 40 | 0,75 | **%75** |
| Normal e-postanın yanlış işaretlenmesi (FPR) | 16 / 160 | 0,10 | **%10** |
| Spam işaretlenenin gerçek spam olması (Precision) | 30 / 46 | 0,6522 | **%65,22** |
