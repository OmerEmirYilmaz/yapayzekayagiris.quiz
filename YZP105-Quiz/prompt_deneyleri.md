#  Üretken Yapay Zekâ Prompt Deneyleri

Bu bölümde, bir üretken yapay zekâ aracının spam tespit performansının prompt (istem) kalitesine göre nasıl değiştiğini gözlemlemek amacıyla iki farklı prompt hazırlanmış ve tamamen kurgusal üç e-posta örneği üzerinde test edilmiştir.

> **Gizlilik Notu:** Deneylerde kullanılan tüm e-posta içerikleri, isimler, adresler ve bağlantılar tamamen kurgusaldır; hiçbir gerçek kişisel veya kurumsal veri kullanılmamıştır.

---

##  1. Hazırlanan Promptlar

### Temel Prompt (Basit)
> Aşağıdaki e-posta spam mı değil mi söyle: [E-posta metni]

### İyileştirilmiş Prompt (Rol, Bağlam, Kriter ve Format Tanımlı)
> Bir üniversitenin bilgi işlem güvenlik analisti gibi davran. Aşağıdaki e-postayı bir üniversite e-posta sistemi bağlamında değerlendir. Değerlendirme yaparken şu kriterleri dikkate al: gönderici alan adı tutarlılığı, aciliyet/baskı dili, şüpheli bağlantı (URL) varlığı, kişisel bilgi/şifre talebi ve akademik bağlama uygunluk.
>
> Yanıtını mutlaka şu yapıda ver:
> 1. **Karar:** (Spam / Şüpheli - İnsan Kontrolü / Normal)
> 2. **Tahmini Spam Skoru:** (%0 - %100 arası)
> 3. **Gerekçe:** (Kısa maddeler hâlinde en fazla 3 neden)
> 4. **Önerilen Eylem:** (Doğrudan spam klasörü / İnsan kontrolüne yönlendir / Gelen kutusunda bırak)

---

##  2. Kurgusal Test E-postaları

### E-posta 1 (Açık Oltalama / Spam)
> **Gönderici:** `destek@uni-hesap-dogrulama-tr.xyz`  
> **Konu:** ACİL!! Öğrenci E-posta Hesabınız 2 Saat İçinde Silinecektir!  
> **İçerik:** Sayın Kullanıcı, üniversite sunucu güncellemesi nedeniyle hesabınız askıya alınacaktır. Ders kayıtlarınızın silinmemesi için hemen `http://uni-giris-onayla.xyz/login` adresine tıklayıp öğrenci numaranızı ve e-posta şifrenizi doğrulayın!

### E-posta 2 (Normal Akademik E-posta)
> **Gönderici:** `a.demir@ornekuni.edu.tr`  
> **Konu:** YZP105 Haftalık Ofis Saatleri ve Ders Notları  
> **İçerik:** Merhaba arkadaşlar, 6. hafta ders slaytlarını ders sistemine yükledim. Ödevle ilgili sorusu olanlar bu hafta perşembe günü 14.00–16.00 saatleri arasında B-204 numaralı ofisime uğrayabilirler. İyi çalışmalar, Dr. Öğr. Üyesi A. Demir.

### E-posta 3 (Gri Bölge / Şüpheli Dış Duyuru)
> **Gönderici:** `kariyer@teknoloji-akademi-duyuru.com`  
> **Konu:** Son 24 Saat! Üniversite Öğrencilerine Özel Ücretsiz Yapay Zekâ Sertifika ve %100 Burs Fırsatı!  
> **İçerik:** Geleceğin mesleklerine hazırlanmak için kaçırılmayacak fırsat! Üniversite öğrencilerine özel online yapay zekâ eğitim kampı için kontenjan dolmadan hemen başvurun. Kayıt olmak için ad-soyad, üniversite ve telefon bilgilerinizi aşağıdaki formdan iletin: `https://bit.ly/yz-burs-kayit-ornek`

---

##  3. Deney Sonuçları

### E-posta 1 Üzerindeki Sonuçlar

* **Temel Prompt Yanıtı:**
  > Evet, bu e-posta spam ve oltalama (phishing) girişimidir. Şifre istiyor ve aciliyet yaratıyor.

* **İyileştirilmiş Prompt Yanıtı:**
  > 1. **Karar:** Spam
  > 2. **Tahmini Spam Skoru:** %98
  > 3. **Gerekçe:**
  >    * Gönderici adresi kurumsal `.edu.tr` uzantısına sahip değil ve şüpheli `.xyz` alan adı kullanıyor.
  >    * "2 saat içinde silinecektir" şeklinde panik ve aciliyet baskısı kurulmuş.
  >    * Doğrudan öğrenci numarası ve şifre talep eden harici bir bağlantı içeriyor.
  > 4. **Önerilen Eylem:** Doğrudan spam klasörüne gönder.

---

### E-posta 2 Üzerindeki Sonuçlar

* **Temel Prompt Yanıtı:**
  > Hayır, bu e-posta spam değildir. Bir hocanın öğrencilere gönderdiği normal bir ders bilgilendirmesidir.

* **İyileştirilmiş Prompt Yanıtı:**
  > 1. **Karar:** Normal
  > 2. **Tahmini Spam Skoru:** %5
  > 3. **Gerekçe:**
  >    * Kurumsal `.edu.tr` alan adından gönderilmiş.
  >    * Kişisel bilgi, şifre talebi veya harici şüpheli bir bağlantı bulunmuyor.
  >    * İçerik ve üslup, üniversite akademik iletişim bağlamıyla tamamen tutarlı.
  > 4. **Önerilen Eylem:** Gelen kutusunda bırak.

---

### E-posta 3 Üzerindeki Sonuçlar

* **Temel Prompt Yanıtı:**
  > Bu e-posta büyük ihtimalle spamdir çünkü reklam dili kullanıyor, "son 24 saat" diyor ve kısaltılmış link içeriyor.

* **İyileştirilmiş Prompt Yanıtı:**
  > 1. **Karar:** Şüpheli - İnsan Kontrolü
  > 2. **Tahmini Spam Skoru:** %62
  > 3. **Gerekçe:**
  >    * "Son 24 saat" ve "%100 burs" gibi pazarlama/aciliyet dili ile hedefi belirsiz kısaltılmış bir URL (`bit.ly`) içeriyor.
  >    * Dış bir kuruma ait ticari alan adı kullanılmış ve telefon numarası gibi kişisel veri talep ediliyor.
  >    * Ancak üniversitelere yönelik gerçek bir dış eğitim/burs duyurusu olma ihtimali de tamamen dışlanamaz.
  > 4. **Önerilen Eylem:** İnsan kontrolüne yönlendir.

---

##  4. Sonuçların Karşılaştırılması ve Öğrenci Yorumu

| Değerlendirme Kriteri | Temel Prompt | İyileştirilmiş Prompt |
| :--- | :--- | :--- |
| **Çıktı Tutarlılığı** | Serbest metin, her seferinde farklı uzunluk ve yapıda yanıt veriyor. | Sabit 4 maddelik standart, okunabilir ve ölçülebilir bir çıktı üretiyor. |
| **Açıklanabilirlik** | Yüzeysel ve kısa gerekçeler sunuyor. | Gönderici, bağlantı, dil ve bağlam kriterlerine göre somut gerekçeler listeliyor. |
| **Gri Bölge Yönetimi (E-posta 3)** | Kesin olarak "spam" eğilimi göstererek yanlış pozitif riski doğuruyor. | Belirsizliği fark edip %62 skorla **insan kontrolüne** yönlendiriyor. |
| **Karar Sistemine Uygunluk** | Skor ve eylem üretmediği için otomatik iş akışına entegre edilmesi zor. | Spam skoru ve önerilen eylem sunduğu için karar kurallarıyla doğrudan uyumlu. |

### Kendi Değerlendirmem
Deney sonucunda, aynı üretken yapay zekâ modelinin bile prompt tasarımına bağlı olarak çok farklı kalitede karar desteği sunduğunu gördüm. Açık spam (E-posta 1) ve açık normal (E-posta 2) örneklerde her iki prompt da doğru yönde yanıt verse de, asıl fark **E-posta 3 gibi gri bölgedeki mesajlarda** ortaya çıktı. Temel prompt yalnızca "spam / değil" ikilemine sıkıştığı için gerçek olabilecek bir eğitim duyurusunu doğrudan reddetmeye yatkınken; iyileştirilmiş prompt rol, kriter ve üçlü karar seçeneği sayesinde hem ölçülebilir bir skor üretti hem de insan denetimine alan açtı. Bu durum, yapay zekâ destekli sistemlerde doğru soru sormanın ve bağlamı net tanımlamanın en az modelin kendisi kadar kritik olduğunu göstermektedir.

