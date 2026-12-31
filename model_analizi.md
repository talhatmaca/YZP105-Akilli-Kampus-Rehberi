# Görev 2: Tabela Tanıma Modeli Analizi

Bu bölümde, kampüsteki yön tabelalarını tanımak için kullanılan yapay zekâ modelinin 6 test örneği üzerindeki performansı değerlendirilmiştir.

Hedef Sınıf (Tek Grup): Laboratuvar (L)
Otomatik Kabul Eşiği: Güven skoru %80 ve üzeri

---

## 1. Doğru ve Yanlış Tahminlerin Belirlenmesi

- Örnek 1: Gerçek K, Tahmin K, Güven %93 -> DOĞRU (Otomatik kabul)
- Örnek 2: Gerçek L, Tahmin K, Güven %84 -> YANLIŞ (Otomatik kabul)
- Örnek 3: Gerçek O, Tahmin O, Güven %92 -> DOĞRU (Otomatik kabul)
- Örnek 4: Gerçek K, Tahmin L, Güven %55 -> YANLIŞ (İnsan kontrolüne gönderilir)
- Örnek 5: Gerçek L, Tahmin L, Güven %95 -> DOĞRU (Otomatik kabul)
- Örnek 6: Gerçek O, Tahmin K, Güven %52 -> YANLIŞ (İnsan kontrolüne gönderilir)

- Doğru Tahminler: Örnek 1, Örnek 3, Örnek 5 (3 adet)
- Yanlış Tahminler: Örnek 2, Örnek 4, Örnek 6 (3 adet)

---

## 2. Doğruluk Oranı (Accuracy) Hesabı

Accuracy = Doğru Tahmin Sayısı / Toplam Örnek Sayısı
Accuracy = 3 / 6 = 0.50 = %50

Model, tüm test örneklerinin yalnızca yarısını doğru tahmin edebilmiştir.

---

## 3. Laboratuvar (L) Sınıfı İçin Precision (Kesinlik) Hesabı

Precision, modelin bir sınıfa (L) ait olduğunu tahmin ettiği örneklerin kaçının gerçekten o sınıfa ait olduğunu gösterir.

- TP (True Positive / Doğru Pozitif): Gerçekte L olup L tahmin edilenler -> Örnek 5 (1 adet)
- FP (False Positive / Yanlış Pozitif): Gerçekte L olmayıp yanlışlıkla L tahmin edilenler -> Örnek 4 (1 adet)

Precision (L) = TP / (TP + FP) = 1 / (1 + 1) = 1 / 2 = 0.50 = %50

Model, "Laboratuvar" (L) dediği her iki tabeladan yalnızca birinde haklı çıkmıştır.

---

## 4. İnsan Kontrolüne Gönderilecek Örnekler

Güven skoru %80 ve üzeri olan tahminler otomatik kabul edilir; %80'in altındaki tahminler insan kontrolüne gönderilir:

- Örnek 4: Güven skoru %55 (< %80) -> İnsan kontrolüne gönderilir.
- Örnek 6: Güven skoru %52 (< %80) -> İnsan kontrolüne gönderilir.

---

## 5. Yüksek Güven Skorlu Yanlış Tahmin ve Değerlendirme

- Örnek: Örnek 2 (Gerçek sınıf: L, Tahmin: K, Güven skoru: %84). Model %80 eşiğinin üzerinde olduğu için bu yanlış tahmini insan kontrolüne göndermeden otomatik olarak kabul etmiş ve ziyaretçiyi yanlış yönlendirme riski oluşturmuştur.

Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?
- Yapay zekâ modellerindeki güven skoru, "kesin doğru" değil; modelin kendi eğitim verisine göre bir sınıfa duyduğu istatistiksel olasılığı ifade eder.
- Kütüphane (K) ve Laboratuvar (L) tabelalarının renk, yazı tipi veya sembol gibi görsel özellikleri birbirine benziyorsa, model yanlış sınıfa yüksek skor verebilir.
- Düşük ışık, açı bozulması, parlama veya eğitim verisinde yeterli çeşitlilik olmaması durumunda model aşırı özgüvenli (overconfident) hatalar yapabilir.
