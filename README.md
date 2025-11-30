# Realtime Earthquake Predictor

A comprehensive earthquake prediction and monitoring system developed as part of the DEPI graduation project. This web application combines historical seismic data with machine learning algorithms to forecast potential earthquake events.


## 🎯 Features

- **Interactive Map Visualization**: Real-time display of historical earthquakes and ML predictions using Leaflet
- **7-Day Predictions**: Machine learning-based forecasts with risk assessment (High, Medium, Low)
- **Advanced Analytics**: Comprehensive charts and statistics for seismic activity patterns
- **Filtering & Search**: Robust filtering by magnitude, region, risk level, and time range
- **Responsive Design**: Beautiful, modern UI that works seamlessly on desktop, tablet, and mobile

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <YOUR_GIT_URL>
cd earthquake-predictor
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:8080`

## 🔧 Technology Stack

### Frontend
- **React** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **shadcn/ui** - Component library
- **Leaflet** - Interactive maps
- **Recharts** - Data visualization
- **React Router** - Navigation

### Backend & ML (External)
- Python
- Scikit-learn / TensorFlow / PyTorch
- Pandas & NumPy
- SQLite (Earthquakedata.db, Earthquakedata_predict.db)
- USGS Earthquake API

## 📁 Project Structure

```
src/
├── components/
│   ├── layout/         # Navbar and layout components
│   ├── map/           # Map-related components
│   ├── shared/        # Reusable components (StatCard, LoadingState, etc.)
│   └── ui/            # shadcn/ui components
├── lib/
│   └── api.ts         # API client and mock data
├── pages/             # Route pages
│   ├── Index.tsx      # Dashboard/Overview
│   ├── Map.tsx        # Interactive map
│   ├── Predictions.tsx # Predictions table
│   ├── Analytics.tsx  # Charts and analytics
│   └── About.tsx      # Project information
├── types/
│   └── earthquake.ts  # TypeScript interfaces
└── main.tsx          # App entry point
```

## 🔌 Connecting to Backend APIs

The application is currently using mock data defined in `src/lib/api.ts`. To connect to your Python backend:

### 1. Update API Endpoints

In `src/lib/api.ts`, replace the mock implementations with actual API calls:

```typescript
// Example for getHistoricalEvents
async getHistoricalEvents(filters?: FilterOptions): Promise<EarthquakeEvent[]> {
  const params = new URLSearchParams();
  if (filters?.minMagnitude) params.append('min_magnitude', filters.minMagnitude.toString());
  if (filters?.maxMagnitude) params.append('max_magnitude', filters.maxMagnitude.toString());
  if (filters?.region) params.append('region', filters.region);
  
  const response = await fetch(`http://your-backend-url/api/earthquakes/history?${params}`);
  if (!response.ok) throw new Error('Failed to fetch historical events');
  return response.json();
}
```

### 2. Backend API Endpoints

Your Python backend should expose the following REST endpoints:

#### GET `/api/earthquakes/history`
Query Parameters:
- `start_date` (optional): ISO date string
- `end_date` (optional): ISO date string
- `min_magnitude` (optional): number
- `max_magnitude` (optional): number
- `region` (optional): string

Response:
```json
[
  {
    "id": "string",
    "location": "string",
    "coordinates": { "latitude": 0.0, "longitude": 0.0 },
    "magnitude": 0.0,
    "depth": 0.0,
    "time": "ISO date string",
    "region": "string",
    "country": "string"
  }
]
```

#### GET `/api/earthquakes/predictions`
Query Parameters:
- `risk_level` (optional): "High" | "Medium" | "Low"
- `min_magnitude` (optional): number
- `region` (optional): string

Response:
```json
[
  {
    "id": "string",
    "region": "string",
    "coordinates": { "latitude": 0.0, "longitude": 0.0 },
    "predictedMagnitude": 0.0,
    "riskLevel": "High" | "Medium" | "Low",
    "predictionWindow": { "start": "ISO date", "end": "ISO date" },
    "confidence": 0-100,
    "modelVersion": "string"
  }
]
```

#### GET `/api/earthquakes/stats`
Response:
```json
{
  "totalPredictions": 0,
  "highRiskCount": 0,
  "mediumRiskCount": 0,
  "lowRiskCount": 0,
  "earthquakesLast24h": 0,
  "highestMagnitudeLast7Days": 0.0,
  "mostActiveRegion": "string",
  "averageMagnitude": 0.0,
  "maxMagnitude": 0.0
}
```

### 3. CORS Configuration

Ensure your Python backend allows CORS requests from the frontend:

```python
# Using Flask
from flask_cors import CORS

app = Flask(__name__)
CORS(app, origins=["http://localhost:8080", "https://your-production-url.com"])
```

```python
# Using FastAPI
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:8080", "https://your-production-url.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 📊 Database Schema Reference

Your SQLite databases should follow this structure:

### Earthquakedata.db
```sql
CREATE TABLE earthquakes (
    id TEXT PRIMARY KEY,
    location TEXT NOT NULL,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    magnitude REAL NOT NULL,
    depth REAL NOT NULL,
    time TIMESTAMP NOT NULL,
    region TEXT,
    country TEXT
);
```

### Earthquakedata_predict.db
```sql
CREATE TABLE predictions (
    id TEXT PRIMARY KEY,
    region TEXT NOT NULL,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    predicted_magnitude REAL NOT NULL,
    risk_level TEXT CHECK(risk_level IN ('Low', 'Medium', 'High')),
    prediction_start TIMESTAMP NOT NULL,
    prediction_end TIMESTAMP NOT NULL,
    confidence REAL CHECK(confidence >= 0 AND confidence <= 100),
    model_version TEXT
);
```

## 🧪 Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

### Adding New Features

1. **New Page**: Create a component in `src/pages/` and add route in `src/App.tsx`
2. **New Component**: Add to appropriate folder in `src/components/`
3. **API Endpoint**: Update `src/lib/api.ts` with new methods
4. **Types**: Define interfaces in `src/types/`

## 📝 Environment Variables

Create a `.env` file in the root directory:

```env
VITE_API_BASE_URL=http://localhost:5000
```

Then use in your code:
```typescript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:5000';
```

## 🚢 Deployment

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory.

### Deploy to Lovable

Simply click the **Publish** button in the Lovable interface to deploy your application.

## ⚠️ Important Disclaimer

This system is for **educational and research purposes only**. The earthquake predictions are experimental and should NOT be used as an official early-warning system. Always refer to official sources such as USGS and local seismological agencies for earthquake warnings.

## 👥 DEPI Project Team

This project was developed as part of the Digital Egypt Pioneers Initiative (DEPI) graduation project.

## 📄 License

This project is part of an educational program. Please contact the project maintainers for licensing information.

## 🔗 Links

- [Documentation](https://docs.lovable.dev/)
- [USGS Earthquake Data](https://earthquake.usgs.gov/earthquakes/feed/)

---

