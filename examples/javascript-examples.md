# JavaScript Code Examples for Postman Tests

## 1. Advanced Response Validation

### Schema Validation
```javascript
// Validate JSON schema structure
const schema = {
    type: "object",
    properties: {
        location: {
            type: "object",
            properties: {
                lat: { type: "number" },
                lon: { type: "number" },
                display_name: { type: "string" }
            },
            required: ["lat", "lon", "display_name"]
        }
    },
    required: ["location"]
};

pm.test('Response matches expected schema', function () {
    const jsonData = pm.response.json();
    pm.expect(tv4.validate(jsonData, schema)).to.be.true;
});
```

### Data Type Validation
```javascript
// Comprehensive data type checking
pm.test('All data types are correct', function () {
    const response = pm.response.json();
    
    // Number validations
    pm.expect(response.latitude).to.be.a('number');
    pm.expect(response.latitude).to.be.within(-90, 90);
    
    // String validations
    pm.expect(response.city_name).to.be.a('string');
    pm.expect(response.city_name).to.have.lengthOf.at.least(1);
    
    // Array validations
    pm.expect(response.features).to.be.an('array');
    pm.expect(response.features).to.have.lengthOf.at.least(1);
});
```

## 2. Dynamic Data Chaining

### Cross-Request Data Flow
```javascript
// Extract and prepare data for next request
pm.test('Extract coordinates for weather lookup', function () {
    if (pm.response.code === 200) {
        const locationData = pm.response.json()[0];
        
        // Store coordinates
        pm.environment.set('lat', locationData.lat);
        pm.environment.set('lon', locationData.lon);
        
        // Create formatted query string for weather API
        const weatherQuery = `${locationData.lat},${locationData.lon}`;
        pm.environment.set('weather_coordinates', weatherQuery);
        
        // Log for debugging
        console.log(`Coordinates set: ${weatherQuery}`);
    }
});
```

### Conditional Request Execution
```javascript
// Pre-request script to validate dependencies
const requiredVars = ['lat', 'lon', 'api_key'];
const missingVars = [];

requiredVars.forEach(varName => {
    if (!pm.environment.get(varName)) {
        missingVars.push(varName);
    }
});

if (missingVars.length > 0) {
    throw new Error(`Missing required variables: ${missingVars.join(', ')}`);
}

// Log successful validation
console.log('All required variables present. Proceeding with request.');
```

## 3. Error Handling Patterns

### Graceful Error Recovery
```javascript
// Handle multiple error scenarios
pm.test('API handles errors gracefully', function () {
    if (pm.response.code >= 400) {
        // Log error details
        console.log(`Error ${pm.response.code}: ${pm.response.status}`);
        
        // Check for error message
        try {
            const errorData = pm.response.json();
            pm.expect(errorData).to.have.property('error');
            pm.expect(errorData.error).to.be.a('string');
            
            // Store error info for subsequent requests
            pm.environment.set('last_error', errorData.error);
        } catch (e) {
            console.log('Non-JSON error response');
        }
    } else {
        // Clear previous errors on success
        pm.environment.unset('last_error');
    }
});
```

### Retry Logic Implementation
```javascript
// Smart retry mechanism for failed requests
const maxRetries = 3;
const currentRetry = parseInt(pm.environment.get('retry_count') || '0');

if (pm.response.code >= 500 && currentRetry < maxRetries) {
    // Increment retry counter
    pm.environment.set('retry_count', (currentRetry + 1).toString());
    
    // Set delay before retry
    setTimeout(() => {
        console.log(`Retrying request (attempt ${currentRetry + 1}/${maxRetries})`);
        postman.setNextRequest(pm.info.requestName);
    }, 1000 * Math.pow(2, currentRetry)); // Exponential backoff
} else {
    // Reset retry counter on success or max retries reached
    pm.environment.unset('retry_count');
    
    if (currentRetry >= maxRetries) {
        console.log('Max retries reached. Moving to next request.');
    }
}
```

## 4. Performance Testing

### Response Time Monitoring
```javascript
// Comprehensive performance tracking
pm.test('Performance within acceptable limits', function () {
    const responseTime = pm.response.responseTime;
    
    // Different thresholds for different request types
    const thresholds = {
        'geocode': 2000,    // Geocoding: 2 seconds
        'weather': 3000,    // Weather: 3 seconds
        'currency': 1000,   // Currency: 1 second
        'default': 5000     // Default: 5 seconds
    };
    
    const requestType = pm.info.requestName.toLowerCase();
    let threshold = thresholds.default;
    
    // Find matching threshold
    Object.keys(thresholds).forEach(key => {
        if (requestType.includes(key)) {
            threshold = thresholds[key];
        }
    });
    
    pm.expect(responseTime).to.be.below(threshold);
    
    // Log performance metrics
    console.log(`${pm.info.requestName}: ${responseTime}ms (threshold: ${threshold}ms)`);
});
```

### Workflow Timing Analysis
```javascript
// Track entire workflow performance
const workflowSteps = [
    'geocoding_time',
    'weather_time',
    'currency_time',
    'summary_time'
];

// Store individual step time
const stepName = pm.info.requestName.toLowerCase().replace(/\s+/g, '_') + '_time';
pm.environment.set(stepName, pm.response.responseTime.toString());

// Calculate total time if this is the final step
if (pm.info.requestName.includes('Travel Summary')) {
    let totalTime = 0;
    const stepTimes = {};
    
    workflowSteps.forEach(step => {
        const time = parseInt(pm.environment.get(step) || '0');
        stepTimes[step] = time;
        totalTime += time;
    });
    
    pm.environment.set('total_workflow_time', totalTime.toString());
    
    // Performance analysis
    console.log('=== WORKFLOW PERFORMANCE ANALYSIS ===');
    Object.entries(stepTimes).forEach(([step, time]) => {
        const percentage = ((time / totalTime) * 100).toFixed(1);
        console.log(`${step}: ${time}ms (${percentage}%)`);
    });
    console.log(`Total workflow time: ${totalTime}ms`);
    
    // Performance test
    pm.test('Total workflow time acceptable', function () {
        pm.expect(totalTime).to.be.below(15000); // 15 seconds total
    });
}
```

## 5. Data Transformation

### Currency Calculations
```javascript
// Advanced currency conversion with formatting
pm.test('Calculate accurate budget conversion', function () {
    if (pm.response.code === 200) {
        const rates = pm.response.json().rates;
        const homeCurrency = pm.environment.get('home_currency');
        const destCurrency = pm.environment.get('destination_currency');
        const budget = parseFloat(pm.environment.get('travel_budget'));
        
        // Get exchange rate
        const rate = rates[destCurrency];
        pm.expect(rate).to.be.a('number');
        pm.expect(rate).to.be.greaterThan(0);
        
        // Calculate converted amount
        const convertedBudget = budget * rate;
        
        // Format for different currencies
        const formatCurrency = (amount, currency) => {
            const formatters = {
                'USD': new Intl.NumberFormat('en-US', {
                    style: 'currency',
                    currency: 'USD'
                }),
                'EUR': new Intl.NumberFormat('de-DE', {
                    style: 'currency',
                    currency: 'EUR'
                }),
                'GBP': new Intl.NumberFormat('en-GB', {
                    style: 'currency',
                    currency: 'GBP'
                })
            };
            
            return formatters[currency] ? 
                formatters[currency].format(amount) : 
                `${amount.toFixed(2)} ${currency}`;
        };
        
        // Store formatted values
        pm.environment.set('local_budget', convertedBudget.toFixed(2));
        pm.environment.set('formatted_home_budget', formatCurrency(budget, homeCurrency));
        pm.environment.set('formatted_local_budget', formatCurrency(convertedBudget, destCurrency));
        
        console.log(`Budget conversion: ${formatCurrency(budget, homeCurrency)} → ${formatCurrency(convertedBudget, destCurrency)}`);
    }
});
```

### Weather Analysis
```javascript
// Intelligent weather-based recommendations
pm.test('Generate weather-based recommendations', function () {
    if (pm.response.code === 200) {
        const weather = pm.response.json().current;
        const temp = weather.temp_c;
        const humidity = weather.humidity;
        const windSpeed = weather.wind_kph;
        const condition = weather.condition.text.toLowerCase();
        
        // Advanced recommendation logic
        let recommendations = [];
        let suitability = 'unknown';
        
        // Temperature analysis
        if (temp >= 25) {
            recommendations.push('great-for-outdoor-activities');
            suitability = 'excellent';
        } else if (temp >= 15) {
            recommendations.push('comfortable-for-walking');
            suitability = 'good';
        } else if (temp >= 5) {
            recommendations.push('dress-warmly');
            suitability = 'fair';
        } else {
            recommendations.push('indoor-activities-recommended');
            suitability = 'poor';
        }
        
        // Humidity analysis
        if (humidity > 80) {
            recommendations.push('high-humidity-prepare-accordingly');
        }
        
        // Wind analysis
        if (windSpeed > 20) {
            recommendations.push('windy-conditions-secure-belongings');
        }
        
        // Condition-specific advice
        if (condition.includes('rain')) {
            recommendations.push('bring-umbrella');
            suitability = 'challenging';
        } else if (condition.includes('snow')) {
            recommendations.push('winter-clothing-essential');
            suitability = 'challenging';
        } else if (condition.includes('sunny')) {
            recommendations.push('bring-sunscreen');
        }
        
        // Store comprehensive data
        pm.environment.set('weather_suitability', suitability);
        pm.environment.set('weather_recommendations', recommendations.join(','));
        pm.environment.set('detailed_weather_analysis', JSON.stringify({
            temperature: temp,
            humidity: humidity,
            windSpeed: windSpeed,
            condition: condition,
            suitability: suitability,
            recommendations: recommendations
        }));
        
        console.log(`Weather Analysis: ${suitability} conditions`);
        console.log(`Recommendations: ${recommendations.join(', ')}`);
    }
});
```

## 6. Advanced Testing Patterns

### State Machine Testing
```javascript
// Implement state machine for workflow validation
const WorkflowState = {
    INITIAL: 'initial',
    LOCATION_FOUND: 'location_found',
    WEATHER_RETRIEVED: 'weather_retrieved',
    CURRENCY_CONVERTED: 'currency_converted',
    SUMMARY_GENERATED: 'summary_generated',
    ERROR: 'error'
};

// Get current state
let currentState = pm.environment.get('workflow_state') || WorkflowState.INITIAL;

// State transition logic
pm.test('Valid state transition', function () {
    const requestName = pm.info.requestName;
    let expectedStates = [];
    let nextState = currentState;
    
    if (requestName.includes('Coordinates')) {
        expectedStates = [WorkflowState.INITIAL];
        nextState = pm.response.code === 200 ? 
            WorkflowState.LOCATION_FOUND : WorkflowState.ERROR;
    } else if (requestName.includes('Weather')) {
        expectedStates = [WorkflowState.LOCATION_FOUND];
        nextState = pm.response.code === 200 ? 
            WorkflowState.WEATHER_RETRIEVED : WorkflowState.ERROR;
    } else if (requestName.includes('Currency')) {
        expectedStates = [WorkflowState.WEATHER_RETRIEVED, WorkflowState.LOCATION_FOUND];
        nextState = pm.response.code === 200 ? 
            WorkflowState.CURRENCY_CONVERTED : WorkflowState.ERROR;
    } else if (requestName.includes('Summary')) {
        expectedStates = [WorkflowState.CURRENCY_CONVERTED];
        nextState = pm.response.code === 200 ? 
            WorkflowState.SUMMARY_GENERATED : WorkflowState.ERROR;
    }
    
    // Validate state transition
    pm.expect(expectedStates).to.include(currentState);
    
    // Update state
    pm.environment.set('workflow_state', nextState);
    pm.environment.set('previous_state', currentState);
    
    console.log(`State transition: ${currentState} → ${nextState}`);
});
```

This comprehensive collection demonstrates advanced Postman testing techniques with real-world applications, covering everything from basic API testing to complex workflow orchestration and error handling patterns.
