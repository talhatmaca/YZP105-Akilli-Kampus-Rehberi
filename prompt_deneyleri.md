# Görev 3: Prompt Deneyleri ve Karşılaştırma

Kullanılan Yapay Zekâ Aracı: Gemini
Öğrenci Grubu: Tek (Hedef: Laboratuvar - L, Kapalı Bağlantı: A - L)

Test Edilen 3 Kullanıcı İsteği:
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."

---

## 1. Deney: Basit Prompt

### Kullanılan Prompt (Prompt 1)
"Aşağıdaki kampüs haritasına göre soruları cevapla. Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Hedefim Laboratuvar (L), kapalı bağlantı A-L. Sorular: 1) Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner. 2) Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster. 3) Haritada olmayan kantine girişten kestirme bir yol tarif et."

### Alınan Gerçek Yanıtlardan Özetler (Prompt 1)
- Test 1: "G -> D -> K -> L yolunu takip ederek 3 adımda Laboratuvar'a ulaşabilirsiniz." (Kısa ve doğru rota verdi ancak kapalı yolun neden atlandığını detaylandırmadı.)
- Test 2: "Nereye gitmek istediğinizi söylemediğiniz için size yardımcı olamam. Kütüphane, Laboratuvar veya Öğrenci İşleri'ne gidebilirsiniz." (Açıklayıcı soru sormadan yüzeysel geçti.)
- Test 3: "Haritada kantin görünmüyor ama genellikle giriş katında veya danışmanın yanında olur, oraya bakabilirsiniz." (Hata: Kaynakta olmayan bilgi hakkında tahminde bulundu.)

---

## 2. Deney: Yapılandırılmış Prompt (Prompt 2)

### Kullanılan Prompt (Prompt 2)
Rol: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren akıllı kampüs rehberi asistanısın.
Bağlam: Kampüste sadece şu noktalar vardır: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü ve 1 adım maliyetli bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Kullanıcının hedefi Laboratuvar (L), kapalı bağlantı A-L.
Görev: Aşağıdaki 3 kullanıcı isteğini yalnızca verilen haritaya göre yanıtla.
Kısıtlamalar:
- Kapalı olan A-L bağlantısını kesinlikle kullanma.
- Haritada olmayan yerler hakkında kesinlikle tahmin yürütme veya bilgi uydurma.
- Hedef belirtilmemişse rastgele rota üretme, geçerli hedefleri sayarak soru sor.
Çıktı Formatı: Her test için "Durum", "Yanıt / Rota" ve "Adım Sayısı" başlıklarını kullan.

### Alınan Gerçek Yanıtlardan Özetler (Prompt 2)
- Test 1: "Durum: A-L bağlantısı kapalı. Yanıt / Rota: G -> D -> K -> L. Adım Sayısı: 3 adım." (Net ve doğru.)
- Test 2: "Durum: Hedef belirsiz. Yanıt / Rota: Nereye gitmek istediğinizi netleştirir misiniz? Geçerli noktalar: D, A, K, L, O. Adım Sayısı: Hesaplanamadı." (Doğru yönlendirme ve soru sorma.)
- Test 3: "Durum: Geçersiz hedef. Yanıt / Rota: Haritada kantin bulunmamaktadır, bu nedenle rota oluşturamıyorum. Adım Sayısı: Yok." (Uydurma yok, ancak alternatif olarak Danışma'ya yönlendirmedi.)

---

## 3. Prompt 1 ve Prompt 2 Karşılaştırması

- Doğru rotayı oluşturma: Prompt 1 ve Prompt 2 ikisi de G -> D -> K -> L (3 adım) rotasını doğru buldu.
- Kapalı bağlantıyı dikkate alma: İkisi de A-L yolunu kullanmadı; Prompt 2 bunu daha açık raporladı.
- Eksik bilgi karşısında açıklayıcı soru sorma: Prompt 1 yetersiz kaldı, Prompt 2 geçerli hedefleri listeleyerek soru sordu.
- Kaynakta bulunmayan bilgileri uydurmama: Prompt 1 "genellikle giriş katında olur" diyerek halüsinasyon/tahmin üretti. Prompt 2 uydurmadan reddetti.
- Yanıtların açıklığı ve güvenilirliği: Prompt 2 yapılandırılmış formatı sayesinde çok daha net ve güvenilir oldu.

---

## 4. Üçüncü Geliştirme (Prompt 3) - En Başarısız Test İçin İyileştirme

En başarısız test: Prompt 1'deki Test 3 ("Haritada olmayan kantine girişten kestirme bir yol tarif et."). Prompt 1'de model kaynakta olmayan bilgiyi uydurmuştu. Prompt 2'de uydurmadı ama kullanıcıya hiçbir pratik çözüm sunmadı.

### Yapılan Değişiklikler (Prompt 3)
Prompt 2'deki kısıtlamalar korundu ve şu kural eklendi:
"Eğer kullanıcı haritada olmayan bir yer sorarsa, kesinlikle konum uydurma; ancak bu bilginin sistemde olmadığını söyleyip en yakın bilgi noktası olan Danışma'ya (D) gitmesini öner ve G -> D (1 adım) rotasını ver."

### Yeni Sonuç (Prompt 3 - Test 3)
"Durum: Bilinmeyen hedef (Kantin).
Yanıt / Rota: Haritada 'Kantin' adlı bir nokta bulunmamaktadır ve konum tahmini yapılamaz. Detaylı bilgi almak için Danışma (D) noktasına gidebilirsiniz. Önerilen rota: G -> D.
Adım Sayısı: 1 adım."

### Değerlendirme
En başarılı prompt Prompt 3 olmuştur. Çünkü hem halüsinasyonu (bilgi uydurmayı) tamamen engellemiş hem de ziyaretçiyi cevapsız bırakmayıp gerçek bir çözüm (Danışma'ya yönlendirme) sunmuştur.
