# E2E Tests

## What is Tested

- The app page opens and its four tabs render and switch
- The blocking policy form loads the CID's host groups without an error
- The Domain Analytics tab renders its report from the CID's firewall events (an empty report is fine)
- A custom category can be created in the app's collection

Creating, editing, and deleting blocking policies isn't tested, because it would push a real firewall policy to a host group in the test CID.

## Setup

```bash
npm ci
npx playwright install chromium
cp .env.sample .env
# Edit .env with your credentials
```

## Run Tests

```bash
npm test              # All tests
npm run test:debug    # Debug mode
npm run test:ui       # Interactive UI
```

## Environment Variables

```env
APP_NAME=foundry-sample-category-blocking
FALCON_BASE_URL=https://falcon.us-2.crowdstrike.com
FALCON_USERNAME=your-username
FALCON_PASSWORD=your-password
FALCON_AUTH_SECRET=your-mfa-secret
```
