<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Giáng Sinh Của Đôi Ta 🎄 | Kỷ Niệm Tình Yêu</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --xmas-red: #b71c1c;
            --xmas-red-light: #ef5350;
            --xmas-green: #1b5e20;
            --xmas-gold: #ffd54f;
            --bg-cream: #fffdf9;
            --text-dark: #2c2c2c;
            --white: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-cream);
            color: var(--text-dark);
            font-family: 'Quicksand', sans-serif;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Hiệu ứng Tuyết Rơi */
        #snow-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9999;
        }

        .snowflake {
            position: absolute;
            top: -10px;
            color: #fff;
            text-shadow: 0 0 5px rgba(183, 28, 28, 0.4);
            user-select: none;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to {
                transform: translateY(105vh) rotate(360deg);
            }
        }

        /* Thanh kết nối tình yêu trên cùng */
        .love-bar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: linear-gradient(90deg, var(--xmas-red), #880e4f, var(--xmas-red));
            color: var(--white);
            text-align: center;
            padding: 6px 0;
            font-size: 0.85rem;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        .love-badge {
            display: inline-block;
            background-color: var(--xmas-gold);
            color: var(--xmas-red);
            padding: 1px 8px;
            border-radius: 12px;
            font-weight: 700;
            margin-left: 8px;
        }

        /* Header / Navbar */
        header {
            margin-top: 32px;
            background-color: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(8px);
            position: sticky;
            top: 32px;
            z-index: 900;
            box-shadow: 0 4px 15px rgba(183, 28, 28, 0.08);
        }

        .navbar {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.8rem 2rem;
        }

        .logo {
            font-family: 'Dancing Script', cursive;
            font-size: 1.8rem;
            color: var(--xmas-red);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .nav-links {
            display: flex;
            gap: 25px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 600;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--xmas-red);
        }

        .btn-cta {
            background: linear-gradient(135deg, var(--xmas-red), var(--xmas-red-light));
            color: var(--white);
            padding: 0.6rem 1.5rem;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 700;
            display: inline-block;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(183, 28, 28, 0.3);
        }

        .btn-cta:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 6px 20px rgba(183, 28, 28, 0.45);
        }

        /* Hero Section */
        .hero {
            background: radial-gradient(circle at top, #b71c1c 0%, #4a0007 100%);
            color: var(--white);
            padding: 5rem 2rem 6rem;
            text-align: center;
            position: relative;
        }

        .hero-content {
            max-width: 850px;
            margin: 0 auto;
        }

        .hero h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3.8rem;
            color: var(--xmas-gold);
            margin-bottom: 1rem;
            text-shadow: 0 4px 15px rgba(0,0,0,0.4);
            animation: pulseGlow 2.5s infinite alternate;
        }

        @keyframes pulseGlow {
            from { text-shadow: 0 0 10px rgba(255, 213, 79, 0.4); }
            to { text-shadow: 0 0 25px rgba(255, 213, 79, 0.9), 0 0 35px #ff6f00; }
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            color: #ffebee;
        }

        .hero-frame {
            position: relative;
            display: inline-block;
            padding: 10px;
            background: linear-gradient(45deg, var(--xmas-gold), #fff, var(--xmas-gold));
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.4);
            margin-bottom: 2rem;
        }

        .hero-frame img {
            width: 100%;
            max-width: 550px;
            border-radius: 14px;
            display: block;
        }

        /* Bộ đếm ngày yêu & Đếm ngược Giáng Sinh */
        .counter-section {
            max-width: 950px;
            margin: -3.5rem auto 3rem;
            background: var(--white);
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(183, 28, 28, 0.12);
            border: 2px solid #ffebee;
            position: relative;
            z-index: 10;
            text-align: center;
        }

        .counter-title {
            color: var(--xmas-red);
            font-size: 1.6rem;
            margin-bottom: 1.5rem;
        }

        .timer-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .timer-box {
            background: linear-gradient(135deg, #fff5f5, #ffebee);
            padding: 1.2rem;
            border-radius: 15px;
            border: 1px solid #ffcdd2;
        }

        .timer-num {
            font-size: 2.2rem;
            font-weight: 700;
            color: var(--xmas-red);
            display: block;
        }

        .timer-label {
            font-size: 0.9rem;
            color: #666;
            font-weight: 600;
        }

        /* Section Layout */
        .container {
            max-width: 1150px;
            margin: 0 auto;
            padding: 3.5rem 2rem;
        }

        .section-title {
            text-align: center;
            font-family: 'Dancing Script', cursive;
            font-size: 2.8rem;
            color: var(--xmas-red);
            margin-bottom: 2.5rem;
        }

        /* Hồ sơ Hai Đứa Mình */
        .couple-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2.5rem;
        }

        .profile-card {
            background: var(--white);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 8px 25px rgba(0,0,0,0.06);
            transition: transform 0.3s ease;
            border-top: 5px solid var(--xmas-red);
            text-align: center;
            padding: 2rem;
        }

        .profile-card.her {
            border-top-color: var(--xmas-green);
        }

        .profile-card:hover {
            transform: translateY(-8px);
        }

        .avatar-circle {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--xmas-gold);
            margin-bottom: 1rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.15);
        }

        .role-badge {
            display: inline-block;
            background: #ffebee;
            color: var(--xmas-red);
            padding: 4px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 0.8rem;
        }

        .her .role-badge {
            background: #e8f5e9;
            color: var(--xmas-green);
        }

        /* Album Kỷ Niệm */
        .memory-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .memory-card {
            background: var(--white);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.06);
            transition: transform 0.3s;
        }

        .memory-card:hover {
            transform: scale(1.03);
        }

        .memory-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .memory-info {
            padding: 1.2rem;
        }

        .memory-date {
            font-size: 0.8rem;
            color: var(--xmas-red);
            font-weight: 700;
        }

        /* Hộp Quà Bí Mật / Thiệp Giáng Sinh */
        .gift-box-section {
            background: linear-gradient(135deg, var(--xmas-green), #0d3b12);
            color: var(--white);
            border-radius: 25px;
            padding: 3.5rem 2.5rem;
            text-align: center;
            box-shadow: 0 15px 35px rgba(27, 94, 32, 0.25);
        }

        .gift-icon {
            font-size: 5rem;
            cursor: pointer;
            display: inline-block;
            animation: bounce 1.8s infinite;
            transition: transform 0.3s;
        }

        .gift-icon:hover {
            transform: scale(1.15);
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-12px); }
        }

        .letter-reveal {
            display: none;
            background: var(--bg-cream);
            color: var(--text-dark);
            max-width: 650px;
            margin: 2rem auto 0;
            padding: 2rem;
            border-radius: 15px;
            border: 2px dashed var(--xmas-red);
            text-align: left;
            animation: fadeIn 0.6s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Footer */
        footer {
            background-color: #2b0909;
            color: #ffcdd2;
            text-align: center;
            padding: 2.5rem 1rem;
            margin-top: 4rem;
        }

        footer h3 {
            font-family: 'Dancing Script', cursive;
            font-size: 2rem;
            color: var(--xmas-gold);
            margin-bottom: 0.5rem;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.6rem; }
            .timer-grid { grid-template-columns: repeat(2, 1fr); }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <!-- Hiệu ứng tuyết rơi -->
    <div id="snow-container"></div>

    <!-- Thanh trạng thái trên cùng -->
    <div class="love-bar">
        <span>🎄 Chào đón mùa Giáng Sinh ấm áp bên nhau</span>
        <span class="love-badge">Since 11/08/2025 ❤️</span>
    </div>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <a href="#about" class="logo">🎅 Giáng Sinh Của Ta</a>
            <ul class="nav-links">
                <li><a href="#about">Khởi đầu</a></li>
                <li><a href="#counter">Hành trình</a></li>
                <li><a href="#couple">Hai đứa mình</a></li>
                <li><a href="#memories">Kỷ niệm</a></li>
            </ul>
            <a href="#gift" class="btn-cta">Mở Quà Noel 🎁</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="about">
        <div class="hero-content">
            <h1>Merry Christmas, My Love! ✨</h1>
            <p>Từ ngày 11/08/2025 định mệnh ấy, mỗi ngày trôi qua đều trở thành một món quà tuyệt vời. Giáng Sinh này, điều ước lớn nhất của anh vẫn là được nắm tay em đi qua thật nhiều mùa đông nữa.</p>
            
            <div class="hero-frame">
                <!-- Bạn thay link ảnh chung của hai bạn vào thuộc tính src bên dưới -->
                <img src="https://images.unsplash.com/photo-1512389142860-9c449e58a543?auto=format&fit=crop&w=900&q=80" alt="Giáng sinh ấm áp của đôi ta">
            </div>
            <br>
            <a href="#gift" class="btn-cta" style="font-size: 1.1rem; padding: 0.8rem 2.2rem;">Nhận Lời Chúc Giáng Sinh 💌</a>
        </div>
    </section>

    <!-- Bộ đếm thời gian yêu nhau -->
    <section class="counter-section" id="counter">
        <h2 class="counter-title">⏳ Chúng Ta Đã Bên Nhau Được</h2>
        <div class="timer-grid">
            <div class="timer-box">
                <span class="timer-num" id="days">0</span>
                <span class="timer-label">Ngày</span>
            </div>
            <div class="timer-box">
                <span class="timer-num" id="hours">0</span>
                <span class="timer-label">Giờ</span>
            </div>
            <div class="timer-box">
                <span class="timer-num" id="minutes">0</span>
                <span class="timer-label">Phút</span>
            </div>
            <div class="timer-box">
                <span class="timer-num" id="seconds">0</span>
                <span class="timer-label">Giây</span>
            </div>
        </div>
        <p style="color: #666; font-style: italic;">"Không quan trọng ngoài trời lạnh bao nhiêu độ, chỉ cần có em bên cạnh là đủ ấm."</p>
    </section>

    <!-- Hai Nhân Vật Chính -->
    <section class="container" id="couple">
        <h2 class="section-title">💑 Nhân Vật Chính Của Câu Chuyện</h2>
        <div class="couple-grid">
            <!-- Bạn Nam -->
            <div class="profile-card">
                <!-- Thay ảnh đại diện của bạn vào đây -->
                <img src="https://images.unsplash.com/photo-1543589077-47d81606c1bf?auto=format&fit=crop&w=400&q=80" alt="Bạn Trai" class="avatar-circle">
                <br>
                <span class="role-badge">🎅 Ông Già Noel Của Em</span>
                <h3>Quang Nhật</h3>
                <p style="margin-top: 0.8rem; color: #555;">Chàng trai Kinh Tế thích gõ code, mê bóng đá, luôn cố gắng từng ngày để xây dựng tương lai vững chắc và là điểm tựa bình yên nhất cho em.</p>
            </div>

            <!-- Bạn Nữ -->
            <div class="profile-card her">
                <!-- Thay ảnh đại diện của người ấy vào đây -->
                <img src="https://images.unsplash.com/photo-1513297887119-d46091b24bfa?auto=format&fit=crop&w=400&q=80" alt="Bạn Gái" class="avatar-circle">
                <br>
                <span class="role-badge">🎄 Công Chúa Tuyết</span>
                <h3>Thùy</h3>
                <p style="margin-top: 0.8rem; color: #555;">Cô gái mang nụ cười tỏa nắng làm tan chảy cả mùa đông xứ Huế. Là động lực, là niềm vui và là món quà quý giá nhất của anh.</p>
            </div>
        </div>
    </section>

    <!-- Khoảnh khắc đáng nhớ -->
    <section class="container" id="memories">
        <h2 class="section-title">📸 Những Cột Mốc Đáng Nhớ</h2>
        <div class="memory-grid">
            <div class="memory-card">
                <img src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?auto=format&fit=crop&w=600&q=80" alt="Ngày đầu tiên">
                <div class="memory-info">
                    <span class="memory-date">11 / 08 / 2025</span>
                    <h4>Ngày Bắt Đầu Hành Trình</h4>
                    <p style="font-size: 0.9rem; color: #666;">Khoảnh khắc hai thế giới chính thức giao nhau và viết nên câu chuyện chung.</p>
                </div>
            </div>

            <div class="memory-card">
                <img src="https://images.unsplash.com/photo-1456513080510-7bf3a84b82f8?auto=format&fit=crop&w=600&q=80" alt="Cùng nhau học tập">
                <div class="memory-info">
                    <span class="memory-date">Những Buổi Tối Cùng Nhau</span>
                    <h4>Gia Sư Toán Riêng Của Em</h4>
                    <p style="font-size: 0.9rem; color: #666;">Những giờ cùng nhau vẽ đồ thị hàm số, kiên nhẫn từng bước một vì mục tiêu chung.</p>
                </div>
            </div>

            <div class="memory-card">
                <img src="https://images.unsplash.com/photo-1544273677-c433136021d4?auto=format&fit=crop&w=600&q=80" alt="Giáng sinh">
                <div class="memory-info">
                    <span class="memory-date">25 / 12 / 2026</span>
                    <h4>Mùa Giáng Sinh Lung Linh</h4>
                    <p style="font-size: 0.9rem; color: #666;">Dưới ánh đèn lấp lánh, mong chúng ta sẽ mãi giữ trọn vẹn sự ấm áp như phút ban đầu.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Hộp quà bí mật -->
    <section class="container" id="gift">
        <div class="gift-box-section">
            <h2 style="font-family: 'Dancing Script', cursive; font-size: 2.8rem; color: var(--xmas-gold); margin-bottom: 1rem;">
                Món Quà Bí Mật Dành Cho Em
            </h2>
            <p style="margin-bottom: 1.5rem;">Chạm vào hộp quà bên dưới để mở bức thư Giáng Sinh nhé!</p>
            
            <div class="gift-icon" onclick="openGift()" title="Nhấn để mở quà">🎁</div>

            <div class="letter-reveal" id="love-letter">
                <h3 style="color: var(--xmas-red); margin-bottom: 0.8rem;">Gửi người thương của anh,</h3>
                <p style="margin-bottom: 0.8rem;">
                    Cảm ơn em đã đến bên anh từ ngày 11/08/2025 và làm cho cuộc sống của anh trở nên rực rỡ hơn bao giờ hết. Dù đôi lúc bận rộn với bài vở, những dòng code hay những lo toan thường ngày, chỉ cần nghĩ đến em là mọi mệt mỏi đều tan biến.
                </p>
                <p style="margin-bottom: 0.8rem;">
                    Chúc em một mùa Giáng Sinh thật bình an, luôn xinh đẹp, rạng rỡ và hạnh phúc. Anh hứa sẽ luôn ở đây, đồng hành và che chở cho em trên mọi chặng đường phía trước!
                </p>
                <p style="text-align: right; font-weight: 700; color: var(--xmas-red);">
                    Yêu em rất nhiều ❤️
                </p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <h3>Giáng Sinh Của Đôi Ta</h3>
        <p>Được viết bằng tất cả tình cảm và những dòng code chân thành nhất 🎄✨</p>
        <p style="font-size: 0.85rem; margin-top: 1rem; opacity: 0.7;">© 2025 - 2026 | Forever & Always</p>
    </footer>

    <script>
        // 1. Tạo hiệu ứng tuyết rơi tự động
        function createSnowflakes() {
            const container = document.getElementById('snow-container');
            const snowChars = ['❄', '❅', '❆', '•'];
            
            setInterval(() => {
                const snow = document.createElement('div');
                snow.classList.add('snowflake');
                snow.innerText = snowChars[Math.floor(Math.random() * snowChars.length)];
                snow.style.left = Math.random() * 100 + 'vw';
                snow.style.fontSize = (Math.random() * 14 + 10) + 'px';
                snow.style.opacity = Math.random() * 0.7 + 0.3;
                
                const duration = Math.random() * 5 + 5;
                snow.style.animationDuration = duration + 's';
                
                container.appendChild(snow);
                
                setTimeout(() => {
                    snow.remove();
                }, duration * 1000);
            }, 250);
        }

        // 2. Bộ đếm thời gian yêu nhau tính từ 11/08/2025
        function updateLoveTimer() {
            const startDate = new Date('2025-08-11T00:00:00').getTime();
            const now = new Date().getTime();
            const diff = now - startDate;

            if (diff > 0) {
                const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                const seconds = Math.floor((diff % (1000 * 60)) / 1000);

                document.getElementById('days').innerText = days;
                document.getElementById('hours').innerText = hours.toString().padStart(2, '0');
                document.getElementById('minutes').innerText = minutes.toString().padStart(2, '0');
                document.getElementById('seconds').innerText = seconds.toString().padStart(2, '0');
            }
        }

        // 3. Mở hộp quà bí mật
        function openGift() {
            const letter = document.getElementById('love-letter');
            if (letter.style.display === 'block') {
                letter.style.display = 'none';
            } else {
                letter.style.display = 'block';
                letter.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        }

        // Khởi chạy các hiệu ứng
        createSnowflakes();
        updateLoveTimer();
        setInterval(updateLoveTimer, 1000);
    </script>
</body>
</html>
