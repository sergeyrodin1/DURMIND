<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DURMIND | Официальный сайт</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Syncopate:wght@400;700&family=Montserrat:wght@300;600;900&family=Space+Grotesk:wght@300&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --bg-black: #050505;
            --neon-purple: #bc13fe;
            --soft-purple: #8a2be2;
            --white: #ffffff;
            --ua-blue: #0057B7;
            --ua-yellow: #FFD700;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-black);
            color: var(--white);
            font-family: 'Montserrat', sans-serif;
            overflow-x: hidden;
            height: 100%;
        }

        #canvas-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: radial-gradient(circle at center, #0f001f 0%, #050505 100%);
        }

        /* ГЛАВНЫЙ ЭКРАН */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: transparent;
            user-select: none; 
            -webkit-user-select: none; 
            -moz-user-select: none; 
            -ms-user-select: none;
            -webkit-user-drag: none;
        }

        .hero span {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 1rem;
            letter-spacing: 10px;
            color: var(--neon-purple);
            text-transform: uppercase;
            margin-bottom: 20px;
            opacity: 0.8;
            animation: fadeIn 2s ease-out;
        }

        .hero h1 {
            font-family: 'Syncopate', sans-serif;
            font-size: clamp(3rem, 10vw, 7rem);
            font-weight: 700;
            letter-spacing: 18px;
            background: linear-gradient(to bottom, #fff 40%, var(--soft-purple) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 30px rgba(188, 19, 254, 0.4));
            pointer-events: none;
        }

        .btn-main {
            margin-top: 60px;
            padding: 22px 60px;
            font-family: 'Syncopate', sans-serif;
            font-size: 0.75rem;
            color: var(--white);
            text-decoration: none;
            letter-spacing: 4px;
            text-transform: uppercase;
            position: relative;
            z-index: 1;
            overflow: hidden;
            border-radius: 5px;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            background: linear-gradient(45deg, rgba(188, 19, 254, 0.2) 0%, rgba(138, 43, 226, 0.6) 50%, rgba(188, 19, 254, 0.2) 100%);
            background-size: 200% auto;
            border: 1px solid rgba(188, 19, 254, 0.6);
            box-shadow: 0 0 20px rgba(188, 19, 254, 0.3),
                        inset 0 0 10px rgba(188, 19, 254, 0.2);
            animation: backgroundFlow 3s linear infinite;
        }

        .btn-main:hover {
            box-shadow: 0 0 40px rgba(188, 19, 254, 0.8);
            filter: brightness(1.2);
        }

        /* ИНФО-СЕКЦИЯ */
        .info-section {
            min-height: 100vh;
            padding: 120px 5%;
            position: relative;
            perspective: 1500px;
        }

        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .box {
            background: rgba(255, 255, 255, 0.01);
            border: 1px solid rgba(188, 19, 254, 0.08);
            padding: 50px 30px;
            border-radius: 20px;
            text-align: center;
            transition: transform 0.6s cubic-bezier(0.23, 1, 0.32, 1), box-shadow 0.6s, background 0.6s;
            backdrop-filter: blur(12px);
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
            min-height: 650px;
            transform-style: preserve-3d;
        }

        .box:hover {
            border-color: rgba(188, 19, 254, 0.3);
            transform: translateY(-10px) rotateX(2deg);
            background: rgba(188, 19, 254, 0.02);
            box-shadow: 0 20px 50px rgba(0,0,0,0.5);
        }

        .box h3 {
            font-family: 'Syncopate', sans-serif;
            font-size: 1.1rem;
            color: var(--white);
            margin-bottom: 35px;
            letter-spacing: 3px;
            transform: translateZ(30px);
            text-shadow: 0 0 10px var(--neon-purple);
        }

        .box-content {
            flex-grow: 1; 
            display: flex;
            flex-direction: column;
            transform-style: preserve-3d;
        }

        /* --- БАЗОВЫЙ КЛАСС ДЛЯ 3D КНОПОК --- */
        .u-3d-btn {
            position: relative;
            transition: transform 0.1s ease, box-shadow 0.3s ease, background 0.3s ease, border-color 0.3s ease;
            transform-style: preserve-3d;
            will-change: transform;
            overflow: hidden;
            border-radius: 8px;
            backface-visibility: hidden;
        }

        .u-3d-btn::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle at var(--mouse-x, 50%) var(--mouse-y, 50%), rgba(255, 255, 255, 0.15) 0%, rgba(255, 255, 255, 0) 60%);
            opacity: 0;
            transition: opacity 0.3s;
            pointer-events: none;
            z-index: 1;
        }

        .u-3d-btn:hover::before {
            opacity: 1;
        }

        .u-3d-btn > * {
            transform: translateZ(15px);
            pointer-events: none;
        }

        /* --- СОСТАВ (li) --- */
        .roster-list {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            list-style: none;
            text-align: left;
            perspective: 1000px;
        }

        .roster-list li {
            padding: 15px;
            border: 1px solid rgba(138, 43, 226, 0.2);
            background: rgba(255, 255, 255, 0.03);
            cursor: pointer;
            font-size: 0.85rem;
            text-transform: uppercase;
            color: rgba(255,255,255,0.8);
            letter-spacing: 1px;
        }

        .roster-list li:hover {
            background: rgba(188, 19, 254, 0.1);
            border-color: var(--neon-purple);
            color: var(--white);
            box-shadow: 0 10px 30px rgba(188, 19, 254, 0.3);
        }

        /* --- РЕГИОНЫ (button) --- */
        .region-btn {
            width: 100%; padding: 18px 25px; margin-bottom: 15px;
            background: rgba(255,255,255,0.02); 
            border: 1px solid rgba(255,255,255,0.05);
            color: rgba(255,255,255,0.9); 
            cursor: pointer; 
            text-transform: uppercase;
            font-family: 'Montserrat', sans-serif;
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            letter-spacing: 2px;
        }

        .region-btn svg {
            width: 32px; height: 32px; fill: none;
            stroke: rgba(255, 255, 255, 0.3); stroke-width: 1.5;
            transition: 0.3s; display: block;
            transform: translateZ(20px);
        }

        .region-btn:hover { 
            border-color: rgba(188, 19, 254, 0.5); 
            background: rgba(188, 19, 254, 0.05);
            color: var(--white);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
        }

        .region-btn.active {
            border-color: var(--neon-purple);
            background: rgba(188, 19, 254, 0.15);
            color: var(--white);
            box-shadow: 0 0 25px rgba(188, 19, 254, 0.3);
        }

        .region-btn:hover svg, .region-btn.active svg {
            stroke: var(--neon-purple);
            filter: drop-shadow(0 0 5px var(--neon-purple));
        }

        /* --- СВЯЗЬ (a) --- */
        .social-link {
            display: block; padding: 22px; margin-bottom: 15px;
            border: 1px solid rgba(255,255,255,0.05);
            background: rgba(255,255,255,0.02);
            color: var(--white);
            text-decoration: none; font-family: 'Syncopate'; font-size: 0.75rem;
            letter-spacing: 3px;
            font-weight: 700;
        }

        .social-link:hover { 
            background: var(--neon-purple); 
            color: #000; 
            border-color: var(--neon-purple);
            box-shadow: 0 20px 40px rgba(188, 19, 254, 0.5);
            transform: scale(1.03) translateZ(10px);
        }

        /* ОСТАЛЬНОЕ */
        .text-glow-animated {
            background: linear-gradient(to right, #fff 20%, var(--neon-purple) 50%, #fff 80%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: textFlow 4s linear infinite;
            filter: drop-shadow(0 0 2px rgba(188, 19, 254, 0.3));
        }

        .status-display {
            padding-top: 30px;
            font-weight: bold;
            letter-spacing: 1px;
            font-size: 0.9rem;
            text-transform: uppercase;
            min-height: 50px;
            transform: translateZ(20px);
        }

        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.96); display: none;
            justify-content: center; align-items: center;
            z-index: 9999; backdrop-filter: blur(25px);
        }

        .modal-content {
            border: 1px solid var(--neon-purple); padding: 60px;
            max-width: 550px; text-align: center; background: #000;
            box-shadow: 0 0 100px rgba(188, 19, 254, 0.2);
        }

        footer {
            padding: 40px 80px; 
            display: flex; 
            justify-content: space-between; /* Текст теперь по краям */
            align-items: center; 
            font-family: 'Syncopate';
            font-size: 0.6rem; 
            letter-spacing: 5px;
        }

        .footer-left, .footer-right {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .ua-flag-3d {
            width: 24px; height: 16px; position: relative; overflow: hidden;
            border-radius: 2px; box-shadow: 0 2px 5px rgba(0,0,0,0.5);
            background: linear-gradient(to bottom, var(--ua-blue) 50%, var(--ua-yellow) 50%);
        }

        .ua-flag-3d::after {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(90deg, rgba(255,255,255,0) 0%, rgba(255,255,255,0.2) 20%, rgba(0,0,0,0.1) 50%, rgba(255,255,255,0.2) 80%, rgba(255,255,255,0) 100%);
            background-size: 200% 100%; animation: wave 2.5s infinite linear; filter: blur(1px);
        }

        @keyframes backgroundFlow { to { background-position: 200% center; } }
        @keyframes textFlow { to { background-position: 200% center; } }
        @keyframes wave { 0% { background-position: 100% 0; } 100% { background-position: -100% 0; } }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

    </style>
</head>
<body oncontextmenu="return false">

    <canvas id="canvas-bg"></canvas>

    <div class="modal-overlay" id="modal">
        <div class="modal-content">
            <h2 id="member-name" style="font-family:'Syncopate'; color:var(--neon-purple); margin-bottom:20px;"></h2>
            <p id="member-info" style="line-height:1.6; font-size:1.1rem;"></p>
            <p style="margin-top:40px; cursor:pointer; font-size:0.7rem; color:#555;" onclick="closeModal()">[ ЗАКРЫТЬ ОКНО ]</p>
        </div>
    </div>

    <section class="hero">
        <span>Игровое сообщество</span>
        <h1>DURMIND</h1>
        <a href="#about" class="btn-main">УЗНАТЬ БОЛЬШЕ</a>
    </section>

    <section id="about" class="info-section">
        <div class="grid-container">
            <div class="box">
                <h3>СОСТАВ КОМАНДЫ</h3>
                <div class="box-content">
                    <ul class="roster-list">
                        <li class="u-3d-btn" onclick="openModal('qw10zz')"><span>qw10zz</span></li>
                        <li class="u-3d-btn" onclick="openModal('bareski')"><span>bareski</span></li>
                        <li class="u-3d-btn" onclick="openModal('smakovv')"><span>smakovv</span></li>
                        <li class="u-3d-btn" onclick="openModal('lity')"><span>lity</span></li>
                        <li class="u-3d-btn" onclick="openModal('edgar')"><span>edgar</span></li>
                        <li class="u-3d-btn" onclick="openModal('mental')"><span>mental</span></li>
                        <li class="u-3d-btn" onclick="openModal('shootka')"><span>shootka</span></li>
                        <li class="u-3d-btn" onclick="openModal('ger4eek')"><span>ger4eek</span></li>
                        <li class="u-3d-btn" onclick="openModal('prok484')"><span>prok484</span></li>
                        <li class="u-3d-btn" onclick="openModal('tur-9000')"><span>tur-9000</span></li>
                    </ul>
                </div>
                <div class="status-display text-glow-animated">Выберите участника для информации</div>
            </div>

            <div class="box">
                <h3>ОТКУДА МЫ</h3>
                <div class="box-content">
                    <button class="region-btn u-3d-btn" onclick="showRegion('donetsk', this)">
                        <span>Донецкая обл.</span>
                        <svg viewBox="0 0 100 120"><path d="M47,2 C51,2,54,3,58,4 L62,11 L60,17 L63,22 L67,24 L69,29 L70,35 L67,41 L70,47 L74,48 L76,52 L74,56 L76,61 L80,63 L82,67 L88,68 L91,72 L96,73 L98,78 L96,82 L98,87 L94,92 L95,97 L91,102 L91,107 L87,112 L87,117 L83,119 L79,117 L75,119 L71,117 L67,119 L63,117 L59,119 L55,117 L51,119 L47,117 L43,119 L39,117 L35,119 L31,117 L27,119 L23,117 L19,119 L15,117 L11,119 L7,117 L3,119 L1,114 L3,109 L1,104 L4,101 L4,96 L1,92 L1,87 L5,84 L4,79 L1,75 L1,70 L5,67 L4,62 L1,58 L1,53 L5,50 L4,45 L1,41 L1,36 L5,33 L4,28 L1,24 L1,19 L5,16 L4,11 L8,8 L11,9 L15,8 L19,9 L23,8 L27,9 L31,8 L35,9 L39,8 L43,9 Z"/></svg>
                    </button>
                    <button class="region-btn u-3d-btn" onclick="showRegion('kharkiv', this)">
                        <span>Харьковская обл.</span>
                        <svg viewBox="0 0 100 80"><path d="M2,15 L10,5 C20,2,30,8,40,5 C50,2,60,8,70,5 C80,2,90,8,98,5 L95,25 C98,35,92,45,95,55 L85,75 C75,78,65,72,55,75 C45,78,35,72,25,75 C15,78,5,72,2,75 L5,55 C2,45,8,35,5,25 Z"/></svg>
                    </button>
                    <button class="region-btn u-3d-btn" onclick="showRegion('kyiv', this)">
                        <span>Киевская обл.</span>
                        <svg viewBox="0 0 80 100"><path d="M20,2 L30,8 C40,5,50,11,60,8 L75,15 L70,35 C73,45,67,55,70,65 L60,85 L40,98 L20,85 L10,65 C13,55,7,45,10,35 L5,15 Z"/></svg>
                    </button>
                    <button class="region-btn u-3d-btn" onclick="showRegion('odesa', this)">
                        <span>Одесская обл.</span>
                        <svg viewBox="0 0 100 100"><path d="M10,10 L30,5 C40,8,50,2,60,5 C70,2,80,8,90,5 L95,25 L85,45 C88,55,82,65,85,75 L70,95 L50,90 L30,95 L10,75 C13,65,7,55,10,45 Z"/></svg>
                    </button>
                </div>
                <div id="region-display" class="status-display text-glow-animated">Выберите область дислокации</div>
            </div>

            <div class="box">
                <h3>РЕСУРСЫ</h3>
                <div class="box-content">
                    <a href="https://discord.gg/RzqedDx2PZ" target="_blank" class="social-link u-3d-btn"><span>DISCORD SERVER</span></a>
                    <a href="https://t.me/+_ntt3os5Sm05NWEy" target="_blank" class="social-link u-3d-btn"><span>TELEGRAM CHANNEL</span></a>
                    <a href="https://steamcommunity.com/groups/durmind" target="_blank" class="social-link u-3d-btn"><span>STEAM COMMUNITY</span></a>
                    <a href="mailto:sergeyrrodin10@gmail.com" class="social-link u-3d-btn"><span>GMAIL</span></a>
                </div>
                <div class="status-display text-glow-animated">Прямые ссылки для связи</div>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-left">
            <span class="text-glow-animated">DURMIND UKRAINE</span>
            <div class="ua-flag-3d"></div>
        </div>
        <div class="footer-right">
            <span class="text-glow-animated" style="text-transform: none; letter-spacing: 2px;">И ВЗОЙДЕТ СОЛНЦЕ НАД СВОБОДНЫМ ДОНБАССОМ!</span>
        </div>
    </footer>

    <script>
        const canvas = document.getElementById('canvas-bg');
        const ctx = canvas.getContext('2d');
        let particles = [];
        const mouse = { x: null, y: null };

        window.addEventListener('mousemove', (e) => {
            mouse.x = e.x;
            mouse.y = e.y;
        });

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 1.5 + 0.5;
                this.speedX = (Math.random() - 0.5) * 0.8;
                this.speedY = (Math.random() - 0.5) * 0.8;
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.x > canvas.width || this.x < 0) this.speedX *= -1;
                if (this.y > canvas.height || this.y < 0) this.speedY *= -1;
                let dx = mouse.x - this.x;
                let dy = mouse.y - this.y;
                let distance = Math.sqrt(dx * dx + dy * dy);
                if (distance < 150) {
                    this.x -= dx * 0.02;
                    this.y -= dy * 0.02;
                }
            }
            draw() {
                ctx.fillStyle = 'rgba(188, 19, 254, 0.8)';
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        function init() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            particles = [];
            const count = (canvas.width * canvas.height) / 9000;
            for (let i = 0; i < count; i++) {
                particles.push(new Particle());
            }
        }

        function connect() {
            for (let a = 0; a < particles.length; a++) {
                for (let b = a; b < particles.length; b++) {
                    let dx = particles[a].x - particles[b].x;
                    let dy = particles[a].y - particles[b].y;
                    let distance = Math.sqrt(dx * dx + dy * dy);
                    if (distance < 150) {
                        let opacity = 1 - (distance / 150);
                        ctx.strokeStyle = `rgba(138, 43, 226, ${opacity * 0.2})`;
                        ctx.lineWidth = 1;
                        ctx.beginPath();
                        ctx.moveTo(particles[a].x, particles[a].y);
                        ctx.lineTo(particles[b].x, particles[b].y);
                        ctx.stroke();
                    }
                }
            }
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });
            connect();
            requestAnimationFrame(animate);
        }

        window.addEventListener('resize', init);
        init();
        animate();

        const buttons3d = document.querySelectorAll('.u-3d-btn');
        buttons3d.forEach(btn => {
            btn.addEventListener('mousemove', (e) => {
                const rect = btn.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                const centerX = rect.width / 2;
                const centerY = rect.height / 2;
                const percentX = (x - centerX) / centerX;
                const percentY = (y - centerY) / centerY;
                const maxRotate = 10;
                btn.style.transform = `rotateX(${percentY * -maxRotate}deg) rotateY(${percentX * maxRotate}deg) translateZ(5px)`;
                btn.style.setProperty('--mouse-x', `${(x / rect.width) * 100}%`);
                btn.style.setProperty('--mouse-y', `${(y / rect.height) * 100}%`);
            });
            btn.addEventListener('mouseleave', () => {
                btn.style.transform = 'rotateX(0deg) rotateY(0deg) translateZ(0px)';
            });
        });

        const membersData = {
            'qw10zz': { name: 'Сергей', bio: 'Лидер и основатель DURMIND.' },
            'bareski': { name: 'Ярослав', bio: 'Администратор команды. Ответственный за внутренний порядок и стабильность сообщества.' },
            'smakovv': { name: 'Александр', bio: 'Основной активный участник команды DURMIND.' },
            'lity': { name: 'Егор', bio: 'Основной активный участник команды DURMIND.' },
            'edgar': { name: 'Денис', bio: 'Основной активный участник команды DURMIND.' },
            'mental': { name: 'Олег', bio: 'Участник команды DURMIND.' },
            'shootka': { name: 'Ярослав', bio: 'Участник команды DURMIND.' },
            'ger4eek': { name: 'Герман', bio: 'Участник команды DURMIND.' },
            'prok484': { name: 'Славик', bio: 'Участник команды DURMIND.' },
            'tur-9000': { name: 'Дмитрий', bio: 'Участник команды DURMIND.' }
        };

        const regionData = {
            donetsk: "qw10zz, smakovv, bareski, shootka, ger4eek",
            kharkiv: "lity, edgar, mental",
            kyiv: "tur-9000",
            odesa: "prok484"
        };

        function openModal(id) {
            const m = membersData[id];
            document.getElementById('member-name').innerText = id.toUpperCase();
            document.getElementById('member-info').innerHTML = `<strong>ИМЯ:</strong> ${m.name}<br><br>${m.bio}`;
            document.getElementById('modal').style.display = 'flex';
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            document.getElementById('modal').style.display = 'none';
            document.body.style.overflow = 'auto';
        }

        function showRegion(id, btn) {
            document.querySelectorAll('.region-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            document.getElementById('region-display').innerText = regionData[id];
        }

        window.onclick = (e) => {
            if (e.target == document.getElementById('modal')) closeModal();
        }
    </script>
</body>
</html>
    closeBtn.addEventListener('click', () => modal.style.display = 'none');
    modal.addEventListener('click', e => { if (e.target === modal) modal.style.display = 'none'; });
  </script>
</body>
</html>
