# Getting Started

This guide will walk you through setting up the mCORE project for local development or deploying it to GitHub Pages.

### Local Development

To run the project on your local machine, you'll need a simple web server. Using a server is necessary for the application's features, like fetching JSON data, to work correctly.

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/mailman-sam/mcore.git](https://github.com/mailman-sam/mcore.git)
    ```
2.  **Set Up a Local Server:**
    * **Using Python:** If you have Python installed, navigate to the `mcore` directory in your terminal and run:
        ```bash
        # For Python 3
        python -m http.server
        ```
    * **Using Node.js:** If you have Node.js, you can install a simple server package:
        ```bash
        npm install -g serve
        serve .
        ```
    * **Using Apache:** Place the `mcore` folder in your Apache server's document root (e.g., `/var/www/html/`).
3.  **Access the Application:** Open your browser and navigate to the local address provided by your server (e.g., `http://localhost:8000` or `http://localhost/mcore/`).

### GitHub Pages Deployment

The project is ready for deployment to GitHub Pages.

1.  **Push to GitHub:** Make sure your project is pushed to a public GitHub repository.
2.  **Configure GitHub Pages:**
    * In your repository, go to **Settings > Pages**.
    * Under "Build and deployment," set the "Source" to **Deploy from a branch**.
    * Select your primary branch (e.g., `main`) and the `/ (root)` folder.
    * Click **Save**.
3.  **Your site will be live** at `https://your-username.github.io/your-repository-name/` within a few minutes.
