<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eryzael Perfume | Define Your Aura</title>
    <style>
        :root {
            --bg-color: #0a0a0a;
            --card-bg: #121212;
            --gold-primary: #d4af37;
            --gold-secondary: #aa841b;
            --text-light: #f5f5f5;
            --text-muted: #a0a0a0;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', 'Segoe UI', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-light);
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        header {
            text-align: center;
            margin: 40px 0;
        }

        .logo-text {
            font-size: 3rem;
            font-weight: 700;
            letter-spacing: 6px;
            color: var(--gold-primary);
            text-transform: uppercase;
            text-shadow: 0px 4px 10px rgba(212, 175, 55, 0.2);
        }

        .tagline {
            font-size: 1rem;
            color: var(--text-muted);
            letter-spacing: 2px;
            margin-top: 5px;
            text-transform: uppercase;
        }

        .main-container {
            width: 100%;
            max-width: 600px;
            background: var(--card-bg);
            border: 1px solid var(--gold-secondary);
            border-radius: 16px;
            padding: 40px 30px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7);
        }

        .section-title {
            color: var(--gold-primary);
            font-size: 1.6rem;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 20px;
        }

        .icon-container {
            margin: 20px 0;
            font-size: 3rem;
        }

        .description {
            font-size: 1.1rem;
            line-height: 1.6;
            color: var(--text-light);
            margin-bottom: 30px;
        }

        .hashtags {
            color: var(--gold-primary);
            font-weight: 500;
            letter-spacing: 1px;
            margin-bottom: 30px;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(135deg, var(--gold-primary), var(--gold-secondary));
            color: #000;
            font-weight: 600;
            text-decoration: none;
            padding: 15px 40px;
            border-radius: 30px;
            letter-spacing: 2px;
            text-transform: uppercase;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.4);
        }

        footer {
            margin-top: auto;
            padding: 40px 0 20px 0;
            text-align: center;
            font-size: 0.85rem;
            color: var(--text-muted);
            letter-spacing: 1px;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo-text">Eryzael</div>
        <div class="tagline">Perfume</div>
    </header>

    <main class="main-container">
        <h2 class="section-title">The Duo</h2>
        
        <div class="icon-container">✨🧴✨</div>

        <p class="description">
            Signature Scent Pair.<br>
            Complementary blends for day and night.
        </p>

        <p class="hashtags">#EryzaelAura &nbsp;&nbsp; #WearYourStory</p>

        <a href="#" class="cta-button">Coming Soon</a>
    </main>

    <footer>
        &copy; 2026 Eryzael Perfume. All Rights Reserved.
    </footer>

</body>
</html>

