# Görev 4: Bireysel Değerlendirme

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
Kampüsteki yön tabelalarının (Kütüphane, Laboratuvar, Öğrenci İşleri vb.) fotoğraflarını sınıflandırmak için **Gözetimli Öğrenme (Supervised Learning)** ve özel olarak **Görüntü Sınıflandırma (Image Classification)** kullanılır. Model, önceden etiketlenmiş çok sayıda tabela görseli ile eğitilir ve yeni bir tabela fotoğrafı gördüğünde hangi sınıfa ait olduğunu tahmin eder.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?
- **CNN (Evrişimli Sinir Ağları):** Görüntülerdeki kenar, köşe, renk, sembol ve yazı biçimi gibi görsel özellikleri otomatik olarak çıkarıp öğrenebildiği için tabela tanımada en etkili derin öğrenme mimarisidir.
- **Aktarımlı Öğrenme (Transfer Learning):** Kampüs tabelaları için sıfırdan milyonlarca veri toplayıp model eğitmek zordur. Bunun yerine daha önce milyonlarca görselle eğitilmiş hazır bir modelin (örneğin MobileNet, ResNet) temel özellikleri alınır ve sadece kampüsteki yön tabelalarının görselleriyle ince ayar (fine-tuning) yapılarak çok daha az veri ve sürede yüksek doğruluk elde edilir.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?
- **ELIZA (1966):** Önceden elle yazılmış katı kalıp eşleştirme (pattern matching) kurallarına dayanır; söylenen cümlenin anlamını kavramaz, sadece anahtar kelimeleri yakalayıp şablon cevaplar verir.
- **Günümüzdeki Büyük Dil Modelleri (LLM):** Milyarlarca parametre ve devasa metin verileriyle derin öğrenme (Transformer mimarisi) kullanarak eğitilirler. Bağlamı anlar, karmaşık kullanıcı sorularını yorumlar, esnek ve doğal cümleler üretebilirler.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
- Kampüs haritası ve kapalı yol bilgileri (örneğin A-L bağlantısının kapalı olması) gibi **kesinlik gerektiren** durumlarda,
- BFS ile en kısa rota hesaplanırken,
- Eksik veya geçersiz hedef girildiğinde kullanıcıya sabit bir uyarı verilip geçerli hedeflerin listelenmesi gerektiğinde,
- Hata payının sıfır olması gereken güvenlik ve yönlendirme kurallarında kural tabanlı (IF-THEN) sistemler tercih edilmelidir.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
- **Kısıtlayıcı Prompt ve Kural Kullanımı:** Modelin yalnızca verilen kampüs haritasına bağlı kalması, bilmediği yerleri uydurmaması (halüsinasyon engelleme) sağlanmalıdır.
- **Hibrit Mimari:** Dil modelini rota hesaplamaktan sorumlu tutmak yerine, rota bulma işi kesin sonuç veren BFS algoritmasına bırakılmalıdır.
- **Güven Eşiği ve İnsan Kontrolü:** Tabela tanıma modelinde güven skoru belirli bir eşiğin (örneğin %80) altında kalan tahminler otomatik kabul edilmeyip insan kontrolüne yönlendirilmelidir.
- **Güncel Veri:** Kapalı yollar ve tadilat bilgileri sistemde anlık güncellenmelidir.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
- Ziyaretçilerden gereksiz kişisel bilgi (ad, soyad, öğrenci numarası, kimlik bilgisi vb.) talep edilmemelidir.
- Kamera ile tabela tanıma yapılırken görüntüde bulunan kişilerin yüzleri anonimleştirilmeli veya görüntüler sadece anlık işlenip kaydedilmeden silinmelidir.
- Kullanıcı konum verileri ve sohbet kayıtları şifrelenmeli, yalnızca hizmeti sunmak amacıyla geçici olarak kullanılmalıdır.

## 7. Gerçekleştirdiğiniz deneylerde karşılaştığınız en önemli hata nedir?
Prompt 1'de haritada olmayan "kantin" sorulduğunda yapay zekânın *"genellikle giriş katında veya danışmanın yanında olur"* şeklinde **kaynakta bulunmayan bir bilgiyi uydurması (halüsinasyon)** en önemli hataydı. Ayrıca Görev 2'deki Örnek 2'de modelin yanlış tahmine rağmen **%84 gibi yüksek bir güven skoru** vererek otomatik kabul eşiğini aşması da kritik bir sistem riski oluşturmuştur.

## 8. Sistemin hangi durumlarda insan kontrolüne ihtiyaç duyacağını açıklayınız.
- Tabela tanıma modelinin güven skorunun **%80'in altında** olduğu durumlarda (örneğin Örnek 4 ve Örnek 6).
- Kullanıcının kampüs haritasında tanımlı olmayan bir yer sorduğu veya çok belirsiz ifadeler kullandığı durumlarda.
- Kampüste acil durum, tadilat veya anlık yol kapanması gibi sistemin henüz güncellenmediği beklenmedik olaylarda.
- Engelli erişimi, özel izin gerektiren laboratuvar girişleri gibi hassas yönlendirme ihtiyaçlarında sistem Danışma'ya (D) ve insan desteğine yönlendirme yapmalıdır.
