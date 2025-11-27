# Technical Specifications

## Stack
- **Frontend:** Nuxt 4
- **Styling:** Tailwind CSS
- **Backend/DB:** Firebase (Firestore + Auth)
- **Media:** Cloudinary (via Nuxt Image module)

## Data Models (Draft)

### Product Collection (`products`)
- `id`: string (auto-gen)
- `name`: string
- `slug`: string
- `price`: number
- `stock`: number
- `images`: array (Cloudinary URLs)
- `category`: string
- `variants`: array (e.g., [{ size: 'M', stock: 5 }])
- `isActive`: boolean

### Order Collection (`orders`)
- `id`: string
- `customer`: { name, email, phone }
- `items`: array (snapshot of product data at purchase)
- `total`: number
- `status`: string ('pending', 'paid', 'shipped', 'cancelled')
- `createdAt`: timestamp

## Back-Office Routes
- `/admin/dashboard`: Sales overview
- `/admin/products`: CRUD for items
- `/admin/orders`: Status management
