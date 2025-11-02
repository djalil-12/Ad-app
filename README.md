# Ad Reward App (Single File Edition)

A simple application for earning rewards by watching ads and completing tasks. This version is consolidated into a single HTML file for maximum portability and ease of use.

---

## ✨ Features

-   **Google Account Sign-In:** Secure and easy login for users.
-   **Earn Points:** Watch ads to accumulate reward points.
-   **Complete Tasks:** Engage with multi-step tasks for bonus rewards.
-   **Withdraw Earnings:** Request withdrawals via PayPal (requires backend setup).
-   **History Tracking:** View a complete history of all withdrawal requests.
-   **Profile Management:** Users can update their name and verify their phone number.
-   **Multi-language Support:** Seamlessly switch between English & Arabic with full RTL support.
-   **Responsive Design:** Fully functional and looks great on both mobile and desktop.

---

## 🚀 Tech Stack

-   **Frontend:** HTML, Tailwind CSS (via CDN), React (via CDN), Babel Standalone
-   **Backend (Example):** A separate Node.js server is required for withdrawal functionality.

---

## 🛠️ Getting Started

### Running the App

There is no build process or installation required. Simply **open the `index.html` file in your web browser**.

### Running the (Optional) Backend

To enable the withdrawal functionality, you need to run the example backend server. A basic Node.js server is provided in the `server` directory of the original project structure.

1.  **Prerequisites:** [Node.js](https://nodejs.org/) (v18 or higher) and a [Firebase project](https://firebase.google.com/).

2.  **Run the Server:**
    ```bash
    # (Assuming you have the 'server' directory from the original project)
    # Navigate to the server directory
    cd server

    # Install dependencies
    npm install

    # IMPORTANT: Configure Firebase credentials in `server/withdrawal.js`

    # Start the server
    npm start
    ```
    The backend will run on `http://localhost:3001` by default.

---

## 🚀 Deployment

### Step 1: Deploying the Frontend

Since the frontend is a single `index.html` file, you can host it on any static hosting service like [GitHub Pages](https://pages.github.com/), [Netlify](https://www.netlify.com/), or [Vercel](https://vercel.com/).

1.  Create a new repository on GitHub.
2.  Upload the `index.html` file.
3.  Go to your repository's **Settings -> Pages**.
4.  Under "Build and deployment", select **Deploy from a branch**.
5.  Choose the `main` branch and `/(root)` folder, then click **Save**.
6.  Your app will be live at `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/`.

### Step 2: Deploying the Backend

The backend server must be deployed on a service that supports Node.js, such as [Render](https://render.com/) or [Heroku](https://www.heroku.com/). See the instructions in the original project's `README.md` for a detailed guide on deploying the `server` directory to Render.

### Step 3: Connecting Frontend to Backend

1.  After deploying your backend, you will get a public URL (e.g., `https://my-reward-server.onrender.com`).
2.  Open your `index.html` file.
3.  Find the `WithdrawalTab` component in the script and locate this line:
    ```javascript
    const API_BASE_URL = 'https://your-backend-server-url.com';
    ```
4.  Replace the placeholder URL with your actual live backend URL.
5.  Save the `index.html` file and re-upload it to your static hosting service.

---

## ⚠️ Important Configuration Notes

-   **Google Client ID:** For Google Sign-In to work on your deployed site, you must add your site's URL (e.g., `https://YOUR_USERNAME.github.io`) to the "Authorized JavaScript origins" list for your client ID in the [Google Cloud Console](https://console.cloud.google.com/).

-   **Ad Network:** The ad URL in `index.html` is a placeholder. You should replace this with your actual ad network provider's URL.
