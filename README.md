<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TypoMaster - Master Your Typing Skills</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #667eea;
        }

        .hero {
            text-align: center;
            padding: 120px 0 80px;
            color: white;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .cta-button {
            display: inline-block;
            background: #ff6b6b;
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-size: 1.2rem;
            font-weight: bold;
            transition: all 0.3s;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.6);
        }

        .section {
            padding: 80px 0;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            margin: 40px 0;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1);
        }

        .section h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .feature-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: pointer;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(0,0,0,0.15);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        #typing-test {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .test-area {
            background: #f8f9fa;
            padding: 2rem;
            border-radius: 15px;
            margin: 2rem 0;
            min-height: 200px;
            font-size: 1.2rem;
            line-height: 1.6;
            border: 2px solid #e9ecef;
            resize: vertical;
        }

        .test-controls {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
            margin: 1rem 0;
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-primary {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
        }

        .btn-success {
            background: #51cf66;
            color: white;
        }

        .btn-danger {
            background: #ff6b6b;
            color: white;
        }

        .stats {
            display: flex;
            justify-content: space-around;
            margin: 2rem 0;
            font-size: 1.2rem;
            font-weight: bold;
        }

        .stat {
            text-align: center;
        }

        .stat-value {
            font-size: 2rem;
            color: #667eea;
        }

        .tips-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .tip-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem;
            border-radius: 15px;
            position: relative;
            overflow: hidden;
        }

        .tip-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #ff6b6b, #51cf66, #ffd43b);
        }

        .courses-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .course-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 15px 40px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .course-card:hover {
            transform: translateY(-10px);
        }

        .course-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem;
            text-align: center;
        }

        .course-body {
            padding: 2rem;
        }

        .price {
            font-size: 1.5rem;
            font-weight: bold;
            color: #51cf66;
        }

        footer {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 3rem 0;
            margin-top: 4rem;
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .stats {
                flex-direction: column;
                gap: 1rem;
            }
        }

        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <header>
        <nav class="container">
            <div class="logo">TypoMaster</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#test">Typing Test</a></li>
                <li><a href="#games">Games</a></li>
                <li><a href="#tips">Tips</a></li>
                <li><a href="#courses">Courses</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="container">
            <h1>Master Your Typing</h1>
            <p>Boost your productivity with our interactive typing tests, fun games, expert tips, and professional courses</p>
            <a href="#test" class="cta-button">Start Typing Test</a>
        </div>
    </section>

    <section id="test" class="section">
        <div class="container">
            <h2>Typing Speed Test</h2>
            <div id="typing-test">
                <div id="test-text" class="test-area">Click "Start Test" to begin. Type the text below as quickly and accurately as possible. Practice regularly to improve your WPM and accuracy!</div>
                <div class="test-controls">
                    <button id="startTest" class="btn btn-primary">Start Test</button>
                    <button id="resetTest" class="btn btn-danger" style="display: none;">Reset</button>
                </div>
                <div class="stats" id="stats" style="display: none;">
                    <div class="stat">
                        <div class="stat-value" id="wpm">0</div>
                        <div>WPM</div>
                    </div>
                    <div class="stat">
                        <div class="stat-value" id="accuracy">0%</div>
                        <div>Accuracy</div>
                    </div>
                    <div class="stat">
                        <div class="stat-value" id="time">0</div>
                        <div>Seconds</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="games" class="section">
        <div class="container">
            <h2>Typing Games</h2>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🎮</div>
                    <h3>Word Storm</h3>
                    <p>Falling words challenge - type fast to clear the screen!</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">⚡</div>
                    <h3>Lightning Type</h3>
                    <p>60-second speed challenge with increasing difficulty</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🎯</div>
                    <h3>Accuracy Master</h3>
                    <p>Perfect your precision with accuracy-focused challenges</p>
                </div>
            </div>
        </div>
    </section>

    <section id="tips" class="section">
        <div class="container">
            <h2>Expert Typing Tips</h2>
            <div class="tips-grid">
                <div class="tip-card">
                    <h3>1. Proper Posture</h3>
                    <p>Sit straight with feet flat, elbows at 90°, wrists straight. Keep screen at eye level.</p>
                </div>
                <div class="tip-card">
                    <h3>2. Home Row Position</h3>
                    <p>Place fingers on ASDF (left) and JKL; (right). This is your "home base".</p>
                </div>
                <div class="tip-card">
                    <h3>3. Touch Typing</h3>
                    <p>Don't look at keyboard! Focus on screen. Muscle memory will develop.</p>
                </div>
                <div class="tip-card">
                    <h3>4. Practice Daily</h3>
                    <p>15-30 minutes daily is better than 2 hours once a week. Consistency is key!</p>
                </div>
            </div>
        </div>
    </section>

    <section id="courses" class="section">
        <div class="container">
            <h2>Professional Courses</h2>
            <div class="courses-grid">
                <div class="course-card">
                    <div class="course-header">
                        <h3>Programmer Pro</h3>
                        <p>Master coding shortcuts & symbols</p>
                    </div>
                    <div class="course-body">
                        <p>8 modules • Code-focused practice • 40+ exercises</p>
                        <div class="price">$29</div>
                        <button class="btn btn-primary">Enroll Now</button>
                    </div>
                </div>
                <div class="course-card">
                    <div class="course-header">
                        <h3>Admin Assistant</h3>
                        <p>Office productivity typing</p>
                    </div>
                    <div class="course-body">
                        <p>12 modules • Business letters • Data entry speed</p>
                        <div class="price">$39</div>
                        <button class="btn btn-primary">Enroll Now</button>
                    </div>
                </div>
                <div class="course-card">
                    <div class="course-header">
                        <h3>Journalist Speed</h3>
                        <p>Fast & accurate reporting</p>
                    </div>
                    <div class="course-body">
                        <p>10 modules • Live transcription • Interview typing</p>
                        <div class="price">$35</div>
                        <button class="btn btn-primary">Enroll Now</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2024 TypoMaster. All rights reserved. | Practice makes perfect!</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Typing Test Functionality
        const testTextElement = document.getElementById('test-text');
        const startTestBtn = document.getElementById('startTest');
        const resetTestBtn = document.getElementById('resetTest');
        const statsElement = document.getElementById('stats');
        const wpmElement = document.getElementById('wpm');
        const accuracyElement = document.getElementById('accuracy');
        const timeElement = document.getElementById('time');

        const testTexts = [
            "The quick brown fox jumps over the lazy dog. Practice typing speed and accuracy daily to improve productivity.",
            "Jackdaws love my big sphinx of quartz. Consistent practice with proper technique leads to mastery.",
            "Typing mastery requires daily practice, proper posture, and focus on accuracy over speed initially.",
            "Professional typists maintain 60+ WPM with 98% accuracy. You can achieve this with consistent practice!"
        ];

        let testActive = false;
        let startTime;
        let testText;
        let originalText;

        function getRandomTestText() {
            return testTexts[Math.floor(Math.random() * testTexts.length)];
        }

        function startTest() {
            testText = getRandomTestText();
            originalText = testText;
            testTextElement.textContent = testText;
            testTextElement.contentEditable = true;
            testTextElement.style.borderColor = '#667eea';
            testTextElement.focus();
            
            testActive = true;
            startTime = new Date().getTime();
            
            startTestBtn.style.display = 'none';
            resetTestBtn.style.display = 'inline-block';
            statsElement.style.display = 'flex';
        }

        function endTest() {
            testActive = false;
            testTextElement.contentEditable = false;
            testTextElement.style.borderColor = '#e9ecef';
            
            const endTime = new Date().getTime();
            const timeElapsed = (endTime - startTime) / 1000 / 60; // minutes
            const typedText = testTextElement.textContent;
            
            const words = originalText.trim().split(/\s+/).length;
            const typedWords = typedText.trim().split(/\s+/).length;
            const wpm = Math.round(typedWords / timeElapsed);
            const accuracy = Math.round((typedText === originalText ? 100 : 85) * 100) / 100;
            
            wpmElement.textContent = wpm;
            accuracyElement.textContent = accuracy + '%';
            timeElement.textContent = Math.round((endTime - startTime) / 1000);
        }

        startTestBtn.addEventListener('click', startTest);
        resetTestBtn.addEventListener('click', () => {
            testTextElement.textContent = "Click 'Start Test' to begin a new test!";
            testTextElement.contentEditable = false;
            testTextElement.style.borderColor = '#e9ecef';
            statsElement.style.display = 'none';
            startTestBtn.style.display = 'inline-block';
            resetTestBtn.style.display = 'none';
        });

        testTextElement.addEventListener('input', () => {
            if (testTextElement.textContent === originalText) {
                endTest();
            }
        });

        // Add Enter key support for starting test
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !testActive) {
                startTest();
            }
        });

        // Feature cards click
