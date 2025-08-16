🗂️ Project Plan & Milestones
-----------------------------

### Phase 1: Setup & Core Structure

*   Initialize React project with TypeScript & Tailwind
    
*   Setup Firebase project
    
*   Integrate Firebase Auth (email/password + Google login)
    
*   Configure Firestore DB structure
    
    *   Users (customers, restaurants)
        
    *   Restaurants (name, logo, menu items)
        
    *   Orders
        

### Phase 2: User Management

*   Customer Registration & Login
    
*   Restaurant Registration & Login
    
*   Role-based access (Customer vs Restaurant Dashboard)
    

### Phase 3: Restaurant Dashboard

*   Add restaurant profile (name, location, logo, contact)
    
*   Add menu management (CRUD: Create, Read, Update, Delete food items)
    
*   Upload food images (Firebase Storage)
    

### Phase 4: Customer Experience

*   Browse restaurants list
    
*   Search/filter restaurants by category
    
*   View menu of a selected restaurant
    
*   Add items to cart
    
*   Checkout
    

### Phase 5: Orders & Payment

*   Implement cart & order placement
    
*   Store orders in Firestore
    
*   Integrate Stripe for card payments
    
*   (Later) Add Mobile Money API integration (MTN/Airtel)
    

### Phase 6: Order Tracking

*   Restaurant can update order status (Pending → Preparing → Out for Delivery → Completed)
    
*   Customer can track order in real-time (via Firestore real-time updates)
    

### Phase 7: Deployment & Documentation

*   Deploy frontend on Vercel
    
*   Deploy Firebase backend (Cloud Functions & Firestore)
    
*   Add API documentation (Swagger-like but for Firebase functions)
    
*   Finalize README with screenshots
    

🔮 Future Enhancements
----------------------

*   Mobile App (React Native / Flutter) using same Firebase backend
    
*   Delivery personnel app for order tracking
    
*   Multi-language support
    
*   Coupons & discounts