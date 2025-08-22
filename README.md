echo "# Kamille-minha-estrela-" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Coelho7kook/Kamille-minha-estrela-.git
git push -u origin main


<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Amor por Você</title>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Quicksand:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Quicksand', sans-serif;
            background: linear-gradient(135deg, #0a0a1a, #1a0a1a, #1a0a0a);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #fff;
            overflow: hidden;
            position: relative;
        }
        
        /* Céu noturno com estrelas */
        .night-sky {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            overflow: hidden;
        }
        
        .star {
            position: absolute;
            background-color: white;
            border-radius: 50%;
            animation: twinkle var(--duration, 4s) infinite ease-in-out;
        }
        
        @keyframes twinkle {
            0%, 100% { opacity: 0.2; transform: scale(0.8); }
            50% { opacity: 1; transform: scale(1); }
        }
        
        /* Lua e nuvens */
        .moon-container {
            position: absolute;
            top: 10%;
            right: 10%;
            width: 150px;
            height: 150px;
        }
        
        .moon {
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, #f8f3d4 0%, #d8c690 100%);
            border-radius: 50%;
            box-shadow: 0 0 40px rgba(248, 243, 212, 0.7);
            position: relative;
            z-index: 2;
        }
        
        .cloud {
            position: absolute;
            background: rgba(80, 80, 100, 0.8);
            border-radius: 50%;
            filter: blur(8px);
            z-index: 3;
        }
        
        .cloud-1 {
            width: 60px;
            height: 30px;
            top: 20px;
            left: -30px;
            animation: cloudMove 20s linear infinite;
        }
        
        .cloud-2 {
            width: 90px;
            height: 40px;
            top: 50px;
            left: -60px;
            animation: cloudMove 25s linear infinite;
        }
        
        .cloud-3 {
            width: 70px;
            height: 35px;
            top: 80px;
            left: -40px;
            animation: cloudMove 30s linear infinite;
        }
        
        @keyframes cloudMove {
            0% { transform: translateX(250px); }
            100% { transform: translateX(-250px); }
        }
        
        /* Container principal */
        .container {
            width: 90%;
            max-width: 800px;
            background: rgba(15, 5, 10, 0.85);
            border-radius: 20px;
            overflow: hidden;
            position: relative;
            z-index: 10;
            box-shadow: 0 0 30px rgba(255, 0, 85, 0.4);
            animation: fadeIn 1.5s ease-out;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 0, 85, 0.2);
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        header {
            padding: 40px 20px;
            text-align: center;
            background: rgba(255, 0, 85, 0.1);
            position: relative;
            overflow: hidden;
        }
        
        h1 {
            font-family: 'Press Start 2P', cursive;
            font-size: 2.8rem;
            background: linear-gradient(45deg, #ff5aaf, #ff0066);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 15px;
            text-shadow: 0 0 15px rgba(255, 0, 85, 0.5);
            letter-spacing: 2px;
        }
        
        .subtitle {
            font-size: 1.2rem;
            color: #ff5aaf;
            max-width: 600px;
            margin: 0 auto;
        }
        
        .heart-loader {
            font-size: 4rem;
            color: #ff0066;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            opacity: 0;
            z-index: 5;
            animation: pulse 1.5s infinite;
        }
        
        @keyframes pulse {
            0% { transform: translate(-50%, -50%) scale(1); }
            50% { transform: translate(-50%, -50%) scale(1.2); }
            100% { transform: translate(-50%, -50%) scale(1); }
        }
        
        .content {
            padding: 30px;
            text-align: center;
        }
        
        .question-container {
            min-height: 250px;
            position: relative;
            margin: 20px 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 30px;
            background: rgba(30, 10, 20, 0.6);
            transition: all 0.5s ease;
        }
        
        .question-container h2 {
            font-size: 1.8rem;
            margin-bottom: 30px;
            color: #ff5aaf;
            font-weight: 500;
            text-shadow: 0 0 10px rgba(255, 0, 85, 0.3);
        }
        
        .buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }
        
        button {
            padding: 15px 40px;
            font-size: 1.2rem;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            position: relative;
            overflow: hidden;
            min-width: 180px;
            font-family: 'Press Start 2P', cursive;
            letter-spacing: 1px;
        }
        
        #yesBtn {
            background: linear-gradient(45deg, #ff0066, #c70039);
            color: white;
            z-index: 2;
            box-shadow: 0 5px 15px rgba(255, 0, 85, 0.4);
            text-shadow: 0 0 5px rgba(0, 0, 0, 0.5);
        }
        
        #yesBtn:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(255, 0, 85, 0.6);
        }
        
        #noBtn {
            background: linear-gradient(45deg, #222, #111);
            color: #ff5aaf;
            border: 2px solid #ff0066;
            position: absolute;
            transition: all 0.3s ease;
        }
        
        #noBtn:hover {
            color: white;
            background: linear-gradient(45deg, #ff0066, #c70039);
        }
        
        .result-container {
            display: none;
            text-align: center;
            padding: 20px;
            animation: fadeIn 1s ease;
        }
        
        .result-container h2 {
            font-family: 'Press Start 2P', cursive;
            font-size: 2.2rem;
            background: linear-gradient(45deg, #ff5aaf, #ff0066);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin: 20px 0;
            letter-spacing: 1px;
            line-height: 1.4;
        }
        
        .message {
            font-size: 1.2rem;
            line-height: 1.8;
            margin: 20px 0;
            padding: 30px;
            background: rgba(40, 15, 25, 0.6);
            border-radius: 15px;
            text-align: center;
            animation: slideIn 1s ease;
            position: relative;
        }
        
        @keyframes slideIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .message p {
            margin-bottom: 20px;
            color: #f8f8f8;
        }
        
        .highlight {
            color: #ff5aaf;
            font-weight: 700;
        }
        
        .pixel-art-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .pixel-art {
            width: 100px;
            height: 100px;
            image-rendering: pixelated;
            animation: float 3s ease-in-out infinite;
        }
        
        .pixel-art:nth-child(1) {
            animation-delay: 0s;
        }
        
        .pixel-art:nth-child(2) {
            animation-delay: 0.5s;
        }
        
        .pixel-art:nth-child(3) {
            animation-delay: 1s;
        }
        
        @keyframes float {
            0% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0); }
        }
        
        .gif-container {
            margin: 20px auto;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
            animation: float 4s ease-in-out infinite;
            max-width: 500px;
            border: 2px solid rgba(255, 0, 85, 0.3);
        }
        
        .gif-container img {
            width: 100%;
            display: block;
            border-radius: 15px;
        }
        
        .audio-control {
            margin: 20px 0;
            background: rgba(255, 0, 85, 0.2);
            padding: 15px 30px;
            border-radius: 10px;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid rgba(255, 0, 85, 0.3);
            font-weight: 500;
            color: #ff5aaf;
            font-family: 'Press Start 2P', cursive;
            font-size: 0.9rem;
            letter-spacing: 1px;
        }
        
        .audio-control:hover {
            background: rgba(255, 0, 85, 0.3);
            transform: scale(1.05);
        }
        
        footer {
            text-align: center;
            padding: 20px;
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.9rem;
            background: rgba(10, 5, 8, 0.8);
            border-top: 1px solid rgba(255, 0, 85, 0.2);
            font-family: 'Press Start 2P', cursive;
            letter-spacing: 1px;
        }
        
        /* Responsividade */
        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            .moon-container { 
                top: 5%;
                right: 5%;
                width: 100px;
                height: 100px;
            }
            .question-container h2 { font-size: 1.5rem; }
            button { padding: 12px 20px; font-size: 0.9rem; min-width: 150px; }
            .result-container h2 { font-size: 1.5rem; }
            .message { padding: 20px; }
        }
        
        @media (max-width: 480px) {
            h1 { font-size: 1.5rem; }
            .subtitle { font-size: 1rem; }
            .buttons { flex-direction: column; align-items: center; }
            #noBtn { position: relative; margin-top: 10px; }
            .pixel-art { width: 80px; height: 80px; }
        }
    </style>
</head>
<body>
    <!-- Céu noturno com estrelas -->
    <div class="night-sky" id="nightSky"></div>
    
    <!-- Lua e nuvens -->
    <div class="moon-container">
        <div class="moon"></div>
        <div class="cloud cloud-1"></div>
        <div class="cloud cloud-2"></div>
        <div class="cloud cloud-3"></div>
    </div>
    
    <!-- Container principal -->
    <div class="container">
        <header>
            <h1>PARA MINHA AMADA</h1>
            <p class="subtitle">O universo inteiro se ilumina quando penso em você</p>
            <div class="heart-loader" id="heartLoader">❤️</div>
        </header>
        
        <div class="content">
            <div class="question-container" id="questionContainer">
                <h2>Querida, você aceita ser minha estrela-guia para sempre?</h2>
                <div class="buttons">
                    <button id="yesBtn">SIM!</button>
                    <button id="noBtn">NÃO</button>
                </div>
            </div>
            
            <div class="result-container" id="resultContainer">
                <h2>FELIZ POR TER VOCÊ COMIGO!</h2>
                
                <div class="message">
                    <p>Minha amada, mesmo que estejamos separados pela distância, sinto você perto de mim a cada batida do meu coração. Cada estrela no céu me lembra do brilho dos seus olhos, cada lua cheia me faz sonhar com o dia em que estaremos juntos.</p>
                    
                    <p>Você é a poesia que minha alma sempre buscou, a melodia que acalenta meus dias, o sonho que se tornou realidade. Prometo honrar nosso amor todos os dias, cultivá-lo com carinho e esperança, e fazer de cada momento uma memória preciosa.</p>
                    
                    <p>Enquanto contamos os dias para nosso encontro, saiba que meu amor por você só cresce, transbordando em cada mensagem, cada ligação, cada pensamento.</p>
                </div>
                
                <!-- Pixel Art -->
                <div class="pixel-art-container">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%231a0a1a'/%3E%3Cpath fill='%23ff0066' d='M16,5 C19,5 22,7 23,10 C24,13 22,16 19,17 C16,18 13,16 12,13 C11,10 13,7 16,5 Z'/%3E%3C/svg%3E" alt="Coração Pixel" class="pixel-art">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%231a0a1a'/%3E%3Ccircle cx='16' cy='16' r='10' fill='%23ff5aaf'/%3E%3Ccircle cx='12' cy='12' r='2' fill='%23f8f3d4'/%3E%3Ccircle cx='20' cy='12' r='2' fill='%23f8f3d4'/%3E%3Cpath d='M12,20 Q16,24 20,20' stroke='%23f8f3d4' stroke-width='2' fill='none'/%3E%3C/svg%3E" alt="Rosto Pixel" class="pixel-art">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%231a0a1a'/%3E%3Cpath fill='%23ff0066' d='M5,16 L27,16 L27,27 L5,27 Z'/%3E%3Cpath fill='%23c70039' d='M11,5 L21,5 L27,16 L5,16 Z'/%3E%3Ccircle cx='9' cy='11' r='2' fill='%23f8f3d4'/%3E%3Ccircle cx='23' cy='11' r='2' fill='%23f8f3d4'/%3E%3C/svg%3E" alt="Casa Pixel" class="pixel-art">
                </div>
                
                <!-- GIF -->
                <div class="gif-container">
                    <img id="gifResult" src="amorr.gif" alt="Nosso amor">
                </div>
                
                <!-- Controle de música -->
                <div class="audio-control" id="musicToggle">
                    <span>♫ TOCAR NOSSA MÚSICA</span>
                </div>
            </div>
        </div>
        
        <footer>
            DESENVOLVIDO COM ♥ PARA A PESSOA MAIS ESPECIAL DO MEU UNIVERSO
        </footer>
    </div>
    
    <!-- Áudio -->
    <audio id="bgMusic" loop>
        <source src="musica1.mp3" type="audio/mpeg">
        Seu navegador não suporta o elemento de áudio.
    </audio>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Elementos DOM
            const noBtn = document.getElementById('noBtn');
            const yesBtn = document.getElementById('yesBtn');
            const questionContainer = document.getElementById('questionContainer');
            const heartLoader = document.getElementById('heartLoader');
            const resultContainer = document.getElementById('resultContainer');
            const musicToggle = document.getElementById('musicToggle');
            const bgMusic = document.getElementById('bgMusic');
            const nightSky = document.getElementById('nightSky');
            
            // Criar estrelas
            function createStars() {
                const starsCount = 150;
                
                for (let i = 0; i < starsCount; i++) {
                    const star = document.createElement('div');
                    star.classList.add('star');
                    
                    // Tamanho aleatório
                    const size = Math.random() * 3 + 1;
                    star.style.width = `${size}px`;
                    star.style.height = `${size}px`;
                    
                    // Posição aleatória
                    star.style.left = `${Math.random() * 100}%`;
                    star.style.top = `${Math.random() * 100}%`;
                    
                    // Duração da animação aleatória
                    star.style.setProperty('--duration', `${Math.random() * 5 + 2}s`);
                    
                    // Atraso aleatório
                    star.style.animationDelay = `${Math.random() * 5}s`;
                    
                    nightSky.appendChild(star);
                }
            }
            
            // Criar estrelas
            createStars();
            
            // Botão "Não" foge do mouse
            noBtn.addEventListener("mouseover", () => {
                const containerRect = questionContainer.getBoundingClientRect();
                const btnRect = noBtn.getBoundingClientRect();
                
                const maxX = containerRect.width - btnRect.width - 30;
                const maxY = containerRect.height - btnRect.height - 30;
                
                const newX = Math.floor(Math.random() * maxX);
                const newY = Math.floor(Math.random() * maxY);
                
                noBtn.style.transform = `translate(${newX}px, ${newY}px)`;
                
                // Criar estrelas quando o botão foge
                for(let i = 0; i < 10; i++) {
                    const star = document.createElement('div');
                    star.classList.add('star');
                    star.style.width = '2px';
                    star.style.height = '2px';
                    star.style.left = `${newX + btnRect.width/2}px`;
                    star.style.top = `${newY + btnRect.height/2}px`;
                    star.style.animation = `twinkle ${Math.random() * 3 + 1}s linear infinite`;
                    nightSky.appendChild(star);
                    
                    setTimeout(() => {
                        star.remove();
                    }, 3000);
                }
            });
            
            // Botão "Sim" mostra resultado
            yesBtn.addEventListener("click", () => {
                // Animação de transição
                questionContainer.style.opacity = "0";
                questionContainer.style.transform = "translateY(-20px)";
                
                // Mostrar loader
                setTimeout(() => {
                    heartLoader.style.opacity = "1";
                    questionContainer.style.display = "none";
                }, 500);
                
                // Tocar música após 1s
                setTimeout(() => {
                    bgMusic.play();
                    musicToggle.innerHTML = '<span>♫ PAUSAR MÚSICA</span>';
                }, 1000);
                
                // Mostrar resultado após 3s
                setTimeout(() => {
                    heartLoader.style.opacity = "0";
                    setTimeout(() => {
                        heartLoader.style.display = "none";
                        resultContainer.style.display = "block";
                        
                        // Criar chuva de estrelas
                        for(let i = 0; i < 50; i++) {
                            const star = document.createElement('div');
                            star.classList.add('star');
                            star.sty
