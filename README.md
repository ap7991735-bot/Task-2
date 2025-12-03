# Task-2 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Startup Landing Page</title>
    <link rel="stylesheet" href="styles.css" />
</head>

<body>
    <!-- Header -->
    <header class="header">
        <div class="logo">BrightStart</div>
        <nav class="nav">
            <a href="#features">Features</a>
            <a href="#testimonials">Testimonials</a>
            <a href="#footer">Contact</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Build Smarter. Launch Faster.</h1>
        <p>BrightStart helps startups accelerate growth with powerful tools built for efficiency.</p>
        <button class="cta-btn">Get Started</button>
    </section>

    <!-- Features Section -->
    <section id="features" class="features">
        <h2>Features</h2>
        <div class="feature-grid">
            <div class="feature-card">
                <h3>⚡ Fast Deployment</h3>
                <p>Launch your product in minutes with automated workflows.</p>
            </div>
            <div class="feature-card">
                <h3>📊 Analytics</h3>
                <p>Track your product metrics with real-time dashboards.</p>
            </div>
            <div class="feature-card">
                <h3>🔒 Security</h3>
                <p>Enterprise-grade protection for your app and data.</p>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials" class="testimonials">
        <h2>What People Say</h2>
        <div class="testimonials-container">
            <div class="testimonial">
                <p>“BrightStart boosted our productivity by 50%. Incredible!”</p>
                <span>- Alex R.</span>
            </div>
            <div class="testimonial">
                <p>“The analytics tools helped us understand our users instantly.”</p>
                <span>- Melissa D.</span>
            </div>
            <div class="testimonial">
                <p>“A must-have platform for every launching startup.”</p>
                <span>- Jordan K.</span>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="footer" class="footer">
        <p>© 2025 BrightStart. All rights reserved.</p>
    </footer>

</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, Helvetica, sans-serif;
}

body {
    line-height: 1.6;
}

/* Header */
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 40px;
    background: #ffffff;
    box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    position: sticky;
    top: 0;
}

.logo {
    font-size: 1.5rem;
    font-weight: bold;
    color: #2c3e50;
}

.nav a {
    margin-left: 20px;
    text-decoration: none;
    color: #2c3e50;
    font-weight: 500;
}

/* Hero Section */
.hero {
    height: 70vh;
    padding: 0 20px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #4e73df, #1cc88a);
    text-align: center;
    color: white;
}

.hero h1 {
    font-size: 2.8rem;
    margin-bottom: 10px;
}

.hero p {
    max-width: 600px;
    margin-bottom: 20px;
}

.cta-btn {
    padding: 12px 24px;
    font-size: 1rem;
    background: white;
    color: #1cc88a;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

/* Features */
.features {
    padding: 60px 20px;
    text-align: center;
}

.feature-grid {
    margin-top: 40px;
    display: grid;
    gap: 30px;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}

.feature-card {
    padding: 20px;
    background: #f8f9fc;
    border-radius: 8px;
    box-shadow: 0 2px 6px rgba(0,0,0,0.08);
}

/* Testimonials */
.testimonials {
    padding: 60px 20px;
    background: #eef2f7;
    text-align: center;
}

.testimonials-container {
    display: flex;
    flex-direction: column;
    gap: 20px;
    max-width: 900px;
    margin: auto;
}

.testimonial {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 6px rgba(0,0,0,0.08);
}

/* Footer */
.f
