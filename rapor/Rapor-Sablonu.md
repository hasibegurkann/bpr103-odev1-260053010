# LAURA CAFE – WEB SİTESİ PROJE RAPORU

**Ders:** BPR 103 – Web Tasarımı ve Kodlama  
**Öğrenci:** Hasibe Gürkan  
**Öğrenci numarası:** 260053010  
**Proje:** Laura Cafe – Alanya Sahil Kafesi

## 1. Projenin Amacı
Bu projenin amacı, Antalya'nın Alanya ilçesinde deniz kıyısında konumlandığı varsayılan, aydınlık ve ferah bir kafe için kullanıcı dostu, çok sayfalı bir tanıtım ve menü web sitesi hazırlamaktır. Tasarımda Akdeniz atmosferi, sade gezinme ve kolay kullanılabilir arayüz hedeflenmiştir.

## 2. Projenin Kapsamı
Web sitesi dört sayfadan oluşur: Ana Sayfa, Menü, Hakkımızda ve İletişim. Sayfalar ortak gezinme menüsü, stil dili ve alt bilgi alanını paylaşır. HTML sayfa yapısı, CSS görünümü ve duyarlı tasarımı, JavaScript ise etkileşimli özellikleri sağlar.

## 3. Hedef Kitle
Alanya'da kafe arayan yerel ziyaretçiler, turistler, kahve ve tatlı severler ile kafe hakkında bilgi edinmek veya menüyü incelemek isteyen kullanıcılar hedeflenmiştir.

## 4. Tasarım ve Kullanıcı Deneyimi
Renk ve tipografi seçimlerinde sıcak, doğal ve ferah bir Akdeniz hissi amaçlanmıştır. Başlıklarda serif, gövde metinlerinde okunabilir sans-serif yazı tipi kullanılır. Kart düzenleri, boşluklar, belirgin butonlar ve mobil gezinme desteği ile içerik kolay taranabilir hâle getirilmiştir. Koyu/açık tema seçimi de bulunur.

## 5. Kullanılan Teknolojiler
- **HTML5:** Sayfa iskeleti, anlamsal bölümler ve formlar.
- **CSS3:** Renkler, tipografi, kartlar, yerleşim ve duyarlı tasarım.
- **JavaScript (ES Modules):** Menü filtreleme, sepet, tema, mobil menü ve form doğrulama.
- **localStorage:** Sepet, tema tercihi ve demo rezervasyon taleplerinin tarayıcıda saklanması.
- **Git ve GitHub:** Sürüm kontrolü ve proje dosyalarının çevrim içi depolanması.

## 6. Sayfaların Açıklaması
- **Ana Sayfa (index.html):** Kafe tanıtımı, ana slogan, menü ve iletişim bağlantıları ile çalışma saatleri.
- **Menü (menu.html):** Ürün listesi, arama, kategori ve vejetaryen filtreleri, sepet işlemleri.
- **Hakkımızda (hakkimizda.html):** Kafenin hikâyesi, değerleri, kahve yolculuğu, önemli tarihler ve ekip tanıtımı.
- **İletişim (iletisim.html):** Örnek iletişim bilgileri, rezervasyon talep formu ve son talepler listesi.

## 7. Etkileşimli Özellikler
Menü araması ürün adı, açıklaması ve kategori içinde arama yapar. Kategori ve vejetaryen filtreleri birlikte kullanılabilir. Sepete ürün ekleme, adet artırma/azaltma, ürünü çıkarma ve sepeti temizleme işlemleri yapılabilir. Sepet adedi ve toplam tutar otomatik hesaplanır. Tema tercihi ve sepet localStorage üzerinde tutulur. Rezervasyon formu ad-soyad, e-posta, tarih, kişi sayısı ve onay alanlarını kontrol eder.

## 8. Duyarlı Tasarım ve Erişilebilirlik
Sayfa yapısı farklı ekran genişliklerinde kullanılabilecek şekilde hazırlanmıştır. Form alanlarında etiketler, sonuç ve durum mesajlarında açıklayıcı alanlar, mobil menü düğmesinde aria-expanded gibi erişilebilirlik nitelikleri kullanılmıştır. Teslim öncesi gerçek cihaz ve tarayıcı testleri yapılmalıdır.

## 9. Veri Saklama ve Sınırlılıklar
Bu çalışma bir ön yüz eğitim projesidir. Sepet, tema ve rezervasyon talepleri kullanıcının kendi tarayıcısındaki localStorage alanında tutulur; başka cihazlara aktarılmaz. Rezervasyon formu gerçek bir sunucuya veya işletme e-posta adresine veri göndermez. Başarılı mesajı yalnızca demo amaçlı yerel kayıt yapıldığını belirtir. Adres, telefon ve ekip bilgileri örnek/proje verileridir; gerçek işletme bilgisi olarak değerlendirilmemelidir.

## 10. Test ve Kontrol Planı
Teslim öncesinde dört sayfanın bağlantıları, menü araması ve filtreleri, sepete ekleme ve adet işlemleri, toplam tutar, tema tercihi, mobil menü ve form doğrulaması kontrol edilmelidir. Masaüstü ve telefon ekranlarında taşma olup olmadığı, tarayıcı konsolunda hata bulunup bulunmadığı ve GitHub Pages yayınının açıldığı da doğrulanmalıdır. Bu rapor testlerin tamamlandığını iddia etmez; kontrol adımlarını tanımlar.

## 11. Sonuç
Laura Cafe projesi, temel web tasarımı konularını çok sayfalı bir örnek üzerinde bir araya getirir. Sayfa düzeni, ortak stil kullanımı, JavaScript ile etkileşim ve tarayıcıda veri saklama konularını uygulamalı biçimde göstermeyi amaçlar. Gerçek rezervasyon ve çevrim içi sipariş için ileride sunucu tarafı ve veri tabanı entegrasyonu gerekir.

## 12. Yapay Zekâ Kullanım Beyanı
Bu proje hazırlanırken yapay zekâ desteğinden kod taslağı oluşturma, metinleri düzenleme, hata ayıklama ve raporun yapılandırılması aşamalarında yararlanılmıştır. Öğrenci, teslimden önce kullanılan kodları ve işlevleri kendisi incelemeli, anlayarak gerekli düzenlemeleri yapmalı ve dersin akademik dürüstlük kurallarına uygun biçimde bu desteği beyan etmelidir.
