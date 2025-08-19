# Test Scenarios and Data Sets

## 1. Comprehensive Test Data

### Valid Location Test Data
```json
{
  "test_cities": [
    {
      "name": "London",
      "country": "United Kingdom",
      "expected_lat_range": [51.3, 51.7],
      "expected_lon_range": [-0.3, 0.2],
      "currency": "GBP",
      "timezone": "Europe/London"
    },
    {
      "name": "Tokyo",
      "country": "Japan",
      "expected_lat_range": [35.5, 35.8],
      "expected_lon_range": [139.5, 139.9],
      "currency": "JPY",
      "timezone": "Asia/Tokyo"
    },
    {
      "name": "New York",
      "country": "United States",
      "expected_lat_range": [40.6, 40.9],
      "expected_lon_range": [-74.1, -73.9],
      "currency": "USD",
      "timezone": "America/New_York"
    },
    {
      "name": "Sydney",
      "country": "Australia",
      "expected_lat_range": [-34.0, -33.7],
      "expected_lon_range": [151.0, 151.3],
      "currency": "AUD",
      "timezone": "Australia/Sydney"
    },
    {
      "name": "Cape Town",
      "country": "South Africa",
      "expected_lat_range": [-34.0, -33.8],
      "expected_lon_range": [18.3, 18.5],
      "currency": "ZAR",
      "timezone": "Africa/Johannesburg"
    }
  ]
}
```

### Invalid Location Test Data
```json
{
  "invalid_locations": [
    {
      "name": "NonexistentCity12345",
      "expected_behavior": "empty_results_or_404"
    },
    {
      "name": "",
      "expected_behavior": "bad_request_400"
    },
    {
      "name": "!@#$%^&*()",
      "expected_behavior": "bad_request_or_empty"
    },
    {
      "name": "verylongcitynamethatdoesnotexistanywhere",
      "expected_behavior": "empty_results"
    }
  ]
}
```

### Budget and Currency Test Data
```json
{
  "budget_scenarios": [
    {
      "scenario": "budget_traveler",
      "budget": 500,
      "home_currency": "USD",
      "destinations": [
        {"city": "Prague", "currency": "CZK", "expected_range": [10000, 15000]},
        {"city": "Bangkok", "currency": "THB", "expected_range": [15000, 20000]}
      ]
    },
    {
      "scenario": "mid_range_traveler",
      "budget": 2000,
      "home_currency": "USD",
      "destinations": [
        {"city": "Paris", "currency": "EUR", "expected_range": [1800, 2200]},
        {"city": "London", "currency": "GBP", "expected_range": [1500, 1900]}
      ]
    },
    {
      "scenario": "luxury_traveler",
      "budget": 5000,
      "home_currency": "USD",
      "destinations": [
        {"city": "Zurich", "currency": "CHF", "expected_range": [4500, 5500]},
        {"city": "Monaco", "currency": "EUR", "expected_range": [4000, 5000]}
      ]
    }
  ]
}
```

## 2. Edge Case Test Scenarios

### Boundary Value Testing
```javascript
// Temperature boundary testing
const temperatureBoundaries = [
  { temp: -50, expected: "extreme-cold" },
  { temp: -1, expected: "freezing" },
  { temp: 0, expected: "freezing" },
  { temp: 1, expected: "cold" },
  { temp: 14, expected: "cool" },
  { temp: 15, expected: "mild" },
  { temp: 24, expected: "comfortable" },
  { temp: 25, expected: "warm" },
  { temp: 35, expected: "hot" },
  { temp: 45, expected: "extreme-heat" }
];

// Humidity boundary testing
const humidityBoundaries = [
  { humidity: 0, expected: "very-dry" },
  { humidity: 30, expected: "dry" },
  { humidity: 60, expected: "comfortable" },
  { humidity: 80, expected: "humid" },
  { humidity: 100, expected: "very-humid" }
];
```

### API Rate Limiting Scenarios
```javascript
// Rate limiting test configuration
const rateLimitTests = {
  "burst_requests": {
    "description": "Send multiple requests rapidly",
    "request_count": 10,
    "time_window": "1_second",
    "expected_behavior": "some_429_responses"
  },
  "sustained_load": {
    "description": "Steady request rate over time",
    "request_count": 100,
    "time_window": "1_minute",
    "expected_behavior": "throttling_after_limit"
  },
  "recovery_test": {
    "description": "Test recovery after rate limiting",
    "wait_time": "60_seconds",
    "expected_behavior": "normal_response_resumption"
  }
};
```

## 3. Data-Driven Test Scenarios

### Weather-Based Decision Matrix
```javascript
const weatherDecisionMatrix = [
  {
    conditions: { temp: 25, humidity: 45, condition: "sunny" },
    expected_activities: ["outdoor-sightseeing", "walking-tours", "beach-activities"],
    expected_gear: ["sunscreen", "light-clothing", "sunglasses"],
    expected_rating: "excellent"
  },
  {
    conditions: { temp: 15, humidity: 70, condition: "cloudy" },
    expected_activities: ["indoor-museums", "covered-markets", "cafes"],
    expected_gear: ["light-jacket", "umbrella"],
    expected_rating: "good"
  },
  {
    conditions: { temp: 5, humidity: 80, condition: "rain" },
    expected_activities: ["indoor-attractions", "shopping-malls", "theaters"],
    expected_gear: ["waterproof-jacket", "umbrella", "warm-clothing"],
    expected_rating: "challenging"
  },
  {
    conditions: { temp: -5, humidity: 60, condition: "snow" },
    expected_activities: ["winter-sports", "heated-venues", "short-outdoor-walks"],
    expected_gear: ["winter-coat", "boots", "gloves", "hat"],
    expected_rating: "specialized"
  }
];
```

### Currency Conversion Edge Cases
```javascript
const currencyEdgeCases = [
  {
    scenario: "very_high_inflation_currency",
    home_currency: "USD",
    dest_currency: "VND", // Vietnamese Dong
    budget: 1000,
    expected_local_range: [20000000, 25000000], // Millions
    validation: "handle_large_numbers"
  },
  {
    scenario: "high_value_currency",
    home_currency: "USD",
    dest_currency: "KWD", // Kuwaiti Dinar
    budget: 1000,
    expected_local_range: [300, 400], // Much smaller
    validation: "handle_decimal_precision"
  },
  {
    scenario: "same_currency",
    home_currency: "EUR",
    dest_currency: "EUR",
    budget: 1000,
    expected_local: 1000,
    validation: "no_conversion_needed"
  },
  {
    scenario: "cryptocurrency_simulation",
    home_currency: "USD",
    dest_currency: "BTC",
    budget: 1000,
    validation: "handle_extreme_volatility"
  }
];
```

## 4. Performance Test Scenarios

### Load Testing Configurations
```javascript
const performanceTestSuites = {
  "sequential_workflow": {
    description: "Complete workflow execution time",
    requests: ["geocoding", "weather", "currency", "summary"],
    expected_total_time: 10000, // 10 seconds
    individual_thresholds: {
      geocoding: 2000,
      weather: 3000,
      currency: 1500,
      summary: 2000
    }
  },
  "parallel_requests": {
    description: "Concurrent API calls where possible",
    concurrent_requests: ["weather", "currency"],
    expected_improvement: "30_percent_faster",
    dependencies: ["geocoding_must_complete_first"]
  },
  "stress_testing": {
    description: "High-volume request testing",
    request_pattern: "ramp_up",
    duration: "5_minutes",
    max_concurrent: 50,
    expected_degradation: "graceful"
  }
};
```

### Resource Usage Monitoring
```javascript
const resourceMonitoring = {
  memory_usage: {
    baseline: "measure_before_execution",
    during_execution: "track_peak_usage",
    after_execution: "verify_cleanup",
    threshold: "no_memory_leaks"
  },
  network_efficiency: {
    request_size: "minimize_payload",
    response_caching: "leverage_cache_headers",
    compression: "support_gzip",
    connection_reuse: "http_keep_alive"
  },
  error_rates: {
    acceptable_failure_rate: "less_than_1_percent",
    timeout_threshold: "5_seconds_max",
    retry_strategy: "exponential_backoff",
    circuit_breaker: "after_5_consecutive_failures"
  }
};
```

## 5. Security Test Scenarios

### API Key Security Testing
```javascript
const securityTestCases = {
  "invalid_api_keys": [
    {
      scenario: "empty_api_key",
      key_value: "",
      expected_status: 401,
      expected_message: "unauthorized"
    },
    {
      scenario: "malformed_api_key",
      key_value: "invalid-key-format",
      expected_status: 401,
      expected_message: "invalid_key"
    },
    {
      scenario: "expired_api_key",
      key_value: "expired-key-simulation",
      expected_status: 401,
      expected_message: "key_expired"
    }
  ],
  "injection_attempts": [
    {
      scenario: "sql_injection_in_city_param",
      city_value: "London'; DROP TABLE cities; --",
      expected_behavior: "sanitized_or_rejected"
    },
    {
      scenario: "xss_attempt_in_city_param",
      city_value: "<script>alert('xss')</script>",
      expected_behavior: "encoded_or_rejected"
    }
  ]
};
```

## 6. Integration Test Scenarios

### End-to-End Workflow Validation
```javascript
const e2eTestScenarios = [
  {
    scenario_name: "complete_travel_planning_flow",
    description: "Full workflow from city input to travel recommendations",
    steps: [
      {
        step: "user_input_validation",
        inputs: { city: "Barcelona", budget: 1500, currency: "USD" },
        validations: ["non_empty_strings", "positive_numbers", "valid_currency_codes"]
      },
      {
        step: "geocoding_execution",
        expected_outputs: ["latitude", "longitude", "display_name"],
        validations: ["coordinates_in_valid_range", "display_name_contains_city"]
      },
      {
        step: "weather_retrieval",
        expected_outputs: ["temperature", "condition", "humidity"],
        validations: ["temperature_reasonable", "condition_not_empty", "humidity_0_to_100"]
      },
      {
        step: "currency_conversion",
        expected_outputs: ["exchange_rate", "local_budget"],
        validations: ["rate_greater_than_zero", "local_budget_calculated_correctly"]
      },
      {
        step: "recommendation_generation",
        expected_outputs: ["travel_suitability", "activity_suggestions", "packing_list"],
        validations: ["suitability_rating_valid", "suggestions_relevant", "packing_appropriate"]
      }
    ],
    success_criteria: [
      "all_steps_complete_successfully",
      "data_flows_correctly_between_steps",
      "final_recommendations_actionable",
      "total_execution_time_acceptable"
    ]
  }
];
```

### Multi-User Simulation
```javascript
const multiUserTestData = {
  concurrent_users: 10,
  user_profiles: [
    {
      user_type: "budget_backpacker",
      destinations: ["Bangkok", "Prague", "Budapest"],
      budget_range: [300, 800],
      preferences: ["outdoor_activities", "local_food", "hostels"]
    },
    {
      user_type: "business_traveler",
      destinations: ["London", "New York", "Singapore"],
      budget_range: [2000, 5000],
      preferences: ["efficiency", "comfort", "central_location"]
    },
    {
      user_type: "luxury_vacationer",
      destinations: ["Paris", "Tokyo", "Sydney"],
      budget_range: [5000, 10000],
      preferences: ["premium_services", "unique_experiences", "fine_dining"]
    }
  ],
  test_duration: "30_minutes",
  expected_behavior: "no_resource_conflicts"
};
```

This comprehensive test suite covers all aspects of API testing from basic functionality to complex integration scenarios, ensuring robust validation of the Smart Travel Planner notebook.
