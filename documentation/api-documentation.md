# Smart Travel Planner API Documentation

## Overview
The Smart Travel Planner is a comprehensive multi-API integration notebook that demonstrates advanced Postman testing techniques through a real-world travel planning scenario.

## Workflow Description
This notebook orchestrates multiple APIs to create a complete travel planning experience:
1. **Location Services** - Geocode destination cities
2. **Weather Forecast** - Get current weather conditions
3. **Currency Exchange** - Calculate budget in local currency
4. **Travel Recommendations** - Generate personalized suggestions
5. **Error Handling** - Demonstrate robust error scenarios

## API Integrations

### 1. Geocoding API (OpenStreetMap Nominatim)
**Purpose**: Convert city names to geographic coordinates

**Endpoint**: `GET https://nominatim.openstreetmap.org/geocode`

**Parameters**:
- `q`: Search query (city name)
- `format`: Response format (json)
- `limit`: Maximum results (1)

**Response Handling**:
```javascript
// Extract coordinates for subsequent requests
const location = pm.response.json()[0];
pm.environment.set('destination_lat', location.lat);
pm.environment.set('destination_lon', location.lon);
```

### 2. Weather API
**Purpose**: Retrieve current weather conditions for coordinates

**Endpoint**: `GET https://api.weatherapi.com/v1/current.json`

**Parameters**:
- `q`: Coordinates (lat,lon)
- `aqi`: Include air quality (yes)

**Authentication**: API Key in header

**Response Handling**:
```javascript
// Generate travel recommendation based on weather
let recommendation = 'unknown';
if (weather.temp_c > 25 && weather.humidity < 70) {
    recommendation = 'excellent';
} else if (weather.temp_c > 15 && weather.temp_c <= 25) {
    recommendation = 'good';
} else {
    recommendation = 'consider-indoor-activities';
}
```

### 3. Currency Exchange API
**Purpose**: Get real-time exchange rates for budget planning

**Endpoint**: `GET https://api.exchangerate-api.com/v4/latest`

**Parameters**:
- `base`: Home currency code
- `symbols`: Destination currency code

**Response Handling**:
```javascript
// Calculate local budget
const exchangeRate = rates[destCurrency];
const localBudget = budget * exchangeRate;
pm.environment.set('local_budget', localBudget.toFixed(2));
```

## Data Flow Architecture

```
User Input (City, Budget) 
    ↓
Geocoding API → Coordinates
    ↓
Weather API → Current Conditions
    ↓
Currency API → Exchange Rates
    ↓
Travel Summary → Final Recommendations
```

## Environment Variables

### Input Variables (User-Configurable)
- `destination_city`: Target city name
- `home_currency`: User's currency (e.g., USD)
- `destination_currency`: Local currency (e.g., EUR)
- `travel_budget`: Budget in home currency

### Dynamic Variables (Auto-Populated)
- `destination_lat/lon`: Geographic coordinates
- `current_temp`: Temperature in Celsius
- `weather_condition`: Weather description
- `exchange_rate`: Current conversion rate
- `local_budget`: Budget in destination currency
- `travel_recommendation`: AI-generated suggestion

## Testing Patterns

### 1. Response Validation
```javascript
pm.test('API response is valid', function () {
    pm.response.to.have.status(200);
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('object');
    pm.expect(jsonData).to.have.property('required_field');
});
```

### 2. Data Chaining
```javascript
// Pre-request validation
const lat = pm.environment.get('destination_lat');
if (!lat) {
    throw new Error('Coordinates not available. Run Location Services first.');
}
```

### 3. Performance Monitoring
```javascript
// Track workflow timing
pm.environment.set('workflow_start_time', Date.now());

// Validate response time
pm.test('Response time is reasonable', function () {
    pm.expect(pm.response.responseTime).to.be.below(5000);
});
```

### 4. Error Handling
```javascript
// Handle various error scenarios
pm.test('Handles invalid location gracefully', function () {
    if (pm.response.code === 200) {
        const jsonData = pm.response.json();
        pm.expect(jsonData.length).to.equal(0);
    } else {
        pm.response.to.have.status.oneOf([400, 404, 422]);
    }
});
```

## Advanced Features

### 1. Conditional Logic
Smart recommendations based on multiple data points:
- Temperature and humidity for outdoor activities
- Exchange rates for budget adjustments
- Weather patterns for seasonal advice

### 2. Error Recovery
Graceful handling of:
- Invalid city names
- API rate limits
- Network timeouts
- Missing data scenarios

### 3. Performance Tracking
- Workflow execution time monitoring
- Individual API response time validation
- Resource usage optimization

### 4. Dynamic Data Generation
- Real-time exchange rate calculations
- Weather-based activity suggestions
- Budget recommendations in local currency

## Usage Instructions

### 1. Setup
1. Import the collection into Postman
2. Import the environment file
3. Configure API keys in environment variables
4. Set your travel preferences (city, budget, currencies)

### 2. Execution
1. Run the entire collection using Collection Runner
2. Or execute requests individually in sequence
3. Monitor the Console for detailed logging
4. Review environment variables for generated data

### 3. Customization
- Modify `destination_city` for different locations
- Adjust `travel_budget` for various scenarios
- Change currency codes for different regions
- Update API endpoints for alternative services

## Error Scenarios Covered

1. **Invalid Location Names**
   - Non-existent cities
   - Malformed query strings
   - Empty responses

2. **API Rate Limiting**
   - HTTP 429 responses
   - Quota exceeded scenarios
   - Timeout handling

3. **Data Dependencies**
   - Missing coordinates for weather lookup
   - Invalid currency codes
   - Broken data chains

4. **Network Issues**
   - Connection timeouts
   - DNS resolution failures
   - SSL certificate problems

## Best Practices Demonstrated

### 1. Modular Design
- Separate concerns for each API
- Reusable test scripts
- Clear folder organization

### 2. Comprehensive Logging
- Request/response details
- Environment variable tracking
- Performance metrics
- Error conditions

### 3. Robust Validation
- Schema validation
- Data type checking
- Boundary condition testing
- Edge case handling

### 4. Documentation
- Clear descriptions for all requests
- Inline code comments
- Usage examples
- API reference links

## Innovation Highlights

1. **Multi-API Orchestration**: Seamlessly chains 4+ different APIs
2. **Intelligent Data Flow**: Each API response feeds into subsequent requests
3. **Real-World Application**: Solves actual travel planning challenges
4. **Comprehensive Testing**: Covers happy path, edge cases, and error scenarios
5. **Performance Optimization**: Monitors and validates response times
6. **User Experience**: Provides actionable travel recommendations
