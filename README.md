# 🌫️ Lahore AQI Predictor

A real-time Air Quality Index (AQI) prediction application for Lahore, Pakistan, built with Streamlit and machine learning models.

## 🚀 Live Demo

**[View Live App on Streamlit Cloud](https://your-app-url.streamlit.app)** *(Update this URL after deployment)*

## 📋 Features

- **Real-time AQI Monitoring**: Current air quality metrics for Lahore
- **72-Hour Forecast**: Weather-based AQI predictions using multiple ML models
- **Multiple Models**: RandomForest, XGBoost, Ridge Regression, and LSTM
- **Interactive Visualizations**: Charts, correlations, and trend analysis
- **Model Explainability**: SHAP values for prediction interpretability
- **Weather Integration**: Live weather data from Open-Meteo API
- **Robust Fallback**: Mock data when external APIs are unavailable

## 🛠️ Technology Stack

- **Frontend**: Streamlit
- **ML Models**: Scikit-learn, XGBoost, TensorFlow
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Weather API**: Open-Meteo
- **Feature Store**: Hopsworks
- **Explainability**: SHAP

## 📊 Model Performance

The application includes multiple trained models:
- **RandomForest**: Tree-based ensemble model
- **XGBoost**: Gradient boosting framework
- **Ridge Regression**: Linear model with regularization
- **LSTM**: Deep learning for time series

## 🏃‍♂️ Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/lahore-aqi-predictor.git
   cd lahore-aqi-predictor
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file with:
   ```
   HOPSWORKS_API_KEY=your_hopsworks_api_key
   HOPSWORKS_PROJECT_NAME=your_project_name
   OPENWEATHER_API_KEY=your_openweather_key
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

5. **Open your browser**
   Navigate to `http://localhost:8501`

### Streamlit Cloud Deployment

See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for detailed deployment instructions.

## 📁 Project Structure

```
lahore-aqi-predictor/
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── .env                  # Environment variables (not in repo)
├── .gitignore           # Git ignore file
├── README.md            # Project documentation
├── DEPLOYMENT_GUIDE.md  # Deployment instructions
├── data/
│   └── processed/       # Processed data files
├── src/
│   ├── features/        # Feature engineering
│   └── models/          # Model training scripts
└── .github/             # GitHub workflows (if any)
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `HOPSWORKS_API_KEY` | Hopsworks feature store API key | Yes |
| `HOPSWORKS_PROJECT_NAME` | Hopsworks project name | Yes |
| `OPENWEATHER_API_KEY` | OpenWeather API key (backup) | Optional |

### Model Configuration

The app supports multiple models that can be selected from the sidebar:
- Models are automatically loaded from Hopsworks Model Registry
- Fallback to local models if registry is unavailable
- Caching implemented for performance optimization

## 📈 Data Sources

- **Weather Data**: Open-Meteo API (free, no API key required)
- **Air Quality Data**: Hopsworks Feature Store
- **Fallback**: Mock data for demonstration when APIs are unavailable

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Open-Meteo for free weather API
- Hopsworks for feature store platform
- Streamlit for the amazing web app framework
- The open-source ML community

## 📞 Contact

- **Author**: Your Name
- **Email**: your.email@example.com
- **GitHub**: [@yourusername](https://github.com/yourusername)

---

**Note**: This application is for educational and research purposes. For critical air quality decisions, please consult official environmental agencies.
