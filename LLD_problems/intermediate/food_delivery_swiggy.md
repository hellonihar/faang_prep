# Food Delivery (Swiggy/Zomato)

## Requirements

- Browse restaurants by location, cuisine, rating
- View menu with item details, customizations
- Add items to cart, place order
- Track order status: placed → confirmed → preparing → picked up → en route → delivered
- Assign delivery partner to order
- Real-time location tracking of delivery partner
- Rating/review for restaurant, delivery partner, food
- Payment: online (card/UPI/wallet) or COD
- Push notifications at each order stage

## Core Classes

```
FoodDeliverySystem
 ├── users: Map<String, User>
 ├── restaurants: Map<String, Restaurant>
 ├── orders: Map<String, Order>
 ├── searchEngine: SearchEngine
 ├── orderManager: OrderManager
 └── deliveryMatcher: DeliveryMatcher

User
 ├── id: String
 ├── name: String
 ├── contact: String
 ├── addresses: List<Address>
 ├── cart: Cart
 └── orderHistory: List<Order>

Restaurant
 ├── id: String
 ├── name: String
 ├── location: Location
 ├── cuisine: List<Cuisine>
 ├── menu: List<MenuItem>
 ├── rating: double
 ├── isOpen: boolean
 ├── preparationTime: int (minutes)
 └── operatingHours: TimeRange

MenuItem
 ├── id: String
 ├── name: String
 ├── description: String
 ├── price: double
 ├── category: String (appetizer, main, dessert, beverage)
 ├── customizations: List<Customization>
 └── isAvailable: boolean

Customization
 ├── name: String (e.g., Size, Spice Level)
 └── options: List<Option>

Cart
 ├── items: List<CartItem>
 ├── restaurantId: String
 ├── addItem(MenuItem, qty, customizations)
 ├── removeItem(itemId)
 ├── updateQuantity(itemId, qty)
 ├── getTotal(): double
 └── clear()

Order
 ├── id: String
 ├── user: User
 ├── restaurant: Restaurant
 ├── items: List<OrderItem>
 ├── deliveryAddress: Address
 ├── deliveryPartner: DeliveryPartner (nullable)
 ├── status: OrderStatus
 ├── totalAmount: double
 ├── payment: Payment
 ├── placedAt: DateTime
 ├── estimatedDelivery: DateTime
 └── statusHistory: List<StatusUpdate>

OrderStatus (enum):
 PLACED, CONFIRMED, PREPARING, READY, PICKED_UP, EN_ROUTE, DELIVERED, CANCELLED

DeliveryPartner
 ├── id: String
 ├── name: String
 ├── contact: String
 ├── vehicle: VehicleType (bike, scooter, bicycle)
 ├── location: Location (real-time)
 ├── status: DeliveryStatus (available, busy, offline)
 └── rating: double

DeliveryMatcher
 ├── findAvailablePartner(location, radius): List<DeliveryPartner>
 └── assignPartner(order, partners): DeliveryPartner
     └── Nearest partner with highest rating and least active orders

OrderManager
 ├── placeOrder(order)
 ├── updateStatus(orderId, newStatus)
 ├── cancelOrder(orderId)
 └── getOrderTimeline(orderId): List<StatusUpdate>

NotificationService
 ├── sendPushNotification(userId, message)
 ├── sendSMS(phone, message)
 └── notifyRestaurant(orderId)
```

## Key Design Decisions

- Cart is user-scoped and tied to a single restaurant — switching restaurants clears the cart
- Order status follows a state machine with allowed transitions (e.g., cannot go from PREPARING to PLACED)
- Delivery matching uses spatial index for nearby partners, assigns nearest available
- Real-time location updates via WebSocket (delivery partner → system → user)
- Restaurant preparation time affects estimated delivery calculation
- Notification service abstracts push, SMS, email — can be extended or swapped
- Rating is aggregate (average of all reviews), updated when review is submitted

## Edge Cases

- Restaurant closes after order placed → cancel order, notify user, full refund
- No delivery partner available → offer user to wait or schedule for later
- User changes delivery address mid-delivery → possible if within restaurant's delivery zone
- Item goes out of stock after order confirmed → restaurant marks it, refund for that item
- Delivery partner marked order delivered but user didn't receive → dispute resolution
- COD payment fails at delivery → order returned, delivery fee still charged to partner
- Multiple orders from same restaurant batched for same delivery partner → careful with food quality and timing
