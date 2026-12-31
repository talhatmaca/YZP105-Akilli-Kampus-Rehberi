# Görev 1: Rota Planlama ve Karar Kuralları

Öğrenci Grubu: Tek (Son rakam tek)
Başlangıç Noktası: Giriş (G)
Hedef Nokta: Laboratuvar (L)
Kapalı Bağlantı: A - L (Asansör - Laboratuvar)

---

## 1. En Kısa Rota Analizi

Her bağlantı çift yönlü ve 1 adım maliyetindedir. Kampüsteki geçerli bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L.

### a) Tüm Bağlantılar Açıkken En Kısa Rota
- Rota: G -> A -> L (Giriş -> Asansör -> Laboratuvar)
- Toplam Adım Sayısı: 2 adım (G-A: 1 adım, A-L: 1 adım)

### b) Kapalı Bağlantı (A - L) Dikkate Alındığında Alternatif En Kısa Rota
A - L bağlantısı kapalı olduğundan Asansör üzerinden doğrudan Laboratuvar'a geçilemez. Diğer tüm olası yollar kontrol edildiğinde:
- G -> D -> K -> L: 3 adım (G-D: 1, D-K: 1, K-L: 1)
- Diğer alternatifler daha uzundur (örneğin G -> A -> O -> D -> K -> L 5 adımdır).

- Alternatif En Kısa Rota: G -> D -> K -> L (Giriş -> Danışma -> Kütüphane -> Laboratuvar)
- Toplam Adım Sayısı: 3 adım

---

## 2. BFS ve DFS Algoritmalarının Karşılaştırması

- BFS (Breadth-First Search / Genişlik Öncelikli Arama): Başlangıç düğümünden itibaren tüm komşuları katman katman (seviye seviye) tarar. Tüm kenar maliyetleri eşit (1 adım) olduğunda, hedefe ilk ulaştığı anda en kısa rotayı bulmayı garanti eder. Bellek kullanımı graf genişledikçe artabilir ancak küçük kampüs grafında ihmal edilebilir düzeydedir.

- DFS (Depth-First Search / Derinlik Öncelikli Arama): Bir dalı sonuna kadar takip eder, çıkmaza girerse geri döner (backtracking). Daha az bellek kullanır ancak hedefe ulaştığında bulduğu yolun en kısa yol olduğu garanti edilmez. Örneğin G -> A -> O -> D -> K -> L gibi 5 adımlı uzun bir yolu, 3 adımlı yoldan önce bulabilir.

Bu Problem İçin Daha Uygun Algoritma: BFS (Genişlik Öncelikli Arama) daha uygundur. Çünkü tüm bağlantılar eşit maliyetlidir (1 adım) ve temel amaç ziyaretçiye en kısa (en az adımlı) rotayı sunmaktır. BFS bu senaryoda en kısa yolu matematiksel olarak garanti eder.

---

## 3. IF-THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması
IF planlanan en kısa rotadaki herhangi bir bağlantı "kapalı" durumundaysa (örneğin durum(u, v) == "kapalı"),
THEN o bağlantıyı graf yapısından geçici olarak çıkar, kullanıcıyı durum hakkında bilgilendir ve BFS algoritmasını yeniden çalıştırarak alternatif en kısa rotayı öner.

Senaryodaki Çalışışı: Kullanıcı Giriş'ten (G) Laboratuvar'a (L) gitmek istediğinde sistemin normal rotası G -> A -> L olur. Ancak A - L bağlantısı "kapalı" işaretlendiği için kural tetiklenir. Sistem A - L kenarını yok sayarak BFS'yi tekrar çalıştırır ve kullanıcıya: "Asansör-Laboratuvar (A-L) bağlantısı kapalıdır. Alternatif en kısa rota: Giriş -> Danışma -> Kütüphane -> Laboratuvar (3 adım)." yanıtını verir.

### Kural 2: Kullanıcının Hedef Bilgisini Belirtmemesi
IF kullanıcının isteğinde geçerli bir hedef nokta (D, A, K, L, O) belirtilmemişse veya hedef belirsizse,
THEN rastgele bir rota üretme; bunun yerine kullanıcıya kampüsteki geçerli hedefleri listele ve gitmek istediği yeri netleştirmesini isteyen açıklayıcı bir soru sor.

Senaryodaki Çalışışı: Kullanıcı "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum" dediğinde sistem hedefin boş (None) olduğunu algılar. Kural tetiklenir ve kullanıcıya tahmini bir yol çizmek yerine: "Size yardımcı olabilmem için nereye gitmek istediğinizi belirtmeniz gerekiyor. Kampüste gidebileceğiniz noktalar: Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) ve Öğrenci İşleri (O). Hangisine gitmek istersiniz?" şeklinde yanıt verir.
