# 🎬 Movie Recommendation System - Frontend

[![React](https://img.shields.io/badge/React-18.2-blue.svg)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC.svg)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Deployed on Netlify](https://img.shields.io/badge/Deployed%20on-Netlify-00C7B7.svg)](https://www.netlify.com/)

A beautiful, responsive React application for AI-powered movie recommendations with smart autocomplete search and real-time filtering.

🌐 **Live Demo:** [https://movie-recommendation-system.netlify.app/](https://movie-recommendation-system.netlify.app/)  
⚙️ **Backend API:** [movie-recommender-backend](https://github.com/Aech0/movie-recommender-backend)

---

## ✨ Features

- 🎯 **Smart Autocomplete** - Unified search and dropdown with real-time filtering
- ⚡ **Instant Results** - Sub-200ms recommendation delivery
- 📱 **Fully Responsive** - Mobile-first design that works on all devices
- 🎨 **Beautiful UI** - Modern purple gradient theme with smooth animations
- 🔍 **5000+ Movies** - Comprehensive searchable database
- 📊 **Match Percentages** - Visual similarity scores for each recommendation
- ✨ **Smooth Animations** - Card animations and transitions
- ⌨️ **Keyboard Navigation** - Press Enter to select first result
- 🎭 **Professional Design** - Glassmorphism effects and modern aesthetics

---

## 🛠️ Tech Stack

- **Framework:** React 18.2.0
- **Styling:** Tailwind CSS 3.4.1
- **HTTP Client:** Axios 1.7.9
- **Build Tool:** Create React App
- **Deployment:** Netlify
- **Icons:** Lucide React (via SVG)

---

## 🎨 UI/UX Features

### Smart Search
- Type to filter movies instantly
- Click arrow to see all 5000+ movies
- Press Enter to select first result
- Auto-close dropdown on outside click
- Shows result count while searching

### Recommendation Cards
- Numbered ranking badges (1-5)
- Match percentage badges
- Hover animations
- Responsive grid layout
- Smooth slide-up animations

### Mobile Optimization
- Single column on mobile
- 2 columns on tablet
- 3 columns on desktop
- Touch-friendly buttons
- Optimized font sizes

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Aech0/movie-recommender-frontend.git
cd movie-recommender-frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Create environment file**
```bash
# Create .env file in root directory
echo "REACT_APP_API_URL=http://localhost:8000" > .env
```

4. **Start development server**
```bash
npm start
```

App will open at `http://localhost:3000`

---

## 📁 Project Structure

```
movie-recommender-frontend/
├── public/
│   ├── index.html          # HTML template
│   └── favicon.ico         # App icon
├── src/
│   ├── App.jsx             # Main component
│   ├── index.js            # React entry point
│   ├── index.css           # Global styles + Tailwind
│   └── App.css             # Component styles
├── .env                    # Environment variables
├── .env.example            # Example environment file
├── package.json            # Dependencies
├── tailwind.config.js      # Tailwind configuration
├── postcss.config.js       # PostCSS configuration
└── README.md              # This file
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file:

```env
# Development
REACT_APP_API_URL=http://localhost:8000

# Production
REACT_APP_API_URL=https://your-api.onrender.com
```

### Tailwind Configuration

Custom theme in `tailwind.config.js`:

```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        purple: {
          600: '#7c3aed',
          700: '#6d28d9',
        },
        indigo: {
          600: '#4f46e5',
          800: '#3730a3',
        }
      }
    }
  }
}
```

---

## 🎨 Component Breakdown

### App Component (`src/App.jsx`)

**State Management:**
```javascript
const [movies, setMovies] = useState([]);              // All movies
const [selectedMovie, setSelectedMovie] = useState(''); // User selection
const [recommendations, setRecommendations] = useState([]); // Results
const [searchTerm, setSearchTerm] = useState('');      // Search input
const [showDropdown, setShowDropdown] = useState(false); // Dropdown state
```

**Key Features:**
- Autocomplete search with filtering
- Dropdown with clickable arrow
- Keyboard navigation (Enter to select)
- Auto-close on outside click
- Error handling with user-friendly messages
- Loading states with spinner

---

## 📱 Responsive Breakpoints

```css
/* Mobile First */
Default: Single column, full width

/* Small (640px+) */
sm: 2 columns, larger text

/* Large (1024px+) */
lg: 3 columns, max width 1280px
```

---

## 🌐 Deployment

### Deploy on Netlify

1. **Push to GitHub**
```bash
git add .
git commit -m "Initial commit"
git push origin main
```

2. **Connect to Netlify**
- Go to [netlify.com](https://netlify.com)
- Click "Add new site" → "Import an existing project"
- Connect your GitHub repository

3. **Configure Build Settings**
```
Build command: npm run build
Publish directory: build
```

4. **Add Environment Variable**
```
Key: REACT_APP_API_URL
Value: https://your-api.onrender.com
```

5. **Deploy!**

Your site will be live at `https://your-app.netlify.app`

---

## 🎯 User Flow

```
1. User opens app
   ↓
2. Types movie name (e.g., "avatar")
   ↓
3. Sees filtered results in dropdown
   ↓
4. Presses Enter or clicks movie
   ↓
5. Selected movie shows in purple box
   ↓
6. Clicks "Get Recommendations"
   ↓
7. Sees 5 similar movies with match %
   ↓
8. Can clear and search again
```

---

## 🎨 Design System

### Colors
```css
Primary: Purple (#7c3aed)
Secondary: Indigo (#4f46e5)
Background: Gradient (Purple → Indigo)
Cards: White with shadow
Text: Gray-800 (dark), White (light)
```

### Typography
```css
Headers: Bold, 2xl-3xl
Body: Regular, sm-base
Labels: Medium, sm-base
Badges: Semibold, xs-sm
```

### Spacing
```css
Container: px-4, py-6/12
Cards: p-6
Gaps: 4-6 (1rem-1.5rem)
Margins: mb-6/8
```

---

## 🔧 Available Scripts

```bash
# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Eject from CRA (irreversible!)
npm run eject
```

---

## 🐛 Troubleshooting

### Issue: API calls failing
**Solution:** Check `.env` file and make sure backend is running:
```bash
# Check .env
cat .env

# Test backend
curl http://localhost:8000/movies
```

### Issue: Tailwind styles not working
**Solution:** Restart dev server after config changes:
```bash
npm start
```

### Issue: Build fails
**Solution:** Clear cache and reinstall:
```bash
rm -rf node_modules
rm package-lock.json
npm install
npm run build
```

### Issue: Dropdown not closing
**Solution:** Make sure you're clicking outside the dropdown div. Check `dropdownRef` in code.

---

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| **First Contentful Paint** | < 1.2s |
| **Time to Interactive** | < 2.0s |
| **Largest Contentful Paint** | < 2.5s |
| **Bundle Size** | ~150KB (gzipped) |

---

## 🎯 Features Showcase

### Before (4 clicks)
```
1. Type in search box
2. Click dropdown
3. Select movie
4. Click "Get Recommendations"
```

### After (2 clicks)
```
1. Type and press Enter
2. Click "Get Recommendations"
```
**50% reduction in user actions!**

---

## 📈 Future Enhancements

- [ ] Add genre filters
- [ ] Implement movie details modal
- [ ] Add watch provider integration
- [ ] Dark/Light theme toggle
- [ ] Save favorite movies (localStorage)
- [ ] Share recommendations via link
- [ ] Add rating system
- [ ] Implement infinite scroll for results
- [ ] Add movie trailers
- [ ] Progressive Web App (PWA) support

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Vansh Narwani**

- 🌐 Portfolio: [theoneclickdesigner.com](https://theoneclickdesigner.com)
- 💼 LinkedIn: [vansh-narwani](https://linkedin.com/in/vansh-narwani-464b9b217)
- 🐙 GitHub: [@Aech0](https://github.com/Aech0)
- 📧 Email: vanshnarwani10@gmail.com

---

## 🙏 Acknowledgments

- [React](https://reactjs.org/) for the awesome library
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling
- [TMDB](https://www.themoviedb.org/) for the movie dataset
- [Netlify](https://www.netlify.com/) for free hosting

---

## 📸 Screenshots

### Desktop View
![Desktop](https://via.placeholder.com/800x500/667eea/ffffff?text=Desktop+View)

### Mobile View
![Mobile](https://via.placeholder.com/400x800/667eea/ffffff?text=Mobile+View)

### Autocomplete Search
![Search](https://via.placeholder.com/800x400/667eea/ffffff?text=Autocomplete+Search)

### Recommendations
![Results](https://via.placeholder.com/800x600/667eea/ffffff?text=Movie+Recommendations)

---

## 🎬 Demo

Try it live: [https://movie-recommendation-system.netlify.app/](https://movie-recommendation-system.netlify.app/)

**Sample movies to try:**
- Avatar
- The Dark Knight
- Inception
- Titanic
- The Matrix
- Interstellar

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

**Backend Repository:** [movie-recommender-backend](https://github.com/Aech0/movie-recommender-backend)

Made with ❤️ and ☕ by [Vansh Narwani](https://github.com/Aech0)

</div>
