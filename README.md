# SEVARE — Maison de Parfum

**Link:** https://sevare-parfum.netlify.app/\
**Hazırlayan:** Senem Akova

---

## Fikir

SEVARE — Maison de Parfum, zamansız ve minimalist estetiği seven kullanıcılar için tasarlanmış bir lüks parfüm markası ve e-ticaret web sitesi konseptidir. Ambre Élégant, Bois Intense, Fleur d'Éclat, Océan Fraîche, Herbalis, Velvora, Fruits d'Été ve Velvet Noir gibi özgün kokuları klasik bir katalog yerine editoryal bir vitrin deneyimiyle sunar. Onu farklı kılan, ürün kartlarında kutudan şişenin çıktığı 3D hissi veren hover animasyonları, sade tipografisi ve Modern Retro Luxury renk dilidir.

## İmza etkileşimi

Ziyaretçinin en çok hatırlayacağı etkileşim, **parfüm kartlarındaki kutudan şişe çıkma (unboxing) hover animasyonudur**. Kullanıcı bir parfüm kartının üzerine geldiğinde (`onMouseEnter`), kutu açılır ve parfüm şişesi pürüzsüz bir geçişle (`850ms cubic-bezier(0.22, 1, 0.36, 1)`) ön plana çıkar; kartlardaki `KUTU / ŞİŞE` göstergeleri ve kalibre edilmiş video başlangıç-bitiş süreleri sayesinde her ürün için akıcı bir vitrin deneyimi yaşanır. Fare karttan çekildiğinde (`onMouseLeave`) video ve katmanlı görseller başlangıç durumuna sıfırlanır.

## Görsel dil

* **Tarz ve neden bu tarz:** "Modern Retro Luxury" (modern retro lüks) ve minimalist stüdyo estetiği tercih edildi. Parfümün duyusal, zarif ve yüksek kaliteli algısını kalabalık öğelerle boğmadan, boşluk kullanımı ve editoryal tipografiyle öne çıkarmak amaçlandı.
* **Renkler ve yazı tipleri:**
  * **Sıcak Fildişi:** `#EAE2D4` (Stüdyo yüzeyleri ve ferah arka planlar)
  * **Krem:** `#F4EEE4` (İkincil arka plan yüzeyleri)
  * **Espresso:** `#2B211D` / `#120E0C` (Yüksek kontrastlı metinler ve derinlik)
  * **Mat Şampanya / Antik Altın:** `#A98755` / `#C8A464` (Lüks vurgular, butonlar ve ince detaylar)
  * **Derin Mürdüm:** `#67404D` (İkincil vurgu ve karakter katmanı)
  * **Yazı Tipleri:** Google Fonts (başlıklarda lüks serif, gövde metinlerinde sade sans-serif; render engellemesini önlemek için `index.html` içinde asenkron yüklendi)
* **Görsellerimi nasıl ürettim:**
  * **Araç:** Yapay zekâ görsel üretim araçları ve video/animasyon varlıkları (`poster` görselleri `.webp` formatında optimize edildi).
  * **Stil cümlem:** *"Minimalist luxury studio photography, warm ivory and cream backdrop, soft natural shadows, high-resolution glass bottle and matte box textures, antique gold details."*
  * **Örnek prompt:** *"Minimalist luxury perfume bottle and matte cream packaging box for 'Fleur d'Éclat', placed on a warm ivory studio pedestal (#EAE2D4), soft diffused daylight, subtle espresso shadows, delicate antique gold typography, editorial commercial product photography, clean background, ultra-detailed glass refraction."*

## Teknolojiler ve kütüphaneler

* **React:** Sayfa yapısını, parfüm kartlarını, modal pencerelerini, navigasyon/footer bileşenlerini ve durum yönetimini (hover, filtreleme, etkileşimler) modüler olarak kurmak için.
* **Vite:** Hızlı geliştirme sunucusu, sıcak yenileme (HMR) ve `npm run build` ile optimize edilmiş üretim derlemesi almak için.
* **HTML5 & CSS3:** Semantik sayfa yapısı, CSS değişkenleriyle renk/tasarım sistemi, `HeroShowcase` ve scroll tabanlı görünürlük geçişleri ile `850ms` zamanlamalı kart animasyonlarını yönetmek için.
* **Google Fonts:** Editoryal ve lüks tipografi eşleşmesini sağlamak için (performans için asenkron yüklendi).
* **Lighthouse / WebP & Video Optimizasyonu:** Poster görsellerini `.webp` formatına indirgemek, `width`/`height` öznitelikleriyle kaymaları önlemek ve `robots.txt` ile SEO/performans metriklerini ölçüp iyileştirmek için.

## Yapay zekâ ile nasıl çalıştım

* **Kullandığım araçlar:** Google Antigravity IDE (CLI ve kodlama ajanı), Gemini (tasarım yönlendirmesi, prompt hazırlama, Lighthouse analizi ve hata ayıklama).
* **En çok işe yarayan üç prompt:**
  1. Ana sayfa (`HeroShowcase`) ve `videos` klasörünü bozmadan `animasyon`/`animasyonlar` klasörlerini tarayıp kartların `onMouseEnter` oynatma ve `onMouseLeave` sıfırlama davranışını kart boyutlarını koruyarak güncelleyen komut.
  2. Performans iyileştirmelerine başlamadan önce geri dönülebilir yedek (`yedek-perf-oncesi`) aldırıp görsel yükleme önceliklerini, `width`/`height` değerlerini ve asenkron font yüklemesini tek seferde uygulatan komut.
  3. Renk paletini sıcak fildişi (`#EAE2D4`), krem (`#F4EEE4`), espresso (`#2B211D`), mat şampanya altını (`#A98755`) ve derin mürdüm (`#67404D`) ile "Modern Retro Luxury" diline dönüştüren tasarım promptu.
* **Ajanın yanlış yaptığı ve benim düzelttiğim bir şey:** Tasarım paleti ve CSS güncellemeleri sırasında sınıf çakışmaları ve zamanlama farkları nedeniyle parfüm kartlarındaki kutudan şişe çıkma animasyonları bozuldu. `HeroShowcase` alanını `AGENTS.md` kuralıyla dondurup, CSS katmanlarını ve animasyon zamanlamalarını koruyacak şekilde hedefe yönelik düzeltme komutuyla sorunu çözdüm.
* **İlk hâlden son hâle yaptığım en önemli tasarım değişikliği ve nedeni:** İlk sade ve koyu ağırlıklı yapıdan, sıcak fildişi (`#EAE2D4`) ve krem (`#F4EEE4`) yüzeylerin hâkim olduğu, daha ferah ve "Modern Retro Luxury" hissiyatı veren editoryal vitrine geçiş yaptım. Ayrıca sayfa yenilendiğinde önceki scroll konumuna zıplama sorununu giderip, parfüm, hakkımızda ve iletişim bölümlerinin scroll ile kademeli olarak açılmasını sağladım.
* **Yapay zekânın önerdiği ama kabul etmediğim bir şey ve nedeni:** Performans skorlarını yükseltmek uğruna görsel kaliteden, `HeroShowcase` kurgusundan veya kutudan şişe çıkma hover animasyonlarından ödün veren sadeleştirme önerilerini kabul etmedim; çünkü sitenin marka kimliğini ve imza etkileşimini bu görsel deneyim oluşturuyor.

## Zorluklar ve öğrendiklerim

* **Performans ve görsel kalite dengesi:** Lighthouse denetimlerinde `#/kokular` sayfasında ilk mobil performans skoru `41` (masaüstü `74`) çıktığında, büyük `.webp` poster görselleri ve render engelleyen Google Fonts yüklemesinin LCP süresini ciddi şekilde etkilediğini öğrendim. Asenkron font yükleme, `public/robots.txt` ekleme ve videoları yalnızca `onMouseEnter` anında tetikleme gibi yöntemlerle tasarım kalitesinden ödün vermeden optimizasyon yapmayı deneyimledim.
* **Türkçe karakter ve filtreleme detayları:** Kategori filtrelerinde Türkçe büyük/küçük harf dönüşümlerinin doğru çalışması için `toLocaleUpperCase('tr-TR')` kullanmanın önemini gördüm.
* **Animasyon senkronizasyonu ve yedekleme:** Büyük tasarım veya performans değişikliklerinden önce mutlaka geri dönülebilir yedek (`yedek-perf-oncesi`) almanın ve kritik alanları (`HeroShowcase`) dondurmanın hata riskini azalttığını öğrendim.

## Kaynaklar ve lisanslar

* **Yazı tipleri:** Google Fonts — SIL Open Font License (OFL)
* **Görseller ve animasyonlar:** SEVARE — Maison de Parfum projesi kapsamında özel olarak üretilmiş parfüm şişesi, kutu ve hover video/poster (`.webp`) varlıkları
* **İkonlar ve arayüz bileşenleri:** Projeye özel oluşturulan minimal arayüz ve tipografik göstergeler
