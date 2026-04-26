# Frontend - React + Redux

Cafe Inventory Management System Frontend Application

## Technologies Used
- React 18
- Redux Toolkit
- React Router
- Axios
- Tailwind CSS

## Project Structure
```
frontend/
├── src/
│   ├── components/
│   │   ├── Dashboard.jsx
│   │   ├── Login.jsx
│   │   ├── ProductManagement.jsx
│   │   ├── InventoryTracking.jsx
│   │   └── SalesRecording.jsx
│   ├── redux/
│   │   ├── store.js
│   │   ├── slices/
│   │   │   ├── authSlice.js
│   │   │   ├── productSlice.js
│   │   │   ├── inventorySlice.js
│   │   │   └── transactionSlice.js
│   ├── services/
│   │   └── api.js
│   ├── App.jsx
│   └── index.js
├── public/
├── package.json
└── .env.example
```

## Installation

```bash
npm install
```

## Configuration

Create `.env` file from `.env.example`:
```
REACT_APP_API_URL=http://localhost:8000/api
```

## Running the Application

```bash
npm start
```

The application will start on `http://localhost:3000`

## Build for Production

```bash
npm run build
```
