<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Islamic Daily Clock</title>
    <style>
        :root {
            --bg-color: #1e2a38;
            --card-bg: #263849;
            --card-inner-bg: #34495e;
            --text-main: #ffffff;
            --text-muted: #a0b2c6;
            --accent-gold: #e8c88a;
            --accent-green: #2ecc71;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        /* Main App Container */
        .app-container {
            width: 100%;
            max-width: 400px;
            background-color: var(--card-bg);
            border-radius: 25px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            color: var(--text-main);
        }

        /* Header */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .header h1 {
            font-size: 1.5rem;
            font-weight: 600;
        }

        .header .moon-icon {
            color: var(--accent-gold);
            font-size: 1.5rem;
        }

        /* Local Time Section */
        .local-time-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            letter-spacing: 1px;
            margin-bottom: 5px;
        }

        .local-time {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .local-date {
            font-size: 1.1rem;
            color: #d1d8e0;
            margin-bottom: 20px;
        }

        .divider {
            height: 1px;
            background-color: rgba(255, 255, 255, 0.1);
            margin: 20px 0;
        }

        /* Hijri Section */
        .hijri-section {
            text-align: center;
            margin-bottom: 25px;
        }

        .hijri-section .moon-icon {
            color: var(--accent-gold);
            font-size: 1.8rem;
            margin-bottom: 10px;
        }

        .hijri-date {
            font-size: 1.8rem;
            color: var(--accent-gold);
            font-weight: 600;
            margin-bottom: 5px;
        }

        .hijri-year {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .hijri-label {
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        /* Sun Times Grid */
        .sun-grid {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
        }

        .sun-card {
            background-color: var(--card-inner-bg);
            flex: 1;
            border-radius: 15px;
            padding: 15px;
        }

        .sun-card svg {
            width: 24px;
            height: 24px;
            stroke: var(--accent-gold);
            fill: none;
            stroke-width: 2;
            margin-bottom: 10px;
        }

        .sun-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        .sun-time {
            font-size: 1.8rem;
            font-weight: 700;
            line-height: 1.1;
        }

        .sun-time span {
            font-size: 1rem;
            font-weight: 400;
        }

        /* Location Section */
        .location-section {
            text-align: center;
            margin-bottom: 20px;
        }

        .location-text {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 5px;
            font-size: 0.95rem;
            color: #d1d8e0;
            margin-bottom: 10px;
        }

        .location-icon {
            color: var(--accent-gold);
        }

        .status-badge {
            display: inline-block;
            background-color: rgba(46, 204, 113, 0.2);
            color: var(--accent-green);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            margin-bottom: 20px;
            opacity: 0;
            transition: opacity 0.3s;
        }

        /* Controls */
        .controls {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: var(--card-inner-bg);
            border: none;
            color: white;
            padding: 12px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.2s;
        }

        .btn:hover {
            background-color: #405b77;
        }

        .btn-group {
            display: flex;
            flex: 1;
            gap: 10px;
        }

        .btn-day {
            flex: 1;
        }

        .btn-day.active {
            background-color: #1a252f;
        }

        .btn-refresh {
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            background-color: #2c3e50;
        }

        .btn-refresh svg {
            width: 20px;
            height: 20px;
            fill: currentColor;
        }

        /* Footer */
        .footer-text {
            text-align: center;
            font-size: 0.75rem;
            color: var(--text-muted);
            margin-top: 15px;
            line-height: 1.4;
        }

        /* Loading State */
        .loading {
            opacity: 0.5;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <div class="app-container" id="app">
        <!-- Header -->
        <div class="header">
            <h1>Islamic Daily Clock</h1>
            <div class="moon-icon">☪</div>
        </div>

        <!-- Local Time -->
        <div class="local-time-label">YOUR LOCAL TIME</div>
        <div class="local-time" id="local-time">00:00:00 AM</div>
        <div class="local-date" id="local-date">Loading...</div>

        <div class="divider"></div>

        <!-- Hijri Date -->
        <div class="hijri-section">
            <div class="moon-icon">☪</div>
            <div class="hijri-date" id="hijri-date">-- Month</div>
            <div class="hijri-year" id="hijri-year">---- AH</div>
            <div class="hijri-label">Hijri Calendar</div>
        </div>

        <div class="divider"></div>

        <!-- Sun Times -->
        <div class="sun-grid">
            <!-- Sunrise -->
            <div class="sun-card">
                <svg viewBox="0 0 24 24" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M17 18a5 5 0 0 0-10 0"></path>
                    <line x1="12" y1="2" x2="12" y2="9"></line>
                    <line x1="4.22" y1="10.22" x2="5.64" y2="11.64"></line>
                    <line x1="1" y1="18" x2="3" y2="18"></line>
                    <line x1="21" y1="18" x2="23" y2="18"></line>
                    <line x1="18.36" y1="11.64" x2="19.78" y2="10.22"></line>
                    <line x1="23" y1="22" x2="1" y2="22"></line>
                    <polyline points="8 6 12 2 16 6"></polyline>
                </svg>
                <div class="sun-label">SUNRISE</div>
                <div class="sun-time" id="sunrise-time">--:--<span>AM</span></div>
            </div>

            <!-- Sunset -->
            <div class="sun-card">
                <svg viewBox="0 0 24 24" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M17 18a5 5 0 0 0-10 0"></path>
                    <line x1="12" y1="9" x2="12" y2="2"></line>
                    <line x1="4.22" y1="10.22" x2="5.64" y2="11.64"></line>
                    <line x1="1" y1="18" x2="3" y2="18"></line>
                    <line x1="21" y1="18" x2="23" y2="18"></line>
                    <line x1="18.36" y1="11.64" x2="19.78" y2="10.22"></line>
                    <line x1="23" y1="22" x2="1" y2="22"></line>
                    <polyline points="16 6 12 10 8 6"></polyline>
                </svg>
                <div class="sun-label">SUNSET</div>
                <div class="sun-time" id="sunset-time">--:--<span>PM</span></div>
            </div>
        </div>

        <!-- Location -->
        <div class="location-section">
            <div class="location-text">
                <span class="location-icon">📍</span>
                <span id="location-text">Current GPS Location</span>
            </div>
            <div class="status-badge" id="status-badge">Location detected</div>
        </div>

        <!-- Controls -->
        <div class="controls">
            <div class="btn-group">
                <button class="btn btn-day" onclick="changeDay(-1)">-1 Day</button>
                <button class="btn btn-day active" onclick="changeDay(0)">0</button>
                <button class="btn btn-day" onclick="changeDay(1)">+1 Day</button>
            </div>
        </div>

        <button class="btn btn-refresh" onclick="initApp()">
            <svg viewBox="0 0 24 24">
                <path d="M17.65 6.35A7.958 7.958 0 0012 4c-4.42 0-7.99 3.58-7.99 8s3.57 8 7.99 8c3.73 0 6.84-2.55 7.73-6h-2.08A5.99 5.99 0 0112 18c-3.31 0-6-2.69-6-6s2.69-6 6-6c1.66 0 3.14.69 4.22 1.78L13 11h7V4l-2.35 2.35z"/>
            </svg>
            REFRESH
        </button>

        <div class="footer-text">
            Illustrative design, not connected to live data.
        </div>
    </div>

    <script>
        // State variables
        let lat = null;
        let lon = null;
        let dayOffset = 0;
        let clockInterval = null;

        // DOM Elements
        const localTimeEl = document.getElementById('local-time');
        const localDateEl = document.getElementById('local-date');
        const hijriDateEl = document.getElementById('hijri-date');
        const hijriYearEl = document.getElementById('hijri-year');
        const sunriseEl = document.getElementById('sunrise-time');
        const sunsetEl = document.getElementById('sunset-time');
        const statusBadge = document.getElementById('status-badge');
        const appEl = document.getElementById('app');

        // Format time from 24h to 12h with AM/PM
        function formatTime(timeStr) {
            if (!timeStr) return "--:--";
            let [hours, minutes] = timeStr.split(':');
            hours = parseInt(hours);
            const ampm = hours >= 12 ? 'PM' : 'AM';
            hours = hours % 12;
            hours = hours ? hours : 12; // the hour '0' should be '12'
            // Remove leading zero from hours for cleaner look if desired, but keeping it matches image
            const strHours = hours < 10 ? '0' + hours : hours; 
            return `${strHours}:${minutes} <span>${ampm}</span>`;
        }

        // Update Live Clock
        function updateClock() {
            const now = new Date();
            
            // Format Time
            let hours = now.getHours();
            let minutes = now.getMinutes();
            let seconds = now.getSeconds();
            const ampm = hours >= 12 ? 'PM' : 'AM';
            
            hours = hours % 12;
            hours = hours ? hours : 12; 
            
            const strHours = hours < 10 ? '0' + hours : hours;
            const strMinutes = minutes < 10 ? '0' + minutes : minutes;
            const strSeconds = seconds < 10 ? '0' + seconds : seconds;
            
            localTimeEl.innerHTML = `${strHours}:${strMinutes}:${strSeconds} ${ampm}`;

            // Format Date
            const options = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };
            localDateEl.textContent = now.toLocaleDateString('en-GB', options);
        }

        // Fetch Data from Aladhan API
        async function fetchIslamicData() {
            if (lat === null || lon === null) return;

            appEl.classList.add('loading');

            // Calculate date based on offset
            const date = new Date();
            date.setDate(date.getDate() + dayOffset);
            
            const dd = String(date.getDate()).padStart(2, '0');
            const mm = String(date.getMonth() + 1).padStart(2, '0');
            const yyyy = date.getFullYear();
            const dateString = `${dd}-${mm}-${yyyy}`;

            // Aladhan API: method=2 (ISNA), school=1 (Shafi) - adjust as needed
            const url = `https://api.aladhan.com/v1/timings/${dateString}?latitude=${lat}&longitude=${lon}&method=2`;

            try {
                const response = await fetch(url);
                const data = await response.json();

                if (data.code === 200) {
                    const timings = data.data.timings;
                    const hijri = data.data.date.hijri;

                    // Update UI
                    sunriseEl.innerHTML = formatTime(timings.Sunrise);
                    sunsetEl.innerHTML = formatTime(timings.Sunset);
                    
                    hijriDateEl.textContent = `${hijri.day} ${hijri.month.en}`;
                    hijriYearEl.textContent = `${hijri.year} AH`;

                    statusBadge.style.opacity = '1';
                    setTimeout(() => {
                        statusBadge.style.opacity = '0';
                    }, 3000);

                    appEl.classList.remove('loading');
                } else {
                    console.error("API Error", data);
                    alert("Could not fetch data. Please try again.");
                }
            } catch (error) {
                console.error("Fetch Error", error);
                alert("Network error. Please check your internet connection.");
            }
        }

        // Change Day Logic
        function changeDay(offset) {
            dayOffset += offset;
            
            // Update active state on buttons
            const buttons = document.querySelectorAll('.btn-day');
            buttons.forEach(btn => btn.classList.remove('active'));
            
            if (dayOffset === -1) buttons[0].classList.add('active');
            else if (dayOffset === 0) buttons[1].classList.add('active');
            else if (dayOffset === 1) buttons[2].classList.add('active');

            fetchIslamicData();
        }

        // Get Location
        function getLocation() {
            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    (position) => {
                        lat = position.coords.latitude;
                        lon = position.coords.longitude;
                        document.getElementById('location-text').textContent = "Location Found (GPS)";
                        fetchIslamicData();
                    },
                    (error) => {
                        console.error("Error getting location: ", error);
                        document.getElementById('location-text').textContent = "Location Access Denied";
                        // Fallback coordinates (e.g., Mecca) if user denies location
                        lat = 21.4225;
                        lon = 39.8262;
                        fetchIslamicData();
                    }
                );
            } else {
                alert("Geolocation is not supported by this browser.");
            }
        }

        // Initialize App
        function initApp() {
            getLocation();
            
            if (clockInterval) clearInterval(clockInterval);
            updateClock();
            clockInterval = setInterval(updateClock, 1000);
            
            // Reset offset on refresh
            dayOffset = 0;
            const buttons = document.querySelectorAll('.btn-day');
            buttons.forEach(btn => btn.classList.remove('active'));
            buttons[1].classList.add('active');
        }

        // Run on load
        window.onload = initApp;

    </script>
</body>
</html>
