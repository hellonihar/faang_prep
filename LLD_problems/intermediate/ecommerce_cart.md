# E-Commerce Cart

## Requirements

- Browse products by category, search by name
- View product details: price, description, images, stock quantity
- Add items to cart with quantity
- Update quantity or remove items from cart
- Cart persists across sessions (user logged in)
- Apply coupon/discount on cart
- Calculate subtotal, taxes, shipping, total
- Inventory check at checkout — reserve items
- Guest cart → merge with user cart on login

## Core Classes

```
ECommerceSystem
 ├── catalog: Catalog
 ├── cartManager: CartManager
 ├── orderManager: OrderManager
 ├── inventoryService: InventoryService
 ├── pricingService: PricingService
 └── couponEngine: CouponEngine

Product
 ├── id: String
 ├── name: String
 ├── description: String
 ├── price: double
 ├── category: Category
 ├── images: List<String>
 ├── attributes: Map<String, String> (size, color, etc.)
 └── sku: String

Cart
 ├── id: String
 ├── userId: String
 ├── items: List<CartItem>
 ├── couponCode: String (nullable)
 ├── subtotal: double
 ├── discount: double
 ├── tax: double
 ├── shipping: double
 └── total: double

CartItem
 ├── product: Product
 ├── quantity: int
 ├── unitPrice: double (at time of add)
 └── getSubtotal(): double

CartManager
 ├── addItem(cartId, product, qty)
 ├── updateQuantity(cartId, itemId, qty)
 ├── removeItem(cartId, itemId)
 ├── applyCoupon(cartId, couponCode)
 ├── removeCoupon(cartId)
 ├── getCart(userId): Cart
 ├── mergeCarts(guestCartId, userId)
 └── clearCart(cartId)

InventoryService
 ├── stock: Map<String, int>
 ├── isAvailable(productId, qty): boolean
 ├── reserve(productId, qty): boolean
 ├── confirm(productId, qty)
 └── release(productId, qty)

PricingService
 ├── calculateSubtotal(items): double
 ├── calculateTax(subtotal, userLocation): double
 ├── calculateShipping(items, destination): double
 └── calculateTotal(subtotal, discount, tax, shipping): double

Coupon
 ├── code: String
 ├── type: CouponType (flat, percentage, buyXgetY, freeShipping)
 ├── value: double
 ├── minOrderValue: double
 ├── maxDiscount: double
 ├── validFrom: DateTime
 ├── validTo: DateTime
 └── usageLimit: int

CouponEngine
 ├── coupons: Map<String, Coupon>
 ├── validate(couponCode, cart): CouponResult
 └── apply(coupon, cart): Discount

Order
 ├── id: String
 ├── cart: CartSnapshot
 ├── user: User
 ├── status: OrderStatus (pending, confirmed, shipped, delivered, cancelled)
 ├── payment: Payment
 └── createdAt: DateTime
```

## Key Design Decisions

- Cart snapshots the state at order placement (unit prices don't change after adding to cart)
- Guest carts are stored in session/anonymous ID; merged on login (combine items, keep user's version for conflicts)
- Inventory reservation at checkout (not at add-to-cart) to avoid holding stock indefinitely
- Coupon engine validates eligibility before applying (min order, expiry, usage limit)
- Pricing calculation separated from cart — single responsibility
- `addItem` with stale price? Store `unitPrice` at time of add, re-query on checkout if needed

## Edge Cases

- Item goes out of stock after cart add → at checkout, inventory reservation fails, notify user
- Price changes after item added → user sees price at add time; at checkout, re-validate and inform if changed
- Coupon expired by checkout time → coupon invalidated, recalculate total
- Same product added twice → merge into single CartItem with combined quantity
- Exceeds max quantity per product → cap at max (e.g., 10 per order)
- Guest adds items → logs in → merge cart; if same product exists, keep higher quantity
- Checkout fails after inventory reserved → release reservation (timeout or explicit cancel)
