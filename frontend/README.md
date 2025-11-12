# ReStoreX Frontend

A modern, responsive React-based UI for the file recovery application with real-time updates and intuitive file management.

## Features

- 💻 **Modern UI**: Built with React and TailwindCSS
- ⚡ **Fast Performance**: Optimized with Vite
- 🔄 **Real-time Updates**: WebSocket integration for live progress
- 📊 **Dashboard**: System monitoring and recovery status
- 🎯 **File Preview**: Preview recovered files
- 📁 **File Explorer**: Browse file system
- 🎨 **Responsive Design**: Works on desktop and tablet

## Tech Stack

- **Framework**: React 18+
- **Build Tool**: Vite
- **Styling**: TailwindCSS
- **UI Components**: Custom React components
- **State Management**: React Hooks
- **Real-time**: WebSockets

## Installation

### Prerequisites

- Node.js 16+ and npm/yarn
- Backend server running on `http://localhost:8000`

### Setup

1. **Navigate to frontend directory**
```bash
cd /home/puzanrizal/Documents/Pujan/frontend
```

2. **Install dependencies**
```bash
npm install
```

## Running the Application

### Development mode
```bash
npm run dev
```

The application will start at `http://localhost:5173`

### Production build
```bash
npm run build
```

### Preview production build
```bash
npm run preview
```

## Project Structure

```
frontend/
├── index.html              # Entry HTML file
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── tailwind.config.js      # TailwindCSS configuration
├── public/                 # Static assets
├── src/
│   ├── main.jsx           # React entry point
│   ├── App.jsx            # Main App component
│   ├── App.css            # Global styles
│   ├── index.css          # Base styles
│   ├── assets/            # Images and media
│   ├── components/        # React components
│   │   ├── Dashboard.jsx
│   │   ├── Header.jsx
│   │   ├── SideBar.jsx
│   │   ├── FileGrid.jsx
│   │   ├── FilePreviewDialog.jsx
│   │   ├── ScanProgressDialog.jsx
│   │   ├── RecoveryProgressDialog.jsx
│   │   ├── DriveSelectionDialog.jsx
│   │   ├── DriveHealthDialog.jsx
│   │   ├── DriveDetailsDialog.jsx
│   │   ├── FilterBar.jsx
│   │   ├── FileDetailsPanel.jsx
│   │   ├── HexViewer.jsx
│   │   ├── NotificationBox.jsx
│   │   ├── SettingsDialog.jsx
│   │   ├── ExplorerDialog.jsx
│   │   ├── FolderPickerDialog.jsx
│   │   ├── ScanReportDialog.jsx
│   │   ├── ScanReportsPanel.jsx
│   │   └── Footer.jsx
│   ├── hooks/             # Custom React hooks
│   │   ├── useWebSocket.js
│   │   ├── useScanProgress.js
│   │   ├── useRecoveryProgress.js
│   │   └── useSystemPerformance.js
│   ├── services/          # API communication
│   │   └── apiService.js
│   └── types/             # Type definitions
│       └── index.js
```

## Available Scripts

```bash
# Development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## Environment Variables

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:8000
VITE_WS_URL=ws://localhost:8000/ws
```

## Component Overview

### Main Components

- **Dashboard**: Main application interface
- **Header**: Top navigation and controls
- **SideBar**: Navigation menu
- **FileGrid**: File display grid
- **DriveSelectionDialog**: Drive selection interface
- **ScanProgressDialog**: Real-time scan progress
- **RecoveryProgressDialog**: Recovery progress tracking
- **FilePreviewDialog**: File content preview

### Custom Hooks

- **useWebSocket**: WebSocket connection management
- **useScanProgress**: Scan progress tracking
- **useRecoveryProgress**: Recovery progress tracking
- **useSystemPerformance**: System metrics monitoring

## API Integration

The frontend communicates with the backend via:

- **REST API**: Standard HTTP requests for data
- **WebSockets**: Real-time updates during scanning/recovery

Base URL: `http://localhost:8000/api`

## Building for Production

1. **Build the project**
```bash
npm run build
```

2. **The `dist/` folder contains the optimized build**

3. **Deploy to a web server** (Nginx, Apache, etc.)

## Troubleshooting

### Port already in use
```bash
# Use a different port
npm run dev -- --port 5174
```

### Backend connection failed
- Ensure backend is running on `http://localhost:8000`
- Check CORS settings in backend configuration

### WebSocket connection issues
- Verify WebSocket endpoint is `ws://localhost:8000/ws`
- Check browser console for connection errors

## Development Tips

### Hot Module Replacement (HMR)
Changes to components are automatically reflected without full page reload.

### TailwindCSS
Add custom styles using TailwindCSS utility classes. See `tailwind.config.js`.

### Component Development
Place new components in the `components/` directory and import in App.jsx.

## Performance Optimization

- Lazy loading for large file lists
- Memoization for expensive computations
- WebSocket for efficient real-time updates
- Optimized builds with Vite

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

## License

This project is licensed under the MIT License.

## Support

For issues and questions, please open an issue on GitHub.