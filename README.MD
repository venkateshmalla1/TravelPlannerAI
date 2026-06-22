# TravelPlannerAI 🌍✈️

TravelPlannerAI is an enterprise-grade, full-stack itinerary generation platform engineered to deliver automated, data-driven travel logistics. Leveraging advanced LLM orchestration via the Google GenAI framework, the application programmatically synthesizes multi-day travel itineraries.

The core engine transforms unstructured user preferences into rigid, predictable JSON structures—compiling optimized daily schedules, localized dining suggestions, hospitality sourcing options, financial budget breakdowns, and mitigation matrices for local environmental risks.

### 🔗 Production Endpoints

* **Client Application Interface:** [TravelPlannerAI Web Portal](https://travel-planner-frontend-theta.vercel.app/)
* **Core API Gateway Base:** [TravelPlannerAI Microservice](https://www.google.com/search?q=https://travelplannerbackend-dp40.onrender.com/)

---

## 🛠️ Architecture & Core Technology Stack

### Frontend Architecture

* **Framework:** React.js / Next.js (Component-driven UI architecture)
* **Styling Framework:** Tailwind CSS (Utility-first styling optimized for performant view rendering)
* **Deployment & CDN:** Vercel Production Environment

### Backend & AI Gateway Microservices

* **Runtime Environment:** Node.js (Asynchronous, event-driven I/O execution)
* **Application Framework:** Express.js
* **AI Orchestration Framework:** `@google/genai` (Native integration with the `gemini-2.5-flash` model)
* **Schema Validation Engine:** Strict JSON-Schema configurations enforced natively through Google GenAI `Type` constraints
* **Environment Configuration:** Secure `dotenv` lifecycle isolation
* **Hosting Pipeline:** Render Web Services

---

## 📂 Structural Directory Topology

```text
TravelPlannerAI/
├── client/                      # Frontend Client Application Architecture
│   ├── public/                  # Core static assets, global manifests, and media
│   ├── src/
│   │   ├── components/          # Reusable, atomic UI primitives (Inputs, Modals, Displays)
│   │   ├── pages/               # Routed view compositions (Dashboard, Main Itinerary Output)
│   │   ├── services/            # Client-side HTTP abstraction wrappers and endpoint handlers
│   │   ├── App.js               # Application bootstrap mount point
│   │   └── index.js             # Client execution entry script
│   └── package.json
│
├── server/                      # Backend Gateway Architecture
│   ├── src/
|   |   ├── middleware/
│   │   ├── models/         # HTTP request/response Lifecycle abstraction handlers
│   │   ├── services/
│   │   │   └── geminiService.js # High-throughput AI prompt engineering & structural validation pipelines
│   │   ├── routes/              # Explicit Express REST routing declarations
│   │   └── index.js             # Main system initialization server script
│   ├── .env            # Strict environment template configuration for secret isolation
│   └── package.json
└── README.md

```

---

## 🤖 System Deep-Dive: Deterministic AI Output Processing

To guarantee runtime safety and eliminate non-deterministic UI rendering errors common with raw text LLM responses, the API architecture enforces strict compliance with pre-defined schema types. The engine guarantees that all downstream data properties adhere explicitly to the structural data layout requested by the client.

```javascript
// Sample definition showcasing strict structural typing via the native Google GenAI SDK
export const ItineraryJsonSchema = {
  type: Type.OBJECT,
  properties: {
    tripSummary: {
      type: Type.OBJECT,
      properties: {
        destination: { type: Type.STRING },
        days: { type: Type.INTEGER },
        currency: { 
          type: Type.STRING,
          description: "Currency SYMBOL for the destination (e.g. '$', '€', '₹'). Do not use codes."
        },
        language: { type: Type.STRING }
      },
      required: ["destination", "days", "currency", "language"]
    },
    budgetBreakdown: {
      type: Type.OBJECT,
      properties: {
        flightsOrTransit: { type: Type.INTEGER },
        accommodation: { type: Type.INTEGER },
        totalEstimatedBudget: { type: Type.INTEGER }
      },
      required: ["flightsOrTransit", "accommodation", "totalEstimatedBudget"]
    }
  },
  required: ["tripSummary", "budgetBreakdown"]
};

```

---

## 🚀 Future Product Roadmap

* 🗺️ **GIS & Mapping API Integrations:** Integration with Google Maps / Mapbox APIs to programmatically plot coordinates generated via the model's `mapsSearchPhrase` attributes for synchronized spatial visualization.
* 👥 **Multi-Tenant Collaborative Spaces:** Implement WebSocket connections or shared database records to allow real-time collaborative editing on single itinerary resources by multiple authorized stakeholders.
* 🏨 **Dynamic Supplier Sourcing Integration:** Transition from generalized recommendations to live pricing pipelines by integrating Global Distribution System (GDS) or third-party affiliate APIs (e.g., Booking.com, Skyscanner).
* 📉 **Automated FX Currency Conversion Engine:** Implementation of scheduled currency parsing middleware to dynamically translate localized destination symbols into the user's base fiat currency.
* 📂 **Universal Data Export Options:** Develop PDF/iCal generation components on the server to enable structural downloads of the itineraries for offline utility and calendar synchronization.

---

## 💻 Local Environment Provisioning

### Prerequisites

* Node.js (v18.x or higher recommended)
* A valid Google Gemini API Key

### Installation Pipeline

1. **Clone the Version Control Repository:**
```bash

```



git clone https://github.com/venkateshmalla1/TravelPlannerAI.git
cd TravelPlannerAI

```

2. **Configure the Environment Configurations:**
   Provision a secure configuration file within the `/server` directory root:
   ```env
PORT=5000
GEMINI_API_KEY=your_secured_gemini_api_token

```

3. **Initialize Backend Gateway Server:**
```bash

```



cd server
npm install
npm start

```

4. **Initialize Frontend Client Interface:**
   ```bash
cd ../client
npm install
npm start

```
