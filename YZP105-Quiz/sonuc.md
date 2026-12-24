#  Değerlendirme ve Sonuç

Bu bölümde, spam tespit sistemi senaryosu ve yapılan deneyler doğrultusunda yapay zekâ karar sistemlerinin güvenilirliği ve sınırları üzerine değerlendirmeler yer almaktadır.

---

## 1. Yapay zekâ neden her zaman doğru sonuç vermez?

Yapay zekâ sistemleri insan gibi anlam kurmaz ve gerçek dünyayı doğrudan kavramaz; bunun yerine daha önce eğitildikleri verilerdeki istatistiksel örüntülere bakarak **olasılık temelli tahminler** üretir. Bu nedenle şu durumlarda hata yapmaları kaçınılmazdır:
* **Eğitim verisinin sınırlı veya dengesiz olması:** Modelin eğitiminde az temsil edilen e-posta türleri (örneğin yeni bir öğrenci kulübünün duyuru formatı) yanlış sınıflandırılabilir.
* **Değişen spam taktikleri:** Spam göndericiler filtreleri aşmak için sürekli yeni yöntemler, düzgün kurumsal dil ve farklı alan adları kullanır. Model daha önce hiç görmediği bir saldırı kalıbını yakalamakta zorlanabilir.
* **Bağlam eksikliği:** Bir e-postada "acil", "ücretsiz" veya "son gün" kelimelerinin geçmesi her zaman spam olduğu anlamına gelmez; ancak model kelimelerin yüzeysel dağılımına bakarak bağlamı yanlış yorumlayabilir.

---

## 2. Yüksek güven skoru sonucun kesinlikle doğru olduğunu gösterir mi?

**Hayır, göstermez.** Yüksek güven skoru (örneğin %95), o kararın mutlak anlamda doğru olduğunu değil, yalnızca modelin kendi eğitim verisine dayanarak bu sınıfa **yüksek olasılık atadığını** ifade eder.

Yapay zekâ modellerinde "aşırı özgüven" (overconfidence) olarak bilinen bir sorun yaşanabilir. Örneğin eğitim verisinde hiç yer almayan, çok fazla link ve büyük harf içeren tamamen gerçek bir uluslararası konferans veya burs duyurusu, spam örneklerine biçimsel olarak benzediği için model tarafından %90 üzerinde bir skorla hatalı biçimde spam işaretlenebilir. Dolayısıyla yüksek güven skoru güçlü bir işaret olsa da kesin doğruluk garantisi vermez.

---

## 3. Yanlış kararların azaltılması için neler yapılabilir?

Hem yanlış pozitifleri (önemli e-postaların spam sayılması) hem de yanlış negatifleri (gerçek spamların gelen kutusuna düşmesi) azaltmak için şu adımlar uygulanabilir:
* **Veri setinin güncellenmesi ve yerelleştirilmesi:** Model yalnızca genel spam verileriyle değil, üniversitenin kendi akademik yazışma kültürüne özgü (ders duyuruları, öğrenci kulübü mesajları, enstitü bildirimleri vb.) güncel ve dengeli verilerle düzenli olarak yeniden eğitilmelidir.
* **Çok katmanlı doğrulama kullanılması:** Sadece metin analizine güvenmek yerine SPF, DKIM ve DMARC gibi e-posta kimlik doğrulama protokolleri, güvenli gönderici listeleri (whitelist) ve zararlı URL kara listeleri sisteme entegre edilmelidir.
* **Kullanıcı geri bildirim döngüsü kurulması:** Kullanıcıların "Bu e-posta spam değil" veya "Spam olarak bildir" şeklinde vereceği geri bildirimler toplanarak modelin zamanla hatalarından öğrenmesi sağlanmalıdır.
* **Karar eşiklerinin optimize edilmesi:** Hata maliyetlerine göre karar eşikleri periyodik olarak gözden geçirilmeli ve belirsiz skorlar otomatik engelleme yerine karantina/inceleme sürecine yönlendirilmelidir.

---

## 4. Bu sistemde insan kontrolü neden önemlidir?

Üniversite gibi hata maliyetinin yüksek olduğu kurumsal ortamlarda karar sürecinin tamamını yapay zekâya bırakmak ciddi riskler taşır. İnsan kontrolü (Human-in-the-Loop) özellikle şu nedenlerle vazgeçilmezdir:
* **Kritik mağduriyetleri önler:** Bir öğrencinin sınav değişikliği, burs onayı veya staj kabulü gibi hayati bir e-postayı kaçırması telafi edilemez sonuçlar doğurabilir. Gri bölgedeki e-postaların insan gözüyle incelenmesi bu riski büyük ölçüde azaltır.
* **Bağlam ve niyet analizi yapar:** İnsanlar kurumsal takvimi, güncel olayları ve sosyal bağlamı bildikleri için modelin kararsız kaldığı durumlarda çok daha sağlıklı yargıya varabilir.
* **Sistemi sürekli geliştirir:** İnsan denetçilerin verdiği kararlar etiketli yeni veri olarak sisteme geri beslenir; böylece yapay zekânın gelecekteki doğruluğu da artar.
* **Sorumluluk ve güven sağlar:** Otomatik sistem hata yaptığında hesap verebilirliği üstlenecek ve gerektiğinde müdahale edecek bir insan mekanizmasının bulunması, sisteme duyulan kurumsal güveni korur.

