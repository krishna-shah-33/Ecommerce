Instead of Django rendering HTML templates directly, the two halves communicate over HTTP using JSON data:
• Frontend (React + Vite): Runs in the user's browser, displaying pages (ProductList, CartPage, CheckoutPage) and managing local state (CartContext).
• API Layer (Django REST Framework): Acts as the bridge. React sends requests (like GET /api/products/ or POST /api/cart/), and Django returns JSON responses.
• Backend (Django + Database): Validates user sessions/tokens, processes orders, stores product images (backend/media/products/), and saves records in the database.
