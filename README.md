<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>SIT Nagpur News Portal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
        }
        header {
            background-color: #004aad;
            color: white;
            padding: 15px 0;
            text-align: center;
            font-weight: bold;
            font-size: 24px;
        }
        nav {
            background-color: #0057d9;
            padding: 10px 0;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: 600;
        }

        .news-ticker-container {
            background-color: black;
            color: white;
            overflow: hidden;
            white-space: nowrap;
            box-sizing: border-box;
            padding: 10px 0;
        }
        .news-ticker {
            display: inline-block;
            padding-left: 100%;
            animation: marquee 15s linear infinite;
        }
        @keyframes marquee {
            0%   { transform: translateX(0); }
            100% { transform: translateX(-100%); }
        }

        .content {
            display: flex;
            justify-content: space-between;
            padding: 20px;
        }
        .tech-news, .register {
            width: 45%;
        }
        .register button {
            background-color: #004aad;
            color: white;
            border: none;
            padding: 8px 15px;
            cursor: pointer;
            border-radius: 4px;
            font-weight: 600;
        }

        .tech-news img {
            max-width: 120px;
            margin-top: 10px;
        }

        footer {
            background-color: #004aad;
            color: white;
            text-align: center;
            padding: 10px 0;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <header>SIT Nagpur News Portal</header>

    <nav>
        <a href="#">SIT Website</a>
        <a href="#">Latest News</a>
        <a href="#">Contact Us</a>
    </nav>

    <!-- News Ticker in Center -->
    <div class="news-ticker-container">
        <div class="news-ticker">
            Open 2025 | Hackathon at SIT | Industrial Visit to Infosys | Workshop on Web Development
        </div>
    </div>

    <div class="content">
        <div class="tech-news">
            <h3>Tech News</h3>
            <p>Stay updated on technology trends and AI advancements.</p>
            <img src="https://"OpenAI Logo" />
        </div>

        <div class="register">
            <h3>Register Now</h3>
            <p>Click below to join upcoming events.</p>
            <button>Register</button>
        </div>
    </div>

    <footer>
        Contact: info@sitnagpur.ac.in | Phone: +91-1234567890
    </footer>
</body>
</html>
