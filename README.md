# Samin Tour & Travels

A full-stack car rental website for trips from Samastipur, Bihar to any destination in India.

## 🚀 Features

### Frontend
- **Modern Dark Theme**: Sleek, professional UI with smooth animations
- **Hero Slider**: Auto-rotating carousel showcasing available vehicles
- **Dynamic Car Selection**: Real-time car availability from backend
- **Location Validation**: Ensures pickup is from Samastipur, Bihar only
- **Instant Fare Calculation**: Real-time pricing based on distance
- **WhatsApp Integration**: Direct booking confirmation via WhatsApp
- **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile

### Backend
- **RESTful API**: Clean, well-structured Express.js API
- **MongoDB Database**: Persistent storage for cars and bookings
- **OpenStreetMap Integration**: Free geocoding and distance calculation
- **Admin Dashboard**: Manage cars and view bookings
- **Fare Calculator**: Flexible pricing with base + per-km rates
- **Location Service**: Validates Samastipur-only pickup locations

## 🛠️ Tech Stack

### Frontend
- Next.js 14 (React 18)
- Tailwind CSS
- Axios
- Framer Motion
- React Icons

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- OpenStreetMap Nominatim API
- Multer (file uploads)
- bcryptjs (authentication)

## 📋 Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- npm or yarn

## 🚀 Getting Started

### 1. Clone the Repository

```bash
cd "samin-tour and travels"
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Configure environment variables
# Edit .env file with your settings
# Default admin credentials: username: admin, password: admin123

# Start MongoDB (if running locally)
# mongod

# Start the backend server
npm run dev
```

The backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

The frontend will run on `http://localhost:3000`

## 📁 Project Structure

```
samin-tour and travels/
├── backend/
│   ├── controllers/       # Business logic
│   ├── models/           # MongoDB schemas
│   ├── routes/           # API routes
│   ├── services/         # External services (location, etc.)
│   ├── middleware/       # Auth, validation, error handling
│   ├── utils/            # Helper functions
│   ├── public/           # Static files & admin dashboard
│   └── server.js         # Express app entry point
│
└── frontend/
    ├── app/              # Next.js app directory
    ├── components/       # React components
    ├── lib/              # Utilities and API client
    └── public/           # Static assets
```

## 🔑 Admin Dashboard

Access the admin dashboard at `http://localhost:5000/admin/cars.html`

**Default Credentials:**
- Username: `admin`
- Password: `admin123`

### Admin Features
- Add/Edit/Delete cars with image upload
- Set base fare and per-km rates
- Toggle car active/inactive status
- View all bookings
- Update booking status (pending/confirmed/cancelled)

## 🌐 API Endpoints

### Public Endpoints
- `GET /api/cars` - Get all active cars
- `POST /api/bookings/validate-pickup` - Validate pickup location
- `POST /api/bookings/calculate` - Calculate fare and create booking

### Admin Endpoints (require authentication)
- `GET /api/cars/all` - Get all cars
- `POST /api/cars` - Create new car
- `PUT /api/cars/:id` - Update car
- `DELETE /api/cars/:id` - Delete car
- `GET /api/bookings` - Get all bookings
- `PUT /api/bookings/:id` - Update booking status

## 🗺️ Location Services

The application uses **OpenStreetMap Nominatim API** (free, no API key required) for:
- Geocoding addresses to coordinates
- Reverse geocoding coordinates to addresses
- Validating Samastipur, Bihar locations
- Distance calculation (Haversine formula with road factor)

**Note**: Nominatim has a rate limit of 1 request/second. The backend includes automatic delays to respect this limit.

### Future: Google Maps Integration

To upgrade to Google Maps API later:
1. Get a Google Maps API key
2. Enable Geocoding and Distance Matrix APIs
3. Update `backend/services/locationService.js`
4. Add `GOOGLE_MAPS_API_KEY` to `.env`

## 💰 Fare Calculation

Fare is calculated using a flexible model:
- **Base Fare**: Fixed price for first 100 km
- **Extra Per Km**: Additional charge per km after 100 km

**Formula:**
```
if distance <= 100 km:
    fare = base_100km_fare
else:
    fare = base_100km_fare + ((distance - 100) × extra_per_km)
```

## 📱 WhatsApp Integration

When a customer completes booking, they can click "Proceed on WhatsApp" which:
1. Opens WhatsApp (web or app)
2. Pre-fills a message with booking details
3. Sends to business number: **7762983727**

## 🔒 Security

- Admin routes protected with Basic Authentication
- Password hashing with bcryptjs
- Input validation using express-validator
- CORS enabled for frontend-backend communication
- Environment variables for sensitive data

## 🎨 Customization

### Change Colors
Edit `frontend/tailwind.config.js` to customize the color scheme.

### Add More Cars
Use the admin dashboard to add cars with custom pricing.

### Modify Fare Logic
Edit `backend/utils/fareCalculator.js` to change pricing structure.

## 🐛 Troubleshooting

### Backend won't start
- Ensure MongoDB is running
- Check `.env` file configuration
- Verify port 5000 is available

### Frontend can't connect to backend
- Verify backend is running on port 5000
- Check `frontend/.env.local` has correct API URL
- Ensure CORS is enabled in backend

### Location detection not working
- Allow browser location permissions
- Check internet connection for Nominatim API
- Verify rate limiting delays are in place

## 📄 License

This project is private and proprietary.

## 👥 Contact

**Samin Tour & Travels**
- Phone: 7762983727
- Operating from: Samastipur, Bihar
- Service Area: All India

---

Built with ❤️ for comfortable and safe travel experiences.
