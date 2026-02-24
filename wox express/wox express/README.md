# WoxExpress - Campus Cab Interface

A modern, responsive web application for campus cab booking services with real-time tracking and AI-powered assistance.

## 🚀 Features

- **Interactive Map Integration**: Powered by Mapbox GL JS for real-time location tracking
- **Firebase Backend**: Real-time database, authentication, and Firestore integration
- **Responsive Design**: Optimized for both desktop and mobile devices
- **AI Chatbot**: Cabot AI assistant for booking assistance
- **Real-time Booking**: Live cab tracking and booking management
- **Modern UI/UX**: Sleek design with smooth animations and transitions

## 🛠️ Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Maps**: Mapbox GL JS v2.10.0
- **Backend**: Firebase v9.6.10
  - Firebase Authentication
  - Cloud Firestore
  - Realtime Database
- **Deployment**: Vercel

## 📁 Project Structure

```
woxexpress/
├── index.html          # Main application file
├── assets/            # Static assets (optional)
│   ├── css/          # External stylesheets (if extracted)
│   └── js/           # External scripts (if extracted)
├── README.md         # Project documentation
└── vercel.json       # Vercel deployment configuration
```

## 🔧 How to Edit and Redeploy

### Local Development
1. Clone or download the project
2. Open `index.html` in your browser for local testing
3. Edit the HTML, CSS, or JavaScript directly in `index.html`

### Deployment to Vercel

#### Option 1: Vercel CLI (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Navigate to project directory
cd woxexpress

# Deploy
vercel --prod

# Follow the prompts to configure your deployment
```

#### Option 2: Vercel Dashboard
1. Go to [vercel.com](https://vercel.com)
2. Import your project from GitHub/GitLab/Bitbucket
3. Configure build settings (not needed for static HTML)
4. Deploy automatically on every push

#### Option 3: Drag & Drop
1. Zip the `woxexpress` folder
2. Go to [vercel.com](https://vercel.com)
3. Drag and drop the zip file
4. Deploy instantly

### Configuration
The `vercel.json` file is pre-configured for optimal static hosting:
- Single Page Application routing
- Proper MIME types
- Static file serving

## 🔑 Firebase and Mapbox Integration

### Firebase Setup
The application uses Firebase for:
- **Authentication**: User login/signup functionality
- **Firestore**: Real-time data storage for bookings
- **Realtime Database**: Live updates for cab locations

**Note**: You'll need to configure your Firebase project credentials in the JavaScript section of `index.html`.

### Mapbox Integration
Mapbox provides:
- Interactive maps with custom styling
- Real-time location tracking
- Route planning and navigation
- Geocoding services

**Note**: You'll need to add your Mapbox access token in the JavaScript configuration.

## 🚀 Live Demo

Once deployed, your application will be available at:
`https://woxexpress-campus-cabs.vercel.app`

## 📱 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔒 Security Notes

- All API keys should be configured server-side or using environment variables
- Firebase security rules should be properly configured
- HTTPS is enforced in production

## 📞 Support

For technical support or feature requests, please refer to the project documentation or contact the development team.

---

**Built with ❤️ for Campus Transportation**
