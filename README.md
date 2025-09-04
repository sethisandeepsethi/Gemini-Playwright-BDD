# Gemini Playwright BDD

This project is a Behavior-Driven Development (BDD) test automation framework using Playwright and TypeScript, designed for end-to-end testing of web applications. It leverages feature files written in Gherkin syntax and provides utilities for running and managing tests.

## Features
- BDD-style test cases using Gherkin feature files
- Playwright for browser automation
- TypeScript for type safety and maintainability
- Utilities for test execution and reporting

## Project Structure
```
├── output.md                # Test output and reports
├── package.json             # Project dependencies and scripts
├── tsconfig.json            # TypeScript configuration
├── tests/                   # Test-related files
│   ├── runner.ai.ts         # Main test runner (AI integration)
│   ├── runner.utils.ts      # Utility functions for test runner
│   └── features/            # Gherkin feature files
│       ├── AddToCart.feature
│       ├── EmptyCart.feature
│       ├── InvalidLogin.feature
│       └── Login.feature
```

## Getting Started

### Prerequisites
- Node.js (v16 or higher recommended)
- npm or yarn

### Installation
1. Clone the repository:
   ```sh
   git clone <repo-url>
   cd gemini-pw-bdd
   ```
2. Install dependencies:
   ```sh
   npm install
   # or
   yarn install
   ```

### Running Tests
To execute all BDD tests:
```sh
npm test
```
Or use a custom script defined in `package.json`.

### Adding New Tests
- Add new `.feature` files in the `tests/features/` directory.
- Implement step definitions and utilities in TypeScript files under `tests/`.

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License
This project is licensed under the MIT License.
