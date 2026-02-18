# Streamlit Cloud Deployment Guide for Lahore AQI Predictor

## Prerequisites
- GitHub account
- Streamlit Cloud account (free at https://share.streamlit.io/)
- Your project code ready

## Step 1: Prepare Your Repository

### 1.1 Check Required Files
Your project should have these files (✅ = already present):
- ✅ `app.py` - Main Streamlit application
- ✅ `requirements.txt` - Python dependencies
- ✅ `.gitignore` - Git ignore file
- 🔄 `README.md` - Project documentation (will be updated)

### 1.2 Environment Variables
Your `.env` file contains sensitive information that should NOT be pushed to GitHub:
- `HOPSWORKS_API_KEY`
- `HOPSWORKS_PROJECT_NAME`
- `OPENWEATHER_API_KEY`

These will be configured as secrets in Streamlit Cloud.

## Step 2: Create GitHub Repository

### Option A: Using GitHub Desktop or Web Interface
1. Go to https://github.com and create a new repository
2. Name it something like `lahore-aqi-predictor`
3. Make it public (required for free Streamlit Cloud)
4. Don't initialize with README (we already have files)

### Option B: Using Git Commands
```bash
# Initialize git repository (if not already done)
git init

# Add all files except .env (already in .gitignore)
git add .

# Commit files
git commit -m "Initial commit: Lahore AQI Predictor"

# Add remote repository (replace with your GitHub repo URL)
git remote add origin https://github.com/YOUR_USERNAME/lahore-aqi-predictor.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 3: Deploy on Streamlit Cloud

### 3.1 Access Streamlit Cloud
1. Go to https://share.streamlit.io/
2. Sign in with your GitHub account
3. Click "New app"

### 3.2 Configure Deployment
1. **Repository**: Select your GitHub repository
2. **Branch**: main (or master)
3. **Main file path**: app.py
4. **App URL**: Choose a custom URL (optional)

### 3.3 Configure Secrets
1. Click "Advanced settings"
2. In the "Secrets" section, add your environment variables:

```toml
HOPSWORKS_API_KEY = "M0frBZxrMRbJqPoU.AVN7MYKqEJmGg2wKEJjtsHlGY66gD3qTFrNoAaWUk6jdL1eLAfNbKWPJIZTxCXhH"
HOPSWORKS_PROJECT_NAME = "aqiPrediction10P"
OPENWEATHER_API_KEY = "y9016ed53ea58c62106f781ed12fcfb05"
```

### 3.4 Deploy
1. Click "Deploy!"
2. Wait for the deployment to complete (usually 2-5 minutes)
3. Your app will be available at the provided URL

## Step 4: Post-Deployment

### 4.1 Monitor Deployment
- Check the deployment logs for any errors
- Test all features of your app
- Verify that weather data and predictions work correctly

### 4.2 Update Your App
To update your deployed app:
1. Make changes to your code locally
2. Commit and push to GitHub
3. Streamlit Cloud will automatically redeploy

## Troubleshooting

### Common Issues:

1. **Import Errors**: Make sure all dependencies are in `requirements.txt`
2. **Memory Issues**: Consider using `tensorflow-cpu` instead of `tensorflow`
3. **API Timeouts**: The app includes fallback to mock data if APIs fail
4. **Model Loading**: Models are cached to improve performance

### Performance Optimization:
- Use `@st.cache_resource` for model loading
- Use `@st.cache_data` for data fetching
- Consider reducing model size if deployment is slow

## Security Notes

- Never commit API keys to GitHub
- Use Streamlit Cloud secrets for sensitive data
- Regularly rotate API keys
- Monitor usage of external APIs

## Support

If you encounter issues:
1. Check Streamlit Cloud logs
2. Review the Streamlit documentation: https://docs.streamlit.io/
3. Check GitHub repository for any missing files