# BookBond

A book sharing platform that connects readers through a mobile app and web interface.

## Overview

BookBond is a comprehensive book sharing solution consisting of:
- **Mobile App** (React Native/Expo): User-friendly mobile experience for book discovery, borrowing, and lending
- **Web Platform** (Next.js): Web interface for extended functionality

## Project Structure

```
BookBond/
├── bookbond-mobile/     # React Native mobile application
└── bookbond-web/        # Next.js web application
```

## Mobile App (bookbond-mobile)

### Features
- Book discovery and search
- User profiles and authentication
- Book borrowing and lending system
- Order management with status tracking
- Location-based services
- Push notifications
- My Library management

### Tech Stack
- React Native with Expo
- Firebase for backend services
- React Navigation for routing
- React Native Maps for location features
- Google Mobile Ads integration

### Getting Started
```bash
cd bookbond-mobile
npm install
npm start
```

### Available Scripts
- `npm start` - Start Expo development server
- `npm run android` - Run on Android device/emulator
- `npm run ios` - Run on iOS device/simulator
- `npm run web` - Run in web browser

## Web Platform (bookbond-web)

### Tech Stack
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Firebase integration

### Getting Started
```bash
cd bookbond-web
npm install
npm run dev
```

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Development

Both applications use Firebase for backend services including authentication, database, and cloud functions.

## License

Private project