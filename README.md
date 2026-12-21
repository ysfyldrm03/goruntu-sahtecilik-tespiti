# Copy-Move (Kopyala-Yapıştır) Görüntü Sahteciliği Tespiti

Dijital Görüntü İşleme dersi kapsamında geliştirilen bu proje, bir fotoğrafın **kendi içinden bir bölgenin kopyalanıp aynı fotoğrafın başka bir yerine yapıştırılmasıyla (Copy-Move)** oluşturulan sahtecilikleri otomatik olarak tespit etmeyi amaçlar.

Tespit süreci **OpenCV** kütüphanesi kullanılarak **SIFT** öznitelik çıkarımı, **Brute-Force + Lowe Oran Testi** eşleştirmesi ve **RANSAC** geometrik tutarlılık filtresi adımlarıyla **Jupyter Notebook** ortamında gerçekleştirilmiştir.

---

## Nasıl Çalışır?

1. **Ön İşleme (Preprocessing):** Görüntü işlem yükünü azaltmak ve doku bilgisine odaklanmak için gri tonlamaya (Grayscale) çevrilir. 1. aşamada gürültü azaltma etkisi `5x5 Gaussian Blur` ile gösterilmiştir; asıl tespit adımında ise SIFT kendi içinde çok ölçekli Gaussian piramidi kullandığı için detay kaybını önlemek adına gri görüntü doğrudan SIFT'e verilir.
2. **Öznitelik Çıkarımı (SIFT):** Görüntüdeki ayırt edici köşe ve doku noktaları (anahtar noktalar) ile bu noktaların 128 boyutlu sayısal tanımlayıcıları çıkarılır (`contrastThreshold=0.025`).
3. **Kendi Kendine Eşleştirme (Brute-Force + Lowe Oran Testi):** Her anahtar nokta, görüntüdeki diğer tüm noktalarla karşılaştırılır (`knnMatch, k=3`). Noktanın kendisi hariç en yakın iki komşusu arasında `oran_esigi=0.65` testi uygulanır ve birbirine çok yakın komşu pikseller (`min_mesafe=25` piksel) elenir.
4. **Geometrik Doğrulama (RANSAC):** Rastgele oluşan tekil benzerlikleri elemek için `cv2.estimateAffine2D` ile RANSAC uygulanır (`ransacReprojThreshold=4.0`). Yalnızca tek bir tutarlı geometrik dönüşüme (kaydırma, döndürme, ölçekleme) uyan nokta çiftleri geçerli sayılır.
5. **Karar ve Görselleştirme:** Tutarlı eşleşme sayısı belirlenen eşiğin (`sahtecilik_esigi=10`) üzerindeyse görüntü **SAHTE (Copy-Move)**, altındaysa **TEMİZ (Orijinal)** olarak sınıflandırılır ve şüpheli bölgeler kırmızı çizgilerle işaretlenir.

---

## Aşama Aşama Çıktılar

### 1. Ön İşleme (Gri Tonlama ve Gürültü Azaltma)
![Ön İşleme Karşılaştırması](outputs/step1_comparison.png)

### 2. SIFT Anahtar Noktaları ve Sahtecilik Tespiti
![SIFT ve RANSAC Tespiti](outputs/step2_sift_detection.png)

### 3. Kontrollü Doğrulama Testi (4/4 - %100 Doğruluk)
Veri setindeki orijinal görüntüler (`MICC-F220`) ve bunlar üzerinde oluşturulan düz kopyala-yapıştır ile döndürülmüş + küçültülmüş sahtecilik senaryoları test edilmiştir:

| Test Senaryosu | Beklenen | RANSAC Eşleşme Sayısı | Model Tahmini | Sonuç |
| :--- | :---: | :---: | :---: | :---: |
| Orijinal 1 (`CRW_4823`) | TEMİZ | 2 | TEMİZ (Orijinal) | Doğru |
| Sahte 1 (Düz Kopyala-Yapıştır) | SAHTE | 217 | SAHTE (Copy-Move) | Doğru |
| Orijinal 2 (`CRW_4821`) | TEMİZ | 3 | TEMİZ (Orijinal) | Doğru |
| Sahte 2 (15° Döndürülmüş + %15 Küçültülmüş) | SAHTE | 158 | SAHTE (Copy-Move) | Doğru |

![Doğrulama Testi Sonuçları](outputs/step2_test_results.png)

---

## Kurulum ve Çalıştırma

1. Depoyu bilgisayarınıza indirin: `git clone https://github.com/ysfyldrm03/goruntu-sahtecilik-tespiti.git`
2. Proje klasörüne girin: `cd goruntu-sahtecilik-tespiti`
3. Gerekli Python kütüphanelerini kurun: `pip install -r requirements.txt`
4. Jupyter Notebook'u başlatıp `sahtecilik_tespiti.ipynb` dosyasını açın ve tüm hücreleri çalıştırın (`Run → Run All Cells`).

---

## Proje Yapısı

* `sahtecilik_tespiti.ipynb` — 1. ve 2. gün tüm kodları ve görsel çıktıları
* `README.md` — Proje dokümantasyonu ve test sonuçları
* `requirements.txt` — Gerekli Python kütüphaneleri
* `.gitignore` — Geçici ve önbellek dosyalarını hariç tutma ayarları
* `images/` — Veri setinden alınan örnek görüntüler
* `outputs/` — Üretilen test görüntüleri ve karşılaştırma çıktıları

---

## Sınırlılıklar

* **Doğal olarak tekrarlayan desenler:** Aynı mimari yapıya sahip bina pencereleri veya düzenli fayans dokuları gibi gerçekte birbirinin kopyası olan nesneler, algoritmanın yanlış alarm (False Positive) üretmesine neden olabilir.
* **Sahtecilik türü kapsamı:** Bu yöntem yalnızca aynı fotoğraf içi kopyalamaları (*Copy-Move*) tespit eder; başka bir fotoğraftan kesilip yapıştırılan (*Splicing*) nesneleri hedeflemez.
* **Küçük veya düşük kontrastlı alanlar:** Kopyalanan bölge çok küçük, aşırı karanlık veya düz dokusuz bir alansa SIFT yeterince anahtar nokta çıkaramayabilir.
