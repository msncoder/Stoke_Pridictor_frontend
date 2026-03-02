# Stock Predictor Frontend

This is the React-based dashboard for the Stock Predictor project. It provides real-time visualizations of historical stock prices and AI-powered future price predictions.

## Features

- **Interactive Charts**: Powered by Recharts for clear price history and forecast visualization.
- **AI Signal Cards**: Instant "BUY/SELL" signals based on LSTM model output.
- **Recent Predictions**: A scrollable history of upcoming target prices and dates.
- **Real-time Updates**: Trigger backend data refreshes directly from the dashboard.

## Tech Stack

- **Framework**: [React](https://reactjs.org/) (via [Vite](https://vitejs.dev/))
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **API Client**: [Axios](https://axios-http.com/)
- **Charting**: [Recharts](https://recharts.org/)

## Getting Started

### 1. Prerequisites

- [Node.js](https://nodejs.org/) (v16+)
- npm or yarn

### 2. Installation

1.  Navigate to the frontend directory:
    ```bash
    cd frontend
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```

### 3. Development

To start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`.

### 4. Build for Production

To create a production-ready build:

```bash
npm run build
```

The output will be in the `dist/` directory.

## Backend Integration

The frontend expects the backend API to be running at `http://localhost:8000`. You can configure the proxy in `vite.config.js` if necessary.

- `GET /api/stocks`
- `GET /api/predictions/{symbol}`
- `GET /api/historical/{symbol}`
- `POST /api/trigger`
