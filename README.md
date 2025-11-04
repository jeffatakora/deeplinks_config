# MyHealthCop Website - Deep Link Handler

## Project Overview

This project contains the static web files for MyHealthCop's deep linking and app redirection service. It is hosted on Firebase Hosting and serves as an intermediary to intelligently handle links shared for the MyHealthCop mobile application.

The primary purpose of this website is to:
1.  Detect the user's device (iOS or Android).
2.  Determine the target environment (Production, Staging, or Development) based on the URL's hostname.
3.  Attempt to open the MyHealthCop app directly via a deep link (Universal Links for iOS, and Android Intents).
4.  If the app is not installed, redirect the user to the appropriate destination:
    -   **Production**: Apple App Store or Google Play Store.
    -   **Staging/Development**: A page or alert with instructions to download the app from Firebase App Distribution.

## Project Structure

The repository is organized into directories corresponding to different deployment environments:

-   `public/`: Contains the `index.html` and `404.html` for the **production** environment.
-   `public_dev/`: Contains the files for the **development** environment.
-   `public_stg/`: Contains the files for the **staging** environment.
-   `deployment_scripts.sh`: A utility script to deploy all three environments to Firebase Hosting.
-   `firebase.json`: The Firebase configuration file that defines hosting targets and rewrite rules.

## Running the Project

### Prerequisites

-   Node.js installed.
-   Firebase CLI installed and authenticated (`firebase login`).

### Local Development

You can test the redirection logic locally by serving the static files.

1.  **Start the local server:**
    To serve the production version, run:
    ```bash
    firebase serve --only hosting:mhc-main-project
    ```
    To serve a different environment, change the target:
    ```bash
    firebase serve --only hosting:dev-mhc-main-project # For dev
    firebase serve --only hosting:stg-mhc-main-project # For staging
    ```

2.  **Access the site:**
    Open your browser to `http://localhost:5000`. Note that environment-specific logic based on hostname (e.g., `dev-` or `stg-`) will not work as expected and will default to production settings.

### Deployment

To deploy the websites to Firebase Hosting, run the deployment script. Ensure you have the necessary permissions for the Firebase projects.

```bash
sh ./deployment_scripts.sh
```

This will execute the commands to deploy each environment to its configured Firebase Hosting site.