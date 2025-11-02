# 💰 AI Investment Planner

A modern, colorful, and professional investment planning web application with AI-powered insights, SIP calculator, portfolio management, and comprehensive analytics.

![Investment Planner](https://img.shields.io/badge/Version-2.0-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

## ✨ Features

### 🎯 **Core Functionality**
- **Quick SIP Calculator** - Calculate Systematic Investment Plan returns instantly
- **Portfolio Planner** - Build and manage your investment portfolio with AI recommendations
- **Risk Assessment** - Get personalized investment recommendations based on your risk profile
- **Comprehensive Analytics** - View detailed charts and investment analytics
- **Dashboard Overview** - Track all your investments in one place

### 🎨 **Design Features**
- **Modern UI/UX** - Vibrant color scheme with gradients and smooth animations
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Dark/Light Theme** - Toggle between themes for comfortable viewing
- **Interactive Graphics** - SVG illustrations and visual elements throughout
- **Professional Styling** - Finance dashboard-inspired design

### 🤖 **AI-Powered Features**
- **Risk Profile Assessment** - Answer questions to determine your risk tolerance
- **Personalized Recommendations** - Get investment suggestions based on your profile
- **Smart Insights** - AI-driven insights for better investment decisions

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No installation required - it's a pure client-side application!

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/investment-planner.git
   cd investment-planner
   ```

2. **Open the application**
   - Simply open `index.html` in your web browser
   - Or use a local web server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. **Access the application**
   - Open your browser and navigate to `http://localhost:8000`
   - Or directly open `index.html` in your browser

## 📁 Project Structure

```
investment-planner/
│
├── index.html              # Main dashboard page
├── calculator.html         # SIP Calculator page
├── planner.html            # Portfolio Planner page
├── analytics.html         # Analytics page
│
├── css/
│   ├── style.css          # Main stylesheet (vibrant design)
│   └── themes.css         # Dark/light theme support
│
├── js/
│   ├── utils.js           # Utility functions
│   ├── storage.js         # Local storage management
│   ├── calculator.js      # SIP calculation logic
│   ├── planner.js         # Portfolio planning logic
│   ├── ai-engine.js       # AI recommendations engine
│   ├── charts.js          # Chart.js integration
│   └── analytics.js       # Analytics functionality
│
└── README.md              # This file
```

## 🎯 Usage

### Dashboard
- View your portfolio summary and statistics
- Quick SIP calculator for instant calculations
- Access AI insights based on your risk profile
- Quick links to all features

### SIP Calculator
1. Enter your monthly investment amount
2. Set the investment period (in years)
3. Input expected annual returns
4. Click "Calculate" to see detailed results
5. View charts and year-wise breakdown
6. Save scenarios for future reference

### Portfolio Planner
1. Complete the risk assessment questionnaire
2. Get AI-powered portfolio recommendations
3. Build your custom portfolio
4. Set asset allocation percentages
5. Save and manage multiple portfolios

### Analytics
- View comprehensive charts and graphs
- Analyze investment performance
- Track portfolio growth over time
- Export data for external analysis

## 🎨 Design Highlights

### Color Palette
- **Primary Colors**: Purple (#6366F1) and Blue (#3B82F6) gradients
- **Accent Colors**: Teal, Orange, Pink, Yellow, Green
- **Neutral Colors**: Clean whites and grays
- **Status Colors**: Success, Warning, Error indicators

### Visual Elements
- Gradient backgrounds and buttons
- Smooth animations and transitions
- SVG illustrations
- Glass morphism effects
- Modern card designs
- Professional typography

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with gradients, animations, and flexbox/grid
- **JavaScript (ES6+)** - Core functionality
- **Chart.js** - Data visualization
- **LocalStorage API** - Data persistence
- **Google Fonts (Inter)** - Modern typography

## 🌐 GitHub Pages Deployment

### Option 1: Automatic Deployment
1. Push your code to GitHub
2. Go to repository Settings
3. Navigate to Pages section
4. Select source branch (usually `main` or `master`)
5. Your site will be live at `https://yourusername.github.io/investment-planner/`

### Option 2: Manual Setup
1. Ensure all file paths are relative (already configured)
2. Make sure `index.html` is in the root directory
3. Push to GitHub
4. Enable GitHub Pages in repository settings

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 🔒 Privacy & Data

- All data is stored locally in your browser using LocalStorage
- No data is sent to external servers
- No tracking or analytics
- Complete privacy and security

## 🛠️ Customization

### Changing Colors
Edit `css/style.css` and modify the CSS variables in the `:root` section:
```css
:root {
    --primary-purple: #6366F1;
    --primary-blue: #3B82F6;
    /* ... other colors */
}
```

### Adding Features
All JavaScript modules are organized in the `js/` directory. You can extend functionality by:
- Adding new functions to existing files
- Creating new JavaScript modules
- Updating HTML files to include new features

## 📝 License

This project is licensed under the MIT License - feel free to use it for personal or commercial projects.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues, questions, or suggestions, please open an issue on GitHub.

## 🎉 Acknowledgments

- Design inspiration from modern finance dashboards
- Chart.js for beautiful data visualizations
- Inter font family for clean typography
- SVG graphics and illustrations

## 📊 Version History

- **v2.0** - Modern colorful redesign with enhanced UI/UX
- **v1.0** - Initial release with basic functionality

---

**Made with ❤️ for smart investors**
