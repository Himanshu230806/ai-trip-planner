# ✈️ AI Trip Planner

An AI-powered travel planning web app that generates personalized day-by-day itineraries, hotel recommendations, packing lists, and budget breakdowns in seconds — completely free.

🔗 **Live Demo:** https://ai-trip-planner-mocha-delta.vercel.app/

---

## 🚀 Features

- **🤖 AI Itinerary Generator** — Enter your destination, dates, budget, and travel style; Google Gemini AI builds a full personalized plan
- **🎲 Surprise Me!** — Let AI spin through 15 trending global destinations, pick one, and auto-generate a complete trip plan
- **💰 Budget Breakdown** — See estimated costs for hotels, food, transport, and sightseeing
- **🎭 Trip Personas** — Choose from Adventure, Romantic, Cultural, Foodie, Nature, or Photography styles
- **📦 Packing List** — AI-generated packing checklist based on your destination and trip style
- **🏨 Hotel Recommendations** — Curated hotel options with ratings, pricing, and descriptions
- **🗺️ Travel From Info** — Transport options (flights, trains, buses) from your city to the destination
- **📤 Share Trips** — Share your itinerary with anyone via a unique link
- **📄 Download PDF** — Export your complete trip plan as a PDF
- **👤 Google Sign-In** — Authenticate with Google to save and manage your trips

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Frontend | React 18, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| AI | Google Gemini 2.5 Flash (`@google/generative-ai`) |
| Auth | Google OAuth (`@react-oauth/google`) |
| Database | Firebase Firestore |
| Routing | React Router DOM v6 |
| Images | Wikipedia API + Picsum Photos fallback |
| Deployment | Vercel |

---

## 📁 Project Structure

```
ai-trip-planner/
├── public/
│   └── landing.png
├── src/
│   ├── components/
│   │   ├── custom/
│   │   │   ├── Header.jsx        # Navigation bar with Google login
│   │   │   └── Hero.jsx          # Landing page
│   │   └── ui/                   # shadcn/ui components
│   ├── constants/
│   │   └── options.jsx           # Traveler types, budgets, personas & AI prompt
│   ├── create-trip/
│   │   └── index.jsx             # Trip creation form
│   ├── surprise-trip/
│   │   └── index.jsx             # Surprise Me feature
│   ├── view-trip/
│   │   ├── [tripId]/index.jsx    # Trip details page
│   │   └── components/           # InfoSection, Hotels, Itinerary, Budget, etc.
│   ├── my-trips/
│   │   └── index.jsx             # User's saved trips
│   └── service/
│       ├── AIModel.jsx           # Gemini AI setup
│       ├── firebaseConfig.jsx    # Firebase initialization
│       └── GlobalApi.jsx         # Image fetching utility
├── .env                          # Environment variables (not committed)
├── vercel.json
└── vite.config.js
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Himanshu230806/ai-trip-planner.git
   cd ai-trip-planner
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**

   Create a `.env` file in the root directory:
   ```env
   VITE_GOOGLE_GEMINI_API_KEY=your_gemini_api_key
   VITE_GOOGLE_AUTH_CLIENT_ID=your_google_oauth_client_id
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `VITE_GOOGLE_GEMINI_API_KEY` | Google Gemini API key from [Google AI Studio](https://aistudio.google.com/) |
| `VITE_GOOGLE_AUTH_CLIENT_ID` | OAuth 2.0 Client ID from [Google Cloud Console](https://console.cloud.google.com/) |
| `VITE_FIREBASE_API_KEY` | Firebase project API key from [Firebase Console](https://console.firebase.google.com/) |

---

## 🌐 Deploying to Vercel

This project is configured for Vercel deployment.

1. Push your code to GitHub
2. Import the repository on [vercel.com](https://vercel.com)
3. Add the environment variables in the Vercel dashboard under **Settings → Environment Variables**
4. Deploy!

The `vercel.json` file handles client-side routing so all routes work correctly after deployment.

---

## 📸 Screenshots

> ![demo](image-1.png)*

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
