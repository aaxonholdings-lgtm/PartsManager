# PartsManager

This is the PartsManager web application, designed to manage parts inventory. It is hosted on Firebase Hosting and connects to the existing SalesPipeline Firestore database.

## Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn

## Setup

1.  Clone the repository.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Configure Firebase:
    -   Update `src/firebase.js` with the correct Firebase configuration keys. You can find these in the Firebase Console under Project Settings for the PartsManager app (or SalesPipeline project if reusing the same project for auth/hosting).

## Development

To run the application locally:

```bash
npm run dev
```

## Build

To build the application for production:

```bash
npm run build
```

The build output will be in the `dist` directory.

## Deployment

To deploy to Firebase Hosting:

1.  Install Firebase CLI: `npm install -g firebase-tools`
2.  Login: `firebase login`
3.  Build the app: `npm run build`
4.  Deploy: `firebase deploy`
