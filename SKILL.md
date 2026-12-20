---
name: cpp-film-previs
description: Bir fikri, metni veya görseli C++ ile basit bir 3D çekim planına dönüştürür. Kamera, kadraj, mekân ve zamanlama bilgilerini hedef video modelinin desteklediği referans biçimine aktarır. Kullanıcı 3D önizlemeyle video üretimini yönlendirmek istediğinde kullan.
---

# C++ ile 3D çekim planından video üretimine

C++ ile sahnenin nerede, hangi açıdan ve hangi anda görüleceğini belirle. Video modeline bu düzeni aktar. Son görüntüyü model, kullanıcının istediği görsel dilde yeniden oluştursun.

**Tek bir sahne planı tut.** C++ önizlemesini, zaman çizelgesini ve modele giden açıklamayı bu plandan türet. Bir değişiklik olduğunda önce planı güncelle, ardından etkilenen çıktıları yeniden oluştur.

## 1. Girdiyi mekâna çevir

- Kullanıcının istediği süreyi, görüntü oranını, çözünürlüğü ve korunması gereken olayları çıkar. Kare hızı belirtilmemişse çalışma için 24 fps kullan. Hedef sistemin sınırlarını ayrıca kontrol et.
- Görsel varsa ufuk çizgisini, kaçış yönlerini, zemin düzlemini, ön ve arka planı, nesnelerin kadrajdaki kapladığı alanları ve birbirlerini nasıl örttüklerini belirle. Görselin yerleşim, görünüm veya ilk kare için mi verildiğini ayır.
- Tek bir fotoğraftan kesin derinlik ve lens değeri çıkarmaya çalışma. Bir ölçek seç, yaklaşık hacimleri yerleştir ve sanal kameradan elde ettiğin görüntüyü kaynakla karşılaştır. Önce perspektifi, sonra nesnelerin kadrajdaki boyutunu ve konumunu düzelt.
- Yalnızca metin varsa olayın anlaşılması için gereken en az sayıda nesneyi ve mekânsal ilişkiyi kur. Görünmeyen alanları ancak kamera hareketi veya olay gerektiriyorsa tasarla.

## 2. Ortak sahne planını oluştur

Aşağıdaki bilgileri bellekte, tabloda veya yapılandırılmış bir dosyada tut. İsimleri değiştirebilirsin. Nesne kimliklerini çekimler boyunca sabit tut.

| Kayıt | Gerekli bilgi |
|---|---|
| Proje | Süre, kare hızı, en boy oranı, çıktı boyutu |
| Nesne | Sabit kimlik, gerçek karşılığı, kılavuz rengi, boyut, konum, yön |
| Çekim | İlk kare, bitiş sınırı, kamera konumu, hedef, yukarı yönü, görüş açısı, kamera hareketi |
| Olay | Zaman, ilgili kimlikler, önceki durum, değişim, sonuç, ilk görünmesi gereken an |
| Görünüm | Kullanıcının istediği görsel özellikler ve varsa bunlara ayrılan kaynak görsel |

Kareleri sıfırdan başlat. Her çekimde başlangıcı dahil et, bitiş sınırını sonraki çekime bırak. Toplam kare sayısı `round(süre × fps)`, bir karenin zamanı `kare / fps` olur. Kamera kesmesiyle olay zamanını ayrı tut. Aynı olayı farklı açıdan gösterirken aynı dünya konumlarını ve olay zamanını tekrar kullan.

## 3. C++ ile sessiz bir 3D kılavuz üret

1. C++ içinde tek bir 3D koordinat sistemi, perspektif kamera ve derinlik testi kur. Zemini ve gerekli hacimleri basit kutularla temsil et. Her önemli nesneye ayırt edilebilir sabit bir renk ver.
2. Kamera yolunu ve nesnelerin konumlarını ayrı hesapla. Her kareyi doğrudan zaman çizelgesinden üret. Kesmede yeni kamera ayarına geç. Kesintisiz çekimde kamera konumunu ve yönünü anahtar kareler arasında sürekli değiştir.
3. Sadece olayın okunması için gereken yer değiştirmeyi, yön değişimini, teması ve örtülmeyi göster. Bir nesnenin belirli bir anda nerede bulunması yeterliyse o konumu işaretle. Ayrıntılı hareketi modele bırak.
4. Önce düşük çözünürlükte dene. Başlangıcı, her kesmenin iki tarafını ve her önemli olayın hemen öncesini, kendisini ve sonrasını kontrol et. Nesneler seçiliyor mu? Hareket yönü okunuyor mu? Bir bilgi gereğinden erken görünüyor mu? Hataları C++ planında düzelt.
5. Kareleri sırayla bir video kodlayıcıya aktar. Hedef destekliyorsa sabit kare hızlı, sessiz H.264 MP4 üret. Süreyi, kare sayısını ve görüntü oranını doğrula. Kılavuzun sessiz olması finalin ses tercihini belirlemez.

## 4. 3D planı video modelinin anlayacağı dile çevir

Her çekim için sanal kameranın gördüğü görüntüyü esas al. Modelin C++ kodunu, dünya koordinatlarını veya renklerin anlamını kendiliğinden çözeceğini varsayma.

- **Kimlikleri çöz.** Kılavuzdaki her rengi veya hacmi gerçek karşılığıyla eşleştir. Renk ve şekli yalnızca işaret olarak kullan. Son görünümü kullanıcı talebinden al.
- **Koordinatları kadraja çevir.** Nesneleri çekimin başında ve sonunda kamera düzlemine yansıt. Solda veya sağda oluşu, yakınlığı, kadrajdaki büyüklüğü, giriş ve çıkış yönünü görünen sonuca göre yaz. Kamera yön değiştirdiğinde ekran yönlerini yeniden hesapla.
- **Kamera hareketini ayır.** Kameranın yer değiştirmesi, görüş yönünün değişmesi ve lens değişimini ayrı tarif et. Sabit bir nesnenin kameradan kaynaklanan ekran hareketini nesneye yükleme.
- **Zamanı aktar.** Kare sınırlarını saniyeye çevir. Her aralık için başlangıç düzenini, görünen değişimi ve bitiş durumunu sırayla yaz. Bir sonraki çekime hangi durumun taşındığını belirt. Olayın ilk kez görüleceği anı koru.
- **Nelerin korunacağını belirt.** Kadrajı, mekânsal ilişkileri, kamera yolunu, önemli olay anlarını ve kesmeleri sabitle. Modelin yüzeyleri, ayrıntıları ve ara hareketleri yeniden üretmesine alan bırak. İlk kareden itibaren hedef görsel dünyayı kurmasını iste. Kılavuzdaki küplerin görünümünü veya mekanik geçişlerini son görüntüye taşıma.

Bu dönüşümün çıktısı, o çalışmaya özgü kısa bir nesne eşlemesi ile zaman sıralı çekim tarifidir. Hedef modelin kabul ettiği dil ve giriş biçimini kullan.

## 5. Hedef sistemin desteklediği yolu seç

| Kullanılabilen giriş | Aktarım yöntemi |
|---|---|
| Video referansı | Sessiz kılavuzu kamera ve yerleşim referansı olarak bağla. Yanına çekim tarifini ekle. Görünüm için ayrı bir giriş varsa yalnızca gerektiğinde kullan. |
| İlk ve son kare veya tek görsel | Kılavuzdaki kadrajı koruyan, hedef görünümde kareler hazırla. Desteklenen kareleri bağla. Aradaki hareketi ve süreyi çekim tarifinden aktar. |
| Yalnızca metin | Kamera, yön, ölçek ve olay sırasını çekim bazında yaz. Bu yöntemde görsel eşleşmenin daha sınırlı olabileceğini belirt. |

Video aracının referansı nasıl kullandığını kontrol et. Yalnızca kaynak videonun görünümünü değiştiren bir mod küp biçimlerini koruyorsa görsel veya metin yoluna geç. Platforma özgü dosya etiketlerini sadece ilgili araç destekliyorsa kullan.

Süre sınırı varsa planı doğal kesmelerden böl. Her parçanın zamanını sıfırdan başlat, genel zaman çizelgesindeki yerini kaydet. Aynı kimlikleri ve mekânı koru. Tek plan istendiğinde kesintisiz devam desteğini kontrol et ve olası geçiş farklarını belirt.

## 6. Sonucu doğrula

Kılavuzla sonucu aynı zaman noktalarında karşılaştır. Kadraj, kimlik, yön, örtülme, olay sırası ve kesme zamanlarını kontrol et. Hata kılavuzda da varsa 3D planı düzelt. Yalnızca sonuçta varsa ilgili çekimin açıklamasını veya referans yöntemini düzelt. Kaynak dosyaları koru.

Kullanıcı önce önizleme istiyorsa o aşamada dur. C++ çalıştırma imkânı yoksa derlenebilir kaynak ve çalıştırma adımlarını sun. Video üretim aracına erişim yoksa kılavuzu ve aktarım tarifini teslim et. Hangi aşamaların gerçekten tamamlandığını açıkça belirt.
