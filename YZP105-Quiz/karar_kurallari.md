#  Karar Kuralları ve Eşik Değerleri

Yapay zekâ sisteminin ürettiği spam skorlarını doğrudan "spam" veya "normal" şeklinde ikili (binary) bir karara zorlamak yerine, risk seviyesine göre üç kademeli bir karar mekanizması oluşturulmuştur.

---

##  Belirlenen Karar Aralıkları

| Spam Skoru Aralığı | Uygulanacak Karar | Risk Düzeyi |
| :---: | :--- | :---: |
| **%80 – %100** | Doğrudan spam klasörüne gönder | Yüksek Risk |
| **%40 – %79** | İnsan kontrolüne yönlendir (karantina / inceleme) | Orta / Gri Bölge |
| **%0 – %39** | Gelen kutusunda bırak | Düşük Risk |

---

##  Kuralların Beş E-postaya Uygulanması

| E-posta | Spam Skoru | Girdiği Aralık | Sistemin Vereceği Karar |
| :---: | :---: | :---: | :--- |
| **A** | %95 | %80 – %100 | **Doğrudan spam klasörüne gönder** |
| **B** | %72 | %40 – %79 | **İnsan kontrolüne yönlendir** |
| **C** | %42 | %40 – %79 | **İnsan kontrolüne yönlendir** |
| **D** | %15 | %0 – %39 | **Gelen kutusunda bırak** |
| **E** | %83 | %80 – %100 | **Doğrudan spam klasörüne gönder** |

---

##  Eşik Değerlerinin Seçilme Gerekçesi

Bu üç karar aralığı belirlenirken özellikle **üniversite ortamındaki iletişim öncelikleri** ve sistemin önceki testlerdeki **%10'luk yanlış pozitif oranı** dikkate alınmıştır:

1. **Üst Eşiğin %80 Seçilmesi (Doğrudan Spam Klasörü):**
   * Üniversite sisteminde önemli bir ders, sınav, staj veya burs e-postasının yanlışlıkla spam klasörüne gitmesi (Yanlış Pozitif), kullanıcı açısından telafisi zor mağduriyetler yaratabilir.
   * Bu nedenle sistemin yalnızca çok güçlü spam sinyalleri tespit ettiği **%80 ve üzeri** skorlarda (örneğin **A - %95** ve **E - %83**) otomatik engelleme yapması tercih edilmiştir.

2. **Orta Aralığın %40 – %79 Seçilmesi (İnsan Kontrolü / Gri Bölge):**
   * Sistemin kesinlik (precision) oranı %65,22 seviyesinde olduğundan, orta-yüksek skorlu e-postalarda hata payı yüksektir.
   * Örneğin **B (%72)** e-postası yüksek riskli görünse de dış kurumlardan gelen resmi bir etkinlik, kariyer fuarı veya burs duyurusu olabilir. Benzer şekilde **C (%42)** e-postası da şüpheli kelimeler içeren bir öğrenci kulübü duyurusu ya da gizlenmiş bir oltalama denemesi olabilir.
   * Bu aralığı geniş tutmak ve insan kontrolüne (bilgi işlem ekibi veya kullanıcı karantina bildirimi) sunmak, hem kritik e-posta kaybını hem de sinsi spam geçişini dengeler.

3. **Alt Eşiğin %39 Seçilmesi (Gelen Kutusunda Bırak):**
   * **%0 – %39** aralığındaki skorlar (örneğin **D - %15**) düşük spam ihtimali gösterir.
   * Bu seviyedeki e-postaları bekletmek hem insan denetim yükünü gereksiz yere artırır hem de akademik iletişimi yavaşlatır. Bu yüzden doğrudan gelen kutusuna teslim edilmeleri en verimli yaklaşımdır.
