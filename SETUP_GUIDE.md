# Quick Setup Guide for Postman Notebook Challenge

## **WHAT you need (2 minutes setup):**
Only 1 free API key is required! The others work without keys.

## **HOW to set up:**

### Step 1: Get Weather API Key (FREE)
1. Go to: https://www.weatherapi.com/signup.aspx
2. Sign up with your email (free account)
3. Copy your API key from the dashboard
4. It looks like: `abc123def456ghi789` (32 characters)

### Step 2: Import into Postman
1. Open Postman
2. Click **Import** button
3. Drag both files:
   - `smart-travel-planner.postman_collection.json`
   - `travel-planner.postman_environment.json`

### Step 3: Configure Environment
1. In Postman, select **Travel Planner Environment** (top right)
2. Click the eye icon next to environment name
3. Click **Edit**
4. Find `weather_api_key` and replace `GET_FREE_KEY_FROM_WEATHERAPI_COM` with your actual key
5. Save the environment

### Step 4: Test the Collection
1. Open the **Smart Travel Planner** collection
2. Click **Run collection** (or use Runner)
3. Select **Travel Planner Environment**
4. Click **Run Smart Travel Planner**

## **WHY this works:**
- **Geocoding**: OpenStreetMap is free, no key needed
- **Weather**: WeatherAPI gives 1000 free requests/month
- **Currency**: ExchangeRate-API has free tier
- **Travel Summary**: Mock endpoint for demonstration

## **Test with these cities:**
- London (works great)
- Tokyo (good example)
- Paris (popular destination)
- Sydney (different timezone)

## **Expected Results:**
```
✅ Location found: London, Greater London, England, United Kingdom
✅ Weather: 18°C, Partly cloudy
✅ Budget: $1000 USD = £789.45 GBP
✅ Recommendation: Good weather for walking tours
✅ Total time: ~3 seconds
```

## **Troubleshooting:**

### If geocoding fails:
- Check city name spelling
- Try "London, UK" instead of just "London"

### If weather fails:
- Verify your API key is correct
- Check you have requests remaining (free = 1000/month)

### If currency fails:
- Try different currency codes (USD, EUR, GBP)
- Check internet connection

### If everything fails:
- Make sure environment is selected
- Check console for error messages
- Run requests individually first

The collection demonstrates:
- ✅ Multi-API integration
- ✅ Data chaining between requests  
- ✅ Error handling
- ✅ Performance monitoring
- ✅ Real-world application
