# ASP.NET Core MVC Complete Model Structure 🚀

Tüm model yapısı, standart kolon sıralaması, ilişkileri, configuration'ları ve business logic'leri ile birlikte.

## 📋 İçindekiler

- [Temel Entity Yapısı](#-temel-entity-yapısı)
- [Kullanıcı ve Kimlik Modelleri](#-kullanıcı-ve-kimlik-modelleri)
- [Kategori ve Ürün Modelleri](#-kategori-ve-ürün-modelleri)
- [Sipariş ve Ödeme Modelleri](#-sipariş-ve-ödeme-modelleri)
- [Adres ve Lokasyon Modelleri](#-adres-ve-lokasyon-modelleri)
- [Yorum ve Derecelendirme Modelleri](#-yorum-ve-derecelendirme-modelleri)
- [Sepet ve Favori Modelleri](#-sepet-ve-favori-modelleri)
- [Entity Configuration](#-entity-configuration)
- [ViewModeller](#-viewmodeller)
- [DTO'lar](#-dtolar)
- [Enums ve Constants](#-enums-ve-constants)
- [DbContext](#-dbcontext)

## 🏗️ Temel Entity Yapısı

### Base Entity ve Interface'ler
```csharp
public interface IAuditable
{
    DateTime CreatedAt { get; set; }
    string CreatedById { get; set; }
    DateTime? UpdatedAt { get; set; }
    string UpdatedById { get; set; }
    DateTime? DeletedAt { get; set; }
    string DeletedById { get; set; }
    bool IsActive { get; set; }
}

public interface ISoftDelete
{
    DateTime? DeletedAt { get; set; }
    string DeletedById { get; set; }
    bool IsDeleted => DeletedAt.HasValue;
}

public abstract class BaseEntity : IAuditable, ISoftDelete
{
    // STANDART KOLON SIRALAMASI
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public DateTime? DeletedAt { get; set; }
    public string CreatedById { get; set; }
    public string UpdatedById { get; set; }
    public string DeletedById { get; set; }
    public bool IsActive { get; set; } = true;

    // Navigation Properties - Base
    public virtual ApplicationUser CreatedBy { get; set; }
    public virtual ApplicationUser UpdatedBy { get; set; }
    public virtual ApplicationUser DeletedBy { get; set; }

    // Computed Properties
    public bool IsDeleted => DeletedAt.HasValue;
}

// Sadece audit gerektiren entity'ler için
public abstract class AuditableEntity : BaseEntity
{
    // BaseEntity'den tüm property'leri miras alır
}
```

## 👥 Kullanıcı ve Kimlik Modelleri

### Identity Modelleri
```csharp
public class ApplicationUser : IdentityUser
{
    // STANDART KOLON SIRALAMASI (IdentityUser'dan sonra)
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public DateTime? DeletedAt { get; set; }
    public string CreatedById { get; set; }
    public string UpdatedById { get; set; }
    public string DeletedById { get; set; }
    public bool IsActive { get; set; } = true;

    // Personal Information
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string FullName => $"{FirstName} {LastName}";
    public DateTime? BirthDate { get; set; }
    public Gender? Gender { get; set; }
    public string ProfilePicture { get; set; }

    // Address Information
    public string Address { get; set; }
    public int? CityId { get; set; }
    public int? DistrictId { get; set; }
    public string PostalCode { get; set; }

    // System Fields
    public DateTime? LastLoginDate { get; set; }
    public string TimeZone { get; set; }
    public string Language { get; set; } = "tr-TR";

    // Navigation Properties - Base
    public virtual ApplicationUser CreatedBy { get; set; }
    public virtual ApplicationUser UpdatedBy { get; set; }
    public virtual ApplicationUser DeletedBy { get; set; }

    // Navigation Properties - Custom
    public virtual City City { get; set; }
    public virtual District District { get; set; }
    public virtual ICollection<UserAddress> UserAddresses { get; set; } = new HashSet<UserAddress>();
    public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
    public virtual ICollection<ProductReview> ProductReviews { get; set; } = new HashSet<ProductReview>();
    public virtual ICollection<ShoppingCart> ShoppingCarts { get; set; } = new HashSet<ShoppingCart>();
    public virtual ICollection<Wishlist> Wishlists { get; set; } = new HashSet<Wishlist>();
    public virtual ICollection<PaymentMethod> PaymentMethods { get; set; } = new HashSet<PaymentMethod>();
}

public class ApplicationRole : IdentityRole
{
    // STANDART KOLON SIRALAMASI
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public DateTime? DeletedAt { get; set; }
    public string CreatedById { get; set; }
    public string UpdatedById { get; set; }
    public string DeletedById { get; set; }
    public bool IsActive { get; set; } = true;

    // Custom Properties
    public string Description { get; set; }
    public bool IsSystemRole { get; set; } = false;

    // Navigation Properties
    public virtual ICollection<RolePermission> RolePermissions { get; set; } = new HashSet<RolePermission>();
}

public class RolePermission : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string RoleId { get; set; }
    public string Permission { get; set; }
    public DateTime GrantedAt { get; set; } = DateTime.UtcNow;
    public string GrantedById { get; set; }

    // Navigation Properties
    public virtual ApplicationRole Role { get; set; }
    public virtual ApplicationUser GrantedBy { get; set; }
}
```

### User Address Model
```csharp
public class UserAddress : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string UserId { get; set; }
    public string Title { get; set; } // Ev, İş, vb.
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Email { get; set; }
    public string PhoneNumber { get; set; }
    public string IdentityNumber { get; set; } // TC Kimlik No
    public int CityId { get; set; }
    public int DistrictId { get; set; }
    public string FullAddress { get; set; }
    public string PostalCode { get; set; }
    public bool IsDefault { get; set; }
    public AddressType AddressType { get; set; }

    // Navigation Properties
    public virtual ApplicationUser User { get; set; }
    public virtual City City { get; set; }
    public virtual District District { get; set; }
    public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
}
```

## 📦 Kategori ve Ürün Modelleri

### Kategori Modeli
```csharp
public class Category : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string Name { get; set; }
    public string Description { get; set; }
    public string Slug { get; set; }
    public string MetaTitle { get; set; }
    public string MetaDescription { get; set; }
    public string MetaKeywords { get; set; }
    public int? ParentCategoryId { get; set; }
    public int DisplayOrder { get; set; }
    public string ImageUrl { get; set; }
    public string IconClass { get; set; }
    public bool ShowOnHomepage { get; set; }
    public bool IncludeInTopMenu { get; set; }

    // Navigation Properties - Self Referencing
    public virtual Category ParentCategory { get; set; }
    public virtual ICollection<Category> SubCategories { get; set; } = new HashSet<Category>();

    // Navigation Properties - Products
    public virtual ICollection<Product> Products { get; set; } = new HashSet<Product>();

    // Computed Properties
    public string FullPath => ParentCategory != null ? 
        $"{ParentCategory.FullPath} > {Name}" : Name;

    // Methods
    public bool HasSubCategories() => SubCategories?.Any(c => c.IsActive && !c.IsDeleted) == true;
    public int GetProductCount() => Products?.Count(p => p.IsActive && !p.IsDeleted) ?? 0;
}
```

### Marka Modeli
```csharp
public class Brand : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string Name { get; set; }
    public string Description { get; set; }
    public string Slug { get; set; }
    public string Website { get; set; }
    public string LogoUrl { get; set; }
    public bool IsFeatured { get; set; }
    public int DisplayOrder { get; set; }

    // Navigation Properties
    public virtual ICollection<Product> Products { get; set; } = new HashSet<Product>();
}
```

### Ürün Modeli
```csharp
public class Product : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string Name { get; set; }
    public string ShortDescription { get; set; }
    public string FullDescription { get; set; }
    public string Sku { get; set; } // Stock Keeping Unit
    public string Gtin { get; set; } // Global Trade Item Number
    public string Slug { get; set; }
    
    // Pricing
    public decimal Price { get; set; }
    public decimal? OldPrice { get; set; }
    public decimal? Cost { get; set; }
    public decimal? SpecialPrice { get; set; }
    public DateTime? SpecialPriceStartDate { get; set; }
    public DateTime? SpecialPriceEndDate { get; set; }
    
    // Inventory
    public int StockQuantity { get; set; }
    public int MinStockQuantity { get; set; }
    public int LowStockActivityId { get; set; }
    public int NotifyAdminForQuantityBelow { get; set; }
    public bool DisableBuyButton { get; set; }
    public bool DisableWishlistButton { get; set; }
    public bool CallForPrice { get; set; }
    
    // Shipping
    public decimal Weight { get; set; }
    public decimal Length { get; set; }
    public decimal Width { get; set; }
    public decimal Height { get; set; }
    
    // SEO
    public string MetaTitle { get; set; }
    public string MetaDescription { get; set; }
    public string MetaKeywords { get; set; }
    
    // Flags
    public bool IsFeatured { get; set; }
    public bool IsFreeShipping { get; set; }
    public bool IsGiftCard { get; set; }
    public bool Downloadable { get; set; }
    public bool ShipEnabled { get; set; }
    
    // Relations
    public int CategoryId { get; set; }
    public int? BrandId { get; set; }
    public int? TaxClassId { get; set; }
    
    // Navigation Properties
    public virtual Category Category { get; set; }
    public virtual Brand Brand { get; set; }
    public virtual TaxClass TaxClass { get; set; }
    public virtual ICollection<ProductImage> ProductImages { get; set; } = new HashSet<ProductImage>();
    public virtual ICollection<ProductAttribute> ProductAttributes { get; set; } = new HashSet<ProductAttribute>();
    public virtual ICollection<ProductReview> ProductReviews { get; set; } = new HashSet<ProductReview>();
    public virtual ICollection<ProductTag> ProductTags { get; set; } = new HashSet<ProductTag>();
    public virtual ICollection<ShoppingCart> ShoppingCarts { get; set; } = new HashSet<ShoppingCart>();
    public virtual ICollection<Wishlist> Wishlists { get; set; } = new HashSet<Wishlist>();
    public virtual ICollection<OrderItem> OrderItems { get; set; } = new HashSet<OrderItem>();

    // Computed Properties
    public decimal DiscountPercentage => OldPrice.HasValue && OldPrice.Value > 0 ? 
        ((OldPrice.Value - Price) / OldPrice.Value) * 100 : 0;
    
    public bool IsOnSale => SpecialPrice.HasValue && 
        (!SpecialPriceStartDate.HasValue || SpecialPriceStartDate.Value <= DateTime.Now) &&
        (!SpecialPriceEndDate.HasValue || SpecialPriceEndDate.Value >= DateTime.Now);
    
    public decimal FinalPrice => IsOnSale ? SpecialPrice.Value : Price;
    
    public bool InStock => StockQuantity > 0 && !DisableBuyButton && IsActive && !IsDeleted;
    
    public double AverageRating => ProductReviews?
        .Where(r => r.IsApproved && r.IsActive && !r.IsDeleted)
        .Average(r => (double?)r.Rating) ?? 0;
    
    public int ReviewCount => ProductReviews?
        .Count(r => r.IsApproved && r.IsActive && !r.IsDeleted) ?? 0;

    // Methods
    public void ReduceStock(int quantity)
    {
        if (quantity <= 0)
            throw new ArgumentException("Quantity must be greater than zero");
            
        if (StockQuantity < quantity)
            throw new InvalidOperationException("Insufficient stock");
            
        StockQuantity -= quantity;
        UpdatedAt = DateTime.UtcNow;
    }
    
    public void IncreaseStock(int quantity)
    {
        if (quantity <= 0)
            throw new ArgumentException("Quantity must be greater than zero");
            
        StockQuantity += quantity;
        UpdatedAt = DateTime.UtcNow;
    }
    
    public bool CanAddToCart(int quantity = 1)
    {
        return InStock && StockQuantity >= quantity && !DisableBuyButton && !CallForPrice;
    }
}
```

### Ürün Görsel Modeli
```csharp
public class ProductImage : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int ProductId { get; set; }
    public string ImageUrl { get; set; }
    public string ThumbnailUrl { get; set; }
    public string AltText { get; set; }
    public string Title { get; set; }
    public int DisplayOrder { get; set; }
    public bool IsMainImage { get; set; }

    // Navigation Properties
    public virtual Product Product { get; set; }
}
```

### Ürün Attribute Modeli
```csharp
public class ProductAttribute : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string Name { get; set; }
    public string Description { get; set; }
    
    // Navigation Properties
    public virtual ICollection<ProductAttributeValue> ProductAttributeValues { get; set; } = new HashSet<ProductAttributeValue>();
}

public class ProductAttributeValue : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int ProductAttributeId { get; set; }
    public string Value { get; set; }
    public string ColorSquaresRgb { get; set; } // Renk seçenekleri için
    public decimal PriceAdjustment { get; set; }
    public int DisplayOrder { get; set; }

    // Navigation Properties
    public virtual ProductAttribute ProductAttribute { get; set; }
    public virtual ICollection<ProductProductAttributeValue> ProductProductAttributeValues { get; set; } = new HashSet<ProductProductAttributeValue>();
}

// Many-to-Many Junction Table
public class ProductProductAttributeValue : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int ProductId { get; set; }
    public int ProductAttributeValueId { get; set; }
    public decimal? PriceAdjustment { get; set; }
    public int Quantity { get; set; }

    // Navigation Properties
    public virtual Product Product { get; set; }
    public virtual ProductAttributeValue ProductAttributeValue { get; set; }
}
```

### Ürün Tag Modeli
```csharp
public class ProductTag : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string Name { get; set; }
    public string Slug { get; set; }
    public int ProductCount { get; set; }

    // Navigation Properties
    public virtual ICollection<Product> Products { get; set; } = new HashSet<Product>();
}
```

## 🛒 Sipariş ve Ödeme Modelleri

### Sipariş Modeli
```csharp
public class Order : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    // Order Information
    public string OrderNumber { get; set; }
    public OrderStatus OrderStatus { get; set; }
    public PaymentStatus PaymentStatus { get; set; }
    public ShippingStatus ShippingStatus { get; set; }
    
    // Customer Information
    public string CustomerId { get; set; }
    public string CustomerEmail { get; set; }
    public string CustomerPhone { get; set; }
    public string CustomerIp { get; set; }
    
    // Billing Address
    public int BillingAddressId { get; set; }
    
    // Shipping Address
    public int? ShippingAddressId { get; set; }
    public bool ShippingAddressSameAsBilling { get; set; }
    
    // Pricing
    public decimal OrderSubtotal { get; set; }
    public decimal OrderShipping { get; set; }
    public decimal OrderTax { get; set; }
    public decimal OrderDiscount { get; set; }
    public decimal OrderTotal { get; set; }
    public string CurrencyCode { get; set; } = "TRY";
    public decimal CurrencyRate { get; set; } = 1;
    
    // Payment
    public int? PaymentMethodId { get; set; }
    public string PaymentMethodSystemName { get; set; }
    public DateTime? PaidDate { get; set; }
    
    // Shipping
    public string ShippingMethod { get; set; }
    public decimal ShippingRate { get; set; }
    public DateTime? ShippedDate { get; set; }
    public string TrackingNumber { get; set; }
    
    // Notes
    public string CustomerOrderComment { get; set; }
    public string AdminComment { get; set; }
    
    // Navigation Properties
    public virtual ApplicationUser Customer { get; set; }
    public virtual UserAddress BillingAddress { get; set; }
    public virtual UserAddress ShippingAddress { get; set; }
    public virtual PaymentMethod PaymentMethod { get; set; }
    public virtual ICollection<OrderItem> OrderItems { get; set; } = new HashSet<OrderItem>();
    public virtual ICollection<OrderNote> OrderNotes { get; set; } = new HashSet<OrderNote>();
    public virtual ICollection<Shipment> Shipments { get; set; } = new HashSet<Shipment>();

    // Computed Properties
    public string FormattedOrderTotal => $"{OrderTotal:0.00} {CurrencyCode}";
    
    public bool CanCancel => OrderStatus == OrderStatus.Pending || 
                           OrderStatus == OrderStatus.Processing;
    
    public bool CanReturn => OrderStatus == OrderStatus.Complete && 
                           ShippedDate.HasValue && 
                           ShippedDate.Value.AddDays(14) >= DateTime.Now;

    // Methods
    public void AddOrderNote(string note, bool displayToCustomer = false, string addedByUserId = null)
    {
        OrderNotes.Add(new OrderNote
        {
            Note = note,
            DisplayToCustomer = displayToCustomer,
            CreatedById = addedByUserId,
            CreatedAt = DateTime.UtcNow
        });
    }
    
    public decimal CalculateOrderTotal()
    {
        var itemsTotal = OrderItems.Sum(oi => oi.Price * oi.Quantity);
        return itemsTotal + OrderShipping + OrderTax - OrderDiscount;
    }
}
```

### Sipariş Kalemi Modeli
```csharp
public class OrderItem : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public string ProductName { get; set; } // Snapshot of product name at time of order
    public string Sku { get; set; } // Snapshot of SKU
    public decimal Price { get; set; } // Snapshot of price
    public int Quantity { get; set; }
    public decimal Discount { get; set; }
    public decimal Tax { get; set; }
    public decimal Total => (Price * Quantity) - Discount + Tax;
    
    // Downloadable products
    public string DownloadUrl { get; set; }
    public int? DownloadCount { get; set; }
    public int? MaxDownloadCount { get; set; }
    public DateTime? DownloadExpirationDate { get; set; }
    
    // Navigation Properties
    public virtual Order Order { get; set; }
    public virtual Product Product { get; set; }

    // Methods
    public bool CanDownload()
    {
        if (string.IsNullOrEmpty(DownloadUrl))
            return false;
            
        if (DownloadExpirationDate.HasValue && DownloadExpirationDate.Value < DateTime.Now)
            return false;
            
        if (MaxDownloadCount.HasValue && DownloadCount >= MaxDownloadCount)
            return false;
            
        return true;
    }
}
```

### Sipariş Notu Modeli
```csharp
public class OrderNote : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int OrderId { get; set; }
    public string Note { get; set; }
    public bool DisplayToCustomer { get; set; }

    // Navigation Properties
    public virtual Order Order { get; set; }
}
```

### Ödeme Yöntemi Modeli
```csharp
public class PaymentMethod : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string UserId { get; set; }
    public string Name { get; set; }
    public string SystemName { get; set; } // stripe, paypal, etc.
    public string Description { get; set; }
    public PaymentMethodType Type { get; set; }
    
    // Credit Card Information (encrypted)
    public string CardHolderName { get; set; }
    public string CardNumber { get; set; } // Last 4 digits only
    public string ExpiryMonth { get; set; }
    public string ExpiryYear { get; set; }
    public string CVV { get; set; } // Never stored in plain text
    public bool IsDefault { get; set; }
    
    // Navigation Properties
    public virtual ApplicationUser User { get; set; }
    public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();
}
```

### Kargo Modeli
```csharp
public class Shipment : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int OrderId { get; set; }
    public string TrackingNumber { get; set; }
    public string ShippingCompany { get; set; }
    public decimal TotalWeight { get; set; }
    public DateTime? ShippedDate { get; set; }
    public DateTime? DeliveryDate { get; set; }
    public string AdminComment { get; set; }

    // Navigation Properties
    public virtual Order Order { get; set; }
    public virtual ICollection<ShipmentItem> ShipmentItems { get; set; } = new HashSet<ShipmentItem>();
}

public class ShipmentItem : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int ShipmentId { get; set; }
    public int OrderItemId { get; set; }
    public int Quantity { get; set; }

    // Navigation Properties
    public virtual Shipment Shipment { get; set; }
    public virtual OrderItem OrderItem { get; set; }
}
```

## 📍 Adres ve Lokasyon Modelleri

### Lokasyon Modelleri
```csharp
public class Country : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string Name { get; set; }
    public string Code { get; set; } // TR, US, etc.
    public string PhoneCode { get; set; } // +90, +1, etc.
    public string CurrencyCode { get; set; } // TRY, USD, etc.
    public string CurrencySymbol { get; set; } // ₺, $, etc.
    public bool Published { get; set; } = true;
    public int DisplayOrder { get; set; }

    // Navigation Properties
    public virtual ICollection<City> Cities { get; set; } = new HashSet<City>();
}

public class City : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int CountryId { get; set; }
    public string Name { get; set; }
    public string Code { get; set; } // Plate code
    public int DisplayOrder { get; set; }

    // Navigation Properties
    public virtual Country Country { get; set; }
    public virtual ICollection<District> Districts { get; set; } = new HashSet<District>();
    public virtual ICollection<ApplicationUser> Users { get; set; } = new HashSet<ApplicationUser>();
    public virtual ICollection<UserAddress> UserAddresses { get; set; } = new HashSet<UserAddress>();
}

public class District : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int CityId { get; set; }
    public string Name { get; set; }
    public string PostalCode { get; set; }
    public int DisplayOrder { get; set; }

    // Navigation Properties
    public virtual City City { get; set; }
    public virtual ICollection<ApplicationUser> Users { get; set; } = new HashSet<ApplicationUser>();
    public virtual ICollection<UserAddress> UserAddresses { get; set; } = new HashSet<UserAddress>();
}
```

## ⭐ Yorum ve Derecelendirme Modelleri

### Ürün Yorum Modeli
```csharp
public class ProductReview : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public int ProductId { get; set; }
    public string CustomerId { get; set; }
    public string Title { get; set; }
    public string ReviewText { get; set; }
    public int Rating { get; set; } // 1-5
    public bool IsApproved { get; set; }
    public bool HelpfulYesTotal { get; set; }
    public bool HelpfulNoTotal { get; set; }
    
    // Admin responses
    public string AdminReply { get; set; }
    public DateTime? AdminReplyDate { get; set; }
    public string RepliedById { get; set; }

    // Navigation Properties
    public virtual Product Product { get; set; }
    public virtual ApplicationUser Customer { get; set; }
    public virtual ApplicationUser RepliedBy { get; set; }

    // Computed Properties
    public int Helpfulness => HelpfulYesTotal - HelpfulNoTotal;
    
    public string StarRating
    {
        get
        {
            return Rating switch
            {
                1 => "★☆☆☆☆",
                2 => "★★☆☆☆",
                3 => "★★★☆☆",
                4 => "★★★★☆",
                5 => "★★★★★",
                _ => "☆☆☆☆☆"
            };
        }
    }

    // Methods
    public bool CanEdit(string userId)
    {
        return CustomerId == userId && CreatedAt.AddHours(24) > DateTime.UtcNow;
    }
}
```

## 🛍️ Sepet ve Favori Modelleri

### Alışveriş Sepeti Modeli
```csharp
public class ShoppingCart : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string UserId { get; set; }
    public int ProductId { get; set; }
    public int Quantity { get; set; }
    
    // Attributes
    public string AttributesXml { get; set; } // JSON serialized attributes
    public decimal CustomerEnteredPrice { get; set; } // For gift cards

    // Navigation Properties
    public virtual ApplicationUser User { get; set; }
    public virtual Product Product { get; set; }

    // Computed Properties
    public decimal LineTotal => (CustomerEnteredPrice > 0 ? CustomerEnteredPrice : Product.Price) * Quantity;
    
    public bool IsGiftCard => Product?.IsGiftCard == true;

    // Methods
    public void UpdateQuantity(int newQuantity)
    {
        if (newQuantity <= 0)
            throw new ArgumentException("Quantity must be greater than zero");
            
        Quantity = newQuantity;
        UpdatedAt = DateTime.UtcNow;
    }
    
    public Dictionary<string, string> GetAttributes()
    {
        if (string.IsNullOrEmpty(AttributesXml))
            return new Dictionary<string, string>();
            
        return System.Text.Json.JsonSerializer.Deserialize<Dictionary<string, string>>(AttributesXml);
    }
    
    public void SetAttributes(Dictionary<string, string> attributes)
    {
        AttributesXml = System.Text.Json.JsonSerializer.Serialize(attributes);
    }
}
```

### Favori Listesi Modeli
```csharp
public class Wishlist : BaseEntity
{
    // STANDART KOLON SIRALAMASI (BaseEntity'den geliyor)

    // Custom Properties
    public string UserId { get; set; }
    public int ProductId { get; set; }
    public string Notes { get; set; }

    // Navigation Properties
    public virtual ApplicationUser User { get; set; }
    public virtual Product Product { get; set; }
}
```

## ⚙️ Entity Configuration

### BaseEntity Configuration
```csharp
public class BaseEntityConfiguration<T> : IEntityTypeConfiguration<T> where T : BaseEntity
{
    public virtual void Configure(EntityTypeBuilder<T> builder)
    {
        // Primary Key
        builder.HasKey(e => e.Id);

        // STANDART KOLON SIRALAMASI Configuration
        builder.Property(e => e.Id)
            .ValueGeneratedOnAdd();

        builder.Property(e => e.CreatedAt)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        builder.Property(e => e.UpdatedAt)
            .IsRequired(false);

        builder.Property(e => e.DeletedAt)
            .IsRequired(false);

        builder.Property(e => e.CreatedById)
            .HasMaxLength(450)
            .IsRequired(false);

        builder.Property(e => e.UpdatedById)
            .HasMaxLength(450)
            .IsRequired(false);

        builder.Property(e => e.DeletedById)
            .HasMaxLength(450)
            .IsRequired(false);

        builder.Property(e => e.IsActive)
            .IsRequired()
            .HasDefaultValue(true);

        // Indexes
        builder.HasIndex(e => e.CreatedAt);
        builder.HasIndex(e => e.UpdatedAt);
        builder.HasIndex(e => e.IsActive);
        builder.HasIndex(e => e.CreatedById);
        
        // Query Filter for Soft Delete
        builder.HasQueryFilter(e => !e.IsDeleted);

        // Relationships for Audit Fields
        builder.HasOne(e => e.CreatedBy)
            .WithMany()
            .HasForeignKey(e => e.CreatedById)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasOne(e => e.UpdatedBy)
            .WithMany()
            .HasForeignKey(e => e.UpdatedById)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasOne(e => e.DeletedBy)
            .WithMany()
            .HasForeignKey(e => e.DeletedById)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

### ApplicationUser Configuration
```csharp
public class ApplicationUserConfiguration : IEntityTypeConfiguration<ApplicationUser>
{
    public void Configure(EntityTypeBuilder<ApplicationUser> builder)
    {
        // Table name
        builder.ToTable("Users");

        // Base Configuration
        new BaseEntityConfiguration<ApplicationUser>().Configure(builder);

        // Properties
        builder.Property(u => u.FirstName)
            .HasMaxLength(50)
            .IsRequired();

        builder.Property(u => u.LastName)
            .HasMaxLength(50)
            .IsRequired();

        builder.Property(u => u.ProfilePicture)
            .HasMaxLength(500);

        builder.Property(u => u.Address)
            .HasMaxLength(500);

        builder.Property(u => u.PostalCode)
            .HasMaxLength(10);

        builder.Property(u => u.TimeZone)
            .HasMaxLength(50);

        builder.Property(u => u.Language)
            .HasMaxLength(10)
            .HasDefaultValue("tr-TR");

        builder.Property(u => u.LastLoginDate)
            .IsRequired(false);

        // Indexes
        builder.HasIndex(u => u.Email).IsUnique();
        builder.HasIndex(u => u.UserName).IsUnique();
        builder.HasIndex(u => new { u.FirstName, u.LastName });
        builder.HasIndex(u => u.CityId);
        builder.HasIndex(u => u.DistrictId);

        // Relationships
        builder.HasOne(u => u.City)
            .WithMany(c => c.Users)
            .HasForeignKey(u => u.CityId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasOne(u => u.District)
            .WithMany(d => d.Users)
            .HasForeignKey(u => u.DistrictId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasMany(u => u.UserAddresses)
            .WithOne(ua => ua.User)
            .HasForeignKey(ua => ua.UserId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.HasMany(u => u.Orders)
            .WithOne(o => o.Customer)
            .HasForeignKey(o => o.CustomerId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

### Category Configuration
```csharp
public class CategoryConfiguration : IEntityTypeConfiguration<Category>
{
    public void Configure(EntityTypeBuilder<Category> builder)
    {
        builder.ToTable("Categories");

        // Base Configuration
        new BaseEntityConfiguration<Category>().Configure(builder);

        // Properties
        builder.Property(c => c.Name)
            .HasMaxLength(100)
            .IsRequired();

        builder.Property(c => c.Description)
            .HasMaxLength(500);

        builder.Property(c => c.Slug)
            .HasMaxLength(100)
            .IsRequired();

        builder.Property(c => c.MetaTitle)
            .HasMaxLength(100);

        builder.Property(c => c.MetaDescription)
            .HasMaxLength(200);

        builder.Property(c => c.MetaKeywords)
            .HasMaxLength(200);

        builder.Property(c => c.ImageUrl)
            .HasMaxLength(500);

        builder.Property(c => c.IconClass)
            .HasMaxLength(50);

        // Indexes
        builder.HasIndex(c => c.Slug).IsUnique();
        builder.HasIndex(c => c.ParentCategoryId);
        builder.HasIndex(c => c.DisplayOrder);
        builder.HasIndex(c => new { c.IsActive, c.ShowOnHomepage });

        // Relationships
        builder.HasOne(c => c.ParentCategory)
            .WithMany(c => c.SubCategories)
            .HasForeignKey(c => c.ParentCategoryId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasMany(c => c.Products)
            .WithOne(p => p.Category)
            .HasForeignKey(p => p.CategoryId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

### Product Configuration
```csharp
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.ToTable("Products");

        // Base Configuration
        new BaseEntityConfiguration<Product>().Configure(builder);

        // Properties
        builder.Property(p => p.Name)
            .HasMaxLength(200)
            .IsRequired();

        builder.Property(p => p.ShortDescription)
            .HasMaxLength(500);

        builder.Property(p => p.FullDescription)
            .HasColumnType("ntext");

        builder.Property(p => p.Sku)
            .HasMaxLength(100)
            .IsRequired();

        builder.Property(p => p.Gtin)
            .HasMaxLength(50);

        builder.Property(p => p.Slug)
            .HasMaxLength(200)
            .IsRequired();

        builder.Property(p => p.Price)
            .HasColumnType("decimal(18,2)")
            .IsRequired();

        builder.Property(p => p.OldPrice)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.Cost)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.SpecialPrice)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.Weight)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.Length)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.Width)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.Height)
            .HasColumnType("decimal(18,2)");

        builder.Property(p => p.MetaTitle)
            .HasMaxLength(200);

        builder.Property(p => p.MetaDescription)
            .HasMaxLength(500);

        builder.Property(p => p.MetaKeywords)
            .HasMaxLength(500);

        // Indexes
        builder.HasIndex(p => p.Sku).IsUnique();
        builder.HasIndex(p => p.Slug).IsUnique();
        builder.HasIndex(p => p.CategoryId);
        builder.HasIndex(p => p.BrandId);
        builder.HasIndex(p => new { p.IsActive, p.IsFeatured });
        builder.HasIndex(p => new { p.IsActive, p.StockQuantity });
        builder.HasIndex(p => p.CreatedAt);

        // Relationships
        builder.HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasOne(p => p.Brand)
            .WithMany(b => b.Products)
            .HasForeignKey(p => p.BrandId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasOne(p => p.TaxClass)
            .WithMany()
            .HasForeignKey(p => p.TaxClassId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasMany(p => p.ProductImages)
            .WithOne(pi => pi.Product)
            .HasForeignKey(pi => pi.ProductId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

## 🎨 ViewModeller

### Account ViewModeller
```csharp
public class LoginViewModel
{
    [Required(ErrorMessage = "E-posta adresi zorunludur")]
    [EmailAddress(ErrorMessage = "Geçerli bir e-posta adresi giriniz")]
    [Display(Name = "E-posta")]
    public string Email { get; set; }

    [Required(ErrorMessage = "Şifre zorunludur")]
    [DataType(DataType.Password)]
    [Display(Name = "Şifre")]
    public string Password { get; set; }

    [Display(Name = "Beni hatırla")]
    public bool RememberMe { get; set; }

    public string ReturnUrl { get; set; }
}

public class RegisterViewModel
{
    [Required(ErrorMessage = "Ad zorunludur")]
    [StringLength(50, ErrorMessage = "Ad en fazla 50 karakter olabilir")]
    [Display(Name = "Ad")]
    public string FirstName { get; set; }

    [Required(ErrorMessage = "Soyad zorunludur")]
    [StringLength(50, ErrorMessage = "Soyad en fazla 50 karakter olabilir")]
    [Display(Name = "Soyad")]
    public string LastName { get; set; }

    [Required(ErrorMessage = "E-posta adresi zorunludur")]
    [EmailAddress(ErrorMessage = "Geçerli bir e-posta adresi giriniz")]
    [Display(Name = "E-posta")]
    public string Email { get; set; }

    [Required(ErrorMessage = "Şifre zorunludur")]
    [StringLength(100, ErrorMessage = "Şifre en az {2} ve en fazla {1} karakter olmalıdır", MinimumLength = 6)]
    [DataType(DataType.Password)]
    [Display(Name = "Şifre")]
    public string Password { get; set; }

    [DataType(DataType.Password)]
    [Display(Name = "Şifre Tekrar")]
    [Compare("Password", ErrorMessage = "Şifreler uyuşmuyor")]
    public string ConfirmPassword { get; set; }

    [Required(ErrorMessage = "Telefon numarası zorunludur")]
    [Phone(ErrorMessage = "Geçerli bir telefon numarası giriniz")]
    [Display(Name = "Telefon")]
    public string PhoneNumber { get; set; }

    [Range(typeof(bool), "true", "true", ErrorMessage = "Kullanım koşullarını kabul etmelisiniz")]
    [Display(Name = "Kullanım koşullarını kabul ediyorum")]
    public bool AcceptTerms { get; set; }
}
```

## 🎭 Enums ve Constants

### Enums
```csharp
public enum Gender
{
    [Display(Name = "Belirtilmemiş")]
    NotSpecified = 0,
    
    [Display(Name = "Erkek")]
    Male = 1,
    
    [Display(Name = "Kadın")]
    Female = 2
}

public enum OrderStatus
{
    [Display(Name = "Beklemede")]
    Pending = 10,
    
    [Display(Name = "İşleniyor")]
    Processing = 20,
    
    [Display(Name = "Tamamlandı")]
    Complete = 30,
    
    [Display(Name = "İptal Edildi")]
    Cancelled = 40,
    
    [Display(Name = "İade Edildi")]
    Refunded = 50
}

public enum PaymentStatus
{
    [Display(Name = "Beklemede")]
    Pending = 10,
    
    [Display(Name = "Ödendi")]
    Paid = 20,
    
    [Display(Name = "İade Edildi")]
    Refunded = 30,
    
    [Display(Name = "İptal Edildi")]
    Voided = 40
}

public enum ShippingStatus
{
    [Display(Name = "Kargolanmadı")]
    NotShipped = 10,
    
    [Display(Name = "Kargolandı")]
    Shipped = 20,
    
    [Display(Name = "Teslim Edildi")]
    Delivered = 30
}

public enum AddressType
{
    [Display(Name = "Ev")]
    Home = 1,
    
    [Display(Name = "İş")]
    Work = 2,
    
    [Display(Name = "Diğer")]
    Other = 3
}

public enum PaymentMethodType
{
    [Display(Name = "Kredi Kartı")]
    CreditCard = 1,
    
    [Display(Name = "Banka Havalesi")]
    BankTransfer = 2,
    
    [Display(Name = "Kapıda Ödeme")]
    CashOnDelivery = 3
}
```

### Constants
```csharp
public static class AppConstants
{
    public static class Roles
    {
        public const string Admin = "Admin";
        public const string Customer = "Customer";
        public const string ProductManager = "ProductManager";
        public const string OrderManager = "OrderManager";
    }

    public static class Policies
    {
        public const string RequireAdmin = "RequireAdmin";
        public const string RequireCustomer = "RequireCustomer";
        public const string CanManageProducts = "CanManageProducts";
        public const string CanManageOrders = "CanManageOrders";
    }

    public static class CacheKeys
    {
        public const string Categories = "Categories";
        public const string FeaturedProducts = "FeaturedProducts";
        public const string ShoppingCart = "ShoppingCart_{0}";
        public const string ProductDetails = "ProductDetails_{0}";
    }

    public static class Settings
    {
        public const int DefaultPageSize = 12;
        public const int MaxShoppingCartItems = 100;
        public const int MaxWishlistItems = 50;
        public const decimal FreeShippingThreshold = 200.00m;
        public const decimal TaxRate = 0.18m; // %18 KDV
    }
}
```

## 🗄️ DbContext

### ApplicationDbContext
```csharp
public class ApplicationDbContext : IdentityDbContext<ApplicationUser, ApplicationRole, string>
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
    {
    }

    // DbSets - Tüm entity'ler BaseEntity'den türediği için DbSet'ler bu şekilde
    public DbSet<Category> Categories { get; set; }
    public DbSet<Brand> Brands { get; set; }
    public DbSet<Product> Products { get; set; }
    public DbSet<ProductImage> ProductImages { get; set; }
    public DbSet<ProductAttribute> ProductAttributes { get; set; }
    public DbSet<ProductAttributeValue> ProductAttributeValues { get; set; }
    public DbSet<ProductProductAttributeValue> ProductProductAttributeValues { get; set; }
    public DbSet<ProductTag> ProductTags { get; set; }
    public DbSet<ProductReview> ProductReviews { get; set; }
    
    public DbSet<Order> Orders { get; set; }
    public DbSet<OrderItem> OrderItems { get; set; }
    public DbSet<OrderNote> OrderNotes { get; set; }
    public DbSet<PaymentMethod> PaymentMethods { get; set; }
    public DbSet<Shipment> Shipments { get; set; }
    public DbSet<ShipmentItem> ShipmentItems { get; set; }
    
    public DbSet<UserAddress> UserAddresses { get; set; }
    public DbSet<Country> Countries { get; set; }
    public DbSet<City> Cities { get; set; }
    public DbSet<District> Districts { get; set; }
    
    public DbSet<ShoppingCart> ShoppingCarts { get; set; }
    public DbSet<Wishlist> Wishlists { get; set; }
    
    public DbSet<RolePermission> RolePermissions { get; set; }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);

        // Configurations
        builder.ApplyConfiguration(new ApplicationUserConfiguration());
        builder.ApplyConfiguration(new CategoryConfiguration());
        builder.ApplyConfiguration(new ProductConfiguration());
        builder.ApplyConfiguration(new OrderConfiguration());
        // Diğer configuration'ları buraya ekle

        // Many-to-Many Relationships
        builder.Entity<ProductProductAttributeValue>()
            .HasKey(ppav => new { ppav.ProductId, ppav.ProductAttributeValueId });

        builder.Entity<ProductProductAttributeValue>()
            .HasOne(ppav => ppav.Product)
            .WithMany(p => p.ProductProductAttributeValues)
            .HasForeignKey(ppav => ppav.ProductId);

        builder.Entity<ProductProductAttributeValue>()
            .HasOne(ppav => ppav.ProductAttributeValue)
            .WithMany(pav => pav.ProductProductAttributeValues)
            .HasForeignKey(ppav => ppav.ProductAttributeValueId);

        // Product - ProductTag Many-to-Many
        builder.Entity<Product>()
            .HasMany(p => p.ProductTags)
            .WithMany(pt => pt.Products)
            .UsingEntity<Dictionary<string, object>>(
                "ProductProductTag",
                j => j.HasOne<ProductTag>().WithMany().HasForeignKey("ProductTagId"),
                j => j.HasOne<Product>().WithMany().HasForeignKey("ProductId"),
                j => j.HasKey("ProductId", "ProductTagId"));

        // Seed Data
        SeedData(builder);
    }

    private void SeedData(ModelBuilder builder)
    {
        // Rol seed
        builder.Entity<ApplicationRole>().HasData(
            new ApplicationRole 
            { 
                Id = "1", 
                Name = "Admin", 
                NormalizedName = "ADMIN", 
                Description = "Sistem Yöneticisi",
                CreatedAt = DateTime.UtcNow,
                IsActive = true
            },
            new ApplicationRole 
            { 
                Id = "2", 
                Name = "Customer", 
                NormalizedName = "CUSTOMER", 
                Description = "Müşteri",
                CreatedAt = DateTime.UtcNow,
                IsActive = true
            }
        );

        // Ülke seed
        builder.Entity<Country>().HasData(
            new Country 
            { 
                Id = 1, 
                Name = "Türkiye", 
                Code = "TR", 
                PhoneCode = "+90", 
                CurrencyCode = "TRY", 
                CurrencySymbol = "₺", 
                DisplayOrder = 1,
                CreatedAt = DateTime.UtcNow,
                IsActive = true
            }
        );

        // Varsayılan kategori
        builder.Entity<Category>().HasData(
            new Category 
            { 
                Id = 1, 
                Name = "Genel", 
                Slug = "genel", 
                Description = "Genel Kategori",
                DisplayOrder = 1,
                CreatedAt = DateTime.UtcNow,
                IsActive = true
            }
        );
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        var entries = ChangeTracker.Entries()
            .Where(e => e.Entity is BaseEntity && (
                e.State == EntityState.Added || 
                e.State == EntityState.Modified ||
                e.State == EntityState.Deleted));

        foreach (var entry in entries)
        {
            var entity = (BaseEntity)entry.Entity;
            var now = DateTime.UtcNow;

            if (entry.State == EntityState.Added)
            {
                entity.CreatedAt = now;
                // CreatedById burada set edilebilir, current user context'ten alınarak
            }
            else if (entry.State == EntityState.Modified)
            {
                entity.UpdatedAt = now;
                // UpdatedById burada set edilebilir
            }
            else if (entry.State == EntityState.Deleted)
            {
                entry.State = EntityState.Modified;
                entity.DeletedAt = now;
                // DeletedById burada set edilebilir
            }
        }

        return await base.SaveChangesAsync(cancellationToken);
    }
}
```

---

## 🎯 Model Best Practices Özeti

1. **Standart Kolon Sıralaması**: Tüm entity'lerde aynı sıra (Id, CreatedAt, UpdatedAt, DeletedAt, CreatedBy, UpdatedBy, DeletedBy, IsActive)
2. **BaseEntity Kullanımı**: Tüm entity'ler BaseEntity'den türemeli
3. **Soft Delete**: IsDeleted yerine DeletedAt kontrolü
4. **Audit Fields**: Tüm entity'lerde created/updated/deleted tracking
5. **Interface Segregation**: IAuditable ve ISoftDelete interface'leri
6. **Generic Configuration**: BaseEntityConfiguration ile standart yapılandırma
7. **Computed Properties**: IsDeleted gibi hesaplanan property'ler
8. **Query Filters**: Global soft delete filtresi
9. **Navigation Properties**: Tüm ilişkiler eksiksiz tanımlı
10. **Data Consistency**: Tüm entity'lerde tutarlı kolon isimleri ve tipleri

---

**⭐ Bu kapsamlı model yapısı faydalı olduysa yıldız vermeyi unutmayın!**
