# Rapor

**Ad Soyad:** Yiğit Kurşun 
**Numara:** 95  

## 1. UML Sınıf Diyagramı

![UML Sınıf Diyagramı](docs/uml-sinif-diyagrami.png)

## 2. Sınıflar, Özellikleri ve Metotları
<!-- Her sınıf için bir bölüm açın. Gerekirse sınıf ekleyin. -->

### Sınıf Adı: User

**Özellikler:**
- userId: Kullanıcının benzersiz kimliği.
- name: Kullanıcının adı ve soyadı.
- email: Kullanıcının e-posta adresi.
- password: Kullanıcının şifre bilgisi.

**Metotlar:**
- register(): Kullanıcı kaydı oluşturur.
- login(): Kullanıcının sisteme giriş yapmasını sağlar.
- updateProfile(): Kullanıcı bilgilerini günceller.

### Sınıf Adı: Product

**Özellikler:**
- productId: Ürünün benzersiz kimliği.
- name: Ürünün adı.
- description: Ürün açıklaması.
- price: Ürünün fiyatı.
- stockQuantity: Ürünün stok miktarı.

**Metotlar:**
- updatePrice(): Ürün fiyatını günceller.
- updateStock(): Ürün stok miktarını günceller.
- checkStock(): Ürünün stok durumunu kontrol eder.
- getProductDetails(): Ürün bilgilerini getirir.

### Sınıf Adı: Cart

**Özellikler:**
- cartId: Sepetin benzersiz kimliği.
- userId: Sepetin ait olduğu kullanıcının kimliği.
- totalAmount: Sepetin toplam tutarı.

**Metotlar:**
- addItem(): Sepete ürün ekler.
- removeItem(): Sepetten ürün çıkarır.
- calculateTotal(): Sepetin toplam tutarını hesaplar.
- clearCart(): Sepeti temizler.

### Sınıf Adı: CartItem

**Özellikler:**
- cartItemId: Sepet ürününün benzersiz kimliği.
- productId: Sepette bulunan ürünün kimliği.
- quantity: Ürün miktarı.
- unitPrice: Ürünün birim fiyatı.

**Metotlar:**
- updateQuantity(): Ürün miktarını günceller.
- calculateSubtotal(): Ürünün ara toplamını hesaplar.

### Sınıf Adı: Order

**Özellikler:**
- orderId: Siparişin benzersiz kimliği.
- userId: Siparişi oluşturan kullanıcının kimliği.
- orderDate: Sipariş tarihi.
- totalAmount: Siparişin toplam tutarı.
- status: Siparişin mevcut durumu.

**Metotlar:**
- createOrder(): Yeni sipariş oluşturur.
- calculateTotal(): Sipariş toplamını hesaplar.
- updateStatus(): Sipariş durumunu günceller.
- getOrderDetails(): Sipariş bilgilerini getirir.

### Sınıf Adı: OrderItem

**Özellikler:**
- orderItemId: Sipariş ürününün benzersiz kimliği.
- productId: Sipariş edilen ürünün kimliği.
- productName: Sipariş anındaki ürün adı.
- quantity: Sipariş edilen ürün miktarı.
- unitPrice: Sipariş anındaki ürün fiyatı.

**Metotlar:**
- calculateSubtotal(): Sipariş ürününün ara toplamını hesaplar.

### Sınıf Adı: Payment

**Özellikler:**
- paymentId: Ödemenin benzersiz kimliği.
- orderId: Ödeme yapılan siparişin kimliği.
- amount: Ödeme tutarı.
- paymentMethod: Kullanılan ödeme yöntemi.
- paymentStatus: Ödeme durumu.

**Metotlar:**
- processPayment(): Ödeme işlemini başlatır.
- verifyPayment(): Ödeme işleminin sonucunu doğrular.
- refundPayment(): Ödeme iadesini gerçekleştirir.

## 3. Sınıflar Arası İlişkiler
<!-- Hangi sınıf hangisiyle, nasıl bir ilişki içinde? Neden? -->

User ve Cart sınıfları arasında bire bir ilişki bulunur. Her kullanıcının bir aktif sepeti vardır. Cart sınıfı kullanıcının seçtiği ürünleri saklar.

Cart ve CartItem sınıfları arasında bire çok ilişki bulunur. Bir sepet içerisinde birden fazla ürün satırı bulunabilir.

CartItem ve Product sınıfları arasında çoktan bire ilişki bulunur. Bir CartItem yalnızca bir ürünü temsil ederken aynı ürün farklı sepetlerde bulunabilir.

User ve Order sınıfları arasında bire çok ilişki bulunur. Bir kullanıcı zaman içerisinde birden fazla sipariş oluşturabilir.

Order ve OrderItem sınıfları arasında bire çok ilişki bulunur. Bir sipariş birden fazla ürün satırından oluşabilir.

OrderItem ve Product sınıfları arasında çoktan bire ilişki bulunur. Bir sipariş ürün satırı belirli bir ürünü temsil eder. Sipariş anındaki ürün adı ve fiyatı ayrıca saklanır.

Order ve Payment sınıfları arasında bire bir ilişki bulunur. Her siparişin kendisine ait bir ödeme kaydı vardır.

## 4. Akış Diyagramı (Ürün seçiminden sipariş oluşturmaya)

![Akış Diyagramı](docs/akis-diyagrami.png)

## 5. Soruların Cevapları

**1. Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?**

Bir ürün ile sepet arasında çoktan çoğa ilişki bulunmalıdır. Bir sepet içerisinde birden fazla ürün olabilir. Aynı ürün farklı kullanıcıların sepetlerinde de bulunabilir. Bu ilişki CartItem sınıfı aracılığıyla kurulur. CartItem sınıfı ürün miktarı ve birim fiyat gibi bilgileri saklar.

**2. Sepet neden doğrudan kullanıcı sınıfının içerisinde tutulmak zorunda değildir?**

Sepetin ayrı bir sınıf olarak tasarlanması yazılımın daha düzenli ve yönetilebilir olmasını sağlar. User sınıfı kullanıcı bilgilerini yönetirken Cart sınıfı ürün ekleme, ürün çıkarma ve toplam tutarı hesaplama gibi işlemleri gerçekleştirir. Böylece sınıfların sorumlulukları birbirinden ayrılmış olur.

**3. Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?**

Sipariş numarası, kullanıcı bilgisi, sipariş tarihi, sipariş edilen ürünler, ürün miktarları, sipariş anındaki ürün fiyatları, toplam tutar ve sipariş durumu saklanmalıdır. Bu bilgiler sayesinde kullanıcı geçmiş siparişlerini görüntüleyebilir ve siparişinin durumunu takip edebilir.

**4. Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?**

Stok kontrolü Product sınıfının sorumluluğunda olmalıdır. Çünkü ürünün stok miktarı bu sınıfta tutulur. Sipariş oluşturulmadan önce yeterli stok olup olmadığı kontrol edilmeli, sipariş başarıyla oluşturulduğunda stok miktarı güncellenmelidir.

**5. Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?**

Ödeme işlemlerinin ayrı bir sınıfta bulunması sorumlulukların birbirinden ayrılmasını sağlar. Sipariş yönetimi ile ödeme işlemleri farklı görevlerdir. Payment sınıfı ödeme yöntemlerini, ödeme tutarını ve ödeme durumunu yönetir. Böylece ödeme sisteminde değişiklik yapılması diğer sınıfları daha az etkiler.

**6. Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?**

Hayır, ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı değişmemelidir. Çünkü sipariş oluşturulduğu sırada geçerli olan fiyat kayıt altına alınmalıdır. Bu nedenle OrderItem sınıfında sipariş anındaki ürün fiyatı ayrıca saklanır. Böylece geçmiş siparişlerin toplam tutarı korunur.

## 6. Ek Görev (Opsiyonel): İndirim Kuponu
<!-- Hangi sınıfları değiştirirdiniz / eklerdiniz? Neden? -->
