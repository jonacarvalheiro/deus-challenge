# Booking.com Automation Test Challenge

This project contains automated test suites for booking.com using both Cypress and Selenium WebDriver. The tests follow a specific scenario to search for hotels in Porto with predetermined check-in and check-out dates.

## 🎯 Test Scenario

The automated tests perform the following steps:

1. Navigate to https://www.booking.com
2. Enter 'Porto' as destination in the search field
3. Set check-in date to 1st of next month
4. Set check-out date to 7th of next month
5. Click Search button
6. Print total number of properties found
7. Verify check-in date is displayed correctly
8. Verify check-out date is displayed correctly
9. Print names of all properties found on the first page

## 🏗️ Project Structure

```
deus-challenge/
├── cypress/
│   ├── e2e/
│   │   ├── booking-test.cy.js          # Main Cypress test
│   │   └── booking-test-practical.cy.js # Alternative implementation
│   └── support/
│       ├── commands.js                  # Custom Cypress commands
│       └── e2e.js                      # Cypress support file
├── selenium/
│   └── test.js                         # Selenium WebDriver test
├── cypress.config.js                  # Cypress configuration
├── package.json                       # Dependencies and scripts
└── README.md                          # This file
```

## 🛠️ Technical Decisions

### Framework Choice
- **Cypress**: Chosen for its excellent developer experience, built-in test runner, automatic waiting, and excellent debugging capabilities
- **Selenium WebDriver**: Provides cross-browser compatibility and is industry standard for web automation

### Architecture Decisions

1. **Date Calculation**: Dynamically calculates next month's 1st and 7th dates to ensure tests work regardless of when they're run
2. **Selector Strategy**: Uses data-testid attributes and fallback to name/type selectors for robustness
3. **Error Handling**: Implements proper waiting strategies and error handling for dynamic content
4. **Cookie Handling**: Automatically handles cookie consent popups that may appear

### Selector Strategy
The tests use a hierarchical selector approach:
1. Primary: `data-testid` attributes (most reliable)
2. Secondary: `name` attributes for form fields
3. Fallback: CSS selectors and element types

## 📋 Prerequisites

- Node.js (version 16 or higher)
- npm or yarn
- Chrome browser (for Selenium)

## 🚀 Installation

1. Clone or extract the project
2. Navigate to the project directory:
   ```bash
   cd deus-challenge
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

## ▶️ Running the Tests

### Cypress Tests

#### Interactive Mode (Recommended for Development)
```bash
npm run cypress:open
```
This opens the Cypress Test Runner where you can select and run tests interactively.

#### Headless Mode
```bash
npm run cypress:run
```
Runs all Cypress tests in headless mode (faster, suitable for CI/CD).

#### Headed Mode
```bash
npm run cypress:run:headed
```
Runs tests in headed mode (you can see the browser).

### Selenium Tests

```bash
npm run selenium:test
```
Runs the Selenium WebDriver test using Chrome.

### Run All Tests
```bash
npm run test:all
```
Executes both Cypress and Selenium tests sequentially.

## 🔧 Configuration

### Cypress Configuration (`cypress.config.js`)
- **baseUrl**: Set to `https://www.booking.com`
- **viewportWidth/Height**: 1280x720 for consistent rendering
- **defaultCommandTimeout**: 10 seconds for element interactions
- **pageLoadTimeout**: 30 seconds for page loads

### Selenium Configuration
- **Browser**: Chrome with optimized options
- **Window Size**: 1280x720
- **Timeouts**: 10s implicit, 30s page load

## 🚨 Known Limitations

1. **Selector Brittleness**: Booking.com frequently changes their UI and selectors, requiring test updates
2. **Anti-Bot Measures**: The site may implement CAPTCHA or rate limiting
3. **Regional Differences**: Booking.com may show different interfaces based on location
4. **Dynamic Content**: Property availability and pricing change constantly
5. **Current Status**: Tests need selector updates to match current booking.com DOM structure

## 📋 Current Test Status

The project includes both traditional and Page Object Model (POM) implementations:

### ✅ Completed Features
- **Project Structure**: Complete with package.json, dependencies, and configuration
- **Page Object Model**: Implemented for both Cypress and Selenium
- **Test Framework**: Both Cypress and Selenium test suites created
- **Documentation**: Comprehensive README with setup instructions

### ⚠️ Current Issues
- **Selector Updates Needed**: The tests use placeholder selectors that need to be updated to match booking.com's current DOM structure
- **Dynamic UI**: Booking.com's interface changes frequently, requiring ongoing maintenance

### 🔧 How to Make Tests Work

1. **Inspect Current DOM**: Use browser dev tools to find current selectors
2. **Update Selectors**: Replace placeholder selectors in page objects with actual ones
3. **Test Incrementally**: Start with basic navigation, then add form interactions
4. **Handle Dynamic Content**: Add proper waits and retry logic

## 🔍 Troubleshooting

### Common Issues

1. **Tests Fail Due to Selectors**: 
   - Booking.com frequently updates their UI
   - Update selectors in the test files based on current DOM structure

2. **Timeout Errors**:
   - Increase timeout values in configuration
   - Check internet connection and site availability

3. **Cookie Popup Issues**:
   - The test includes automatic cookie handling
   - Manual intervention may be needed if popup logic changes

4. **Date Selection Issues**:
   - Ensure the calculated dates are valid
   - Check if booking.com's calendar widget has changed

### Debug Mode

For Cypress:
```bash
npx cypress open --config video=true,screenshotOnRunFailure=true
```

For Selenium, modify the test file to add:
```javascript
options.addArguments('--disable-headless'); // Remove headless mode
```

## 📊 Test Output

Both test implementations will output:
- Total number of properties found
- Check-in date verification
- Check-out date verification  
- List of property names from the first results page

Example output:
```
Total number of properties found: 25
Check-in date displayed: 1
Check-out date displayed: 7
Property 1: Hotel Example Porto
Property 2: Porto City Hotel
...
```

## 🧪 Test Maintenance

To maintain these tests:

1. **Regular Execution**: Run tests regularly to catch UI changes
2. **Selector Updates**: Update selectors when booking.com changes their DOM
3. **Configuration Tuning**: Adjust timeouts based on site performance
4. **Error Handling**: Enhance error handling for new edge cases

## 📝 Future Improvements

1. **Page Object Model**: Implement POM for better maintainability
2. **Data-Driven Testing**: Use external data files for test parameters
3. **Cross-Browser Testing**: Extend Selenium tests to multiple browsers
4. **CI/CD Integration**: Add GitHub Actions or similar for automated testing
5. **Reporting**: Implement detailed test reporting with screenshots
6. **Parallel Execution**: Configure tests to run in parallel for faster execution

## 🤝 Contributing

When updating tests:
1. Maintain the existing test structure
2. Update selectors carefully and test thoroughly
3. Document any significant changes
4. Ensure both Cypress and Selenium implementations work consistently

## 📄 License

This project is created for demonstration purposes as part of a technical challenge.
