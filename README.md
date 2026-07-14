<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aimbot Professional</title>
    <style>
        /* Reset e estilos base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: linear-gradient(135deg, #0f0f1a 0%, #1a1a2e 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #e0e0e0;
        }

        /* Container principal com efeito glassmorphism */
        .container {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 40px;
            max-width: 420px;
            width: 90%;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            transition: all 0.3s ease;
        }

        .container:hover {
            border-color: rgba(100, 180, 255, 0.3);
            box-shadow: 0 30px 60px -12px rgba(0, 100, 255, 0.15);
        }

        /* Título */
        h1 {
            font-size: 1.8rem;
            font-weight: 600;
            text-align: center;
            margin-bottom: 32px;
            background: linear-gradient(135deg, #64b5f6, #42a5f5);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: -0.5px;
        }

        /* Grupo de controle */
        .control-group {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        /* Botão Aimbot com animação */
        .btn-aimbot {
            background: linear-gradient(135deg, #1e3a5f, #2a4a7f);
            border: 1px solid rgba(100, 180, 255, 0.2);
            color: #e0f0ff;
            padding: 16px 32px;
            border-radius: 16px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
            letter-spacing: 0.5px;
            text-transform: uppercase;
        }

        .btn-aimbot::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transition: left 0.5s ease;
        }

        .btn-aimbot:hover::before {
            left: 100%;
        }

        .btn-aimbot:hover {
            background: linear-gradient(135deg, #2a4a7f, #3a5a9f);
            border-color: rgba(100, 180, 255, 0.5);
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(0, 100, 255, 0.3);
        }

        .btn-aimbot:active {
            transform: translateY(0);
            box-shadow: 0 5px 15px -3px rgba(0, 100, 255, 0.2);
        }

        .btn-aimbot.active {
            background: linear-gradient(135deg, #1b5e20, #2e7d32);
            border-color: rgba(100, 255, 150, 0.4);
            box-shadow: 0 0 25px rgba(0, 200, 80, 0.2);
        }

        .btn-aimbot.active:hover {
            background: linear-gradient(135deg, #2e7d32, #388e3c);
            box-shadow: 0 10px 25px -5px rgba(0, 200, 80, 0.3);
        }

        /* Indicador de status */
        .status-indicator {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 16px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: #666;
            transition: all 0.3s ease;
        }

        .status-dot.active {
            background: #4caf50;
            box-shadow: 0 0 12px rgba(76, 175, 80, 0.5);
        }

        .status-text {
            font-size: 0.9rem;
            color: #aaa;
            font-weight: 500;
        }

        /* Campo de configuração */
        .config-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .config-label {
            font-size: 0.85rem;
            color: #999;
            font-weight: 500;
            letter-spacing: 0.3px;
        }

        .config-input {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 12px 16px;
            color: #e0e0e0;
            font-size: 1rem;
            transition: all 0.3s ease;
            outline: none;
            width: 100%;
        }

        .config-input:focus {
            border-color: rgba(100, 180, 255, 0.5);
            background: rgba(255, 255, 255, 0.08);
            box-shadow: 0 0 20px rgba(100, 180, 255, 0.1);
        }

        .config-input::placeholder {
            color: #666;
        }

        .config-hint {
            font-size: 0.75rem;
            color: #777;
            margin-top: 4px;
        }

        /* Responsividade */
        @media (max-width: 480px) {
            .container {
                padding: 24px;
                border-radius: 16px;
            }

            h1 {
                font-size: 1.4rem;
                margin-bottom: 24px;
            }

            .btn-aimbot {
                padding: 14px 24px;
                font-size: 1rem;
            }
        }

        /* Animação de pulse para o botão ativo */
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(76, 175, 80, 0.4); }
            70% { box-shadow: 0 0 0 15px rgba(76, 175, 80, 0); }
            100% { box-shadow: 0 0 0 0 rgba(76, 175, 80, 0); }
        }

        .btn-aimbot.active {
            animation: pulse 2s infinite;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎯 Aimbot Pro</h1>
        
        <div class="control-group">
            <!-- Botão principal -->
            <button id="aimbotToggle" class="btn-aimbot">
                ⚡ Ativar Aimbot
            </button>

            <!-- Indicador de status -->
            <div class="status-indicator">
                <div class="status-dot" id="statusDot"></div>
                <span class="status-text" id="statusText">Sistema desativado</span>
            </div>

            <!-- Campo de configuração do FOV -->
            <div class="config-group">
                <label for="fovRadius" class="config-label">Raio do FOV (pixels)</label>
                <input type="number" id="fovRadius" class="config-input" 
                       value="150" min="50" max="500" step="10"
                       placeholder="Ex: 150">
                <span class="config-hint">💡 Valor entre 50 e 500 pixels</span>
            </div>
        </div>
    </div>

    <!-- Canvas para o FOV e simulação -->
    <canvas id="gameCanvas" style="display: none;"></canvas>

    <script>
        /**
         * Aimbot System - Módulo principal
         * 
         * Funcionalidades:
         * - Ativação/desativação do aimbot
         * - Círculo FOV configurável no centro da tela
         * - Travamento automático na cabeça dos inimigos
         * - Interface responsiva e animada
         */

        class AimbotSystem {
            constructor() {
                // Elementos da UI
                this.toggleButton = document.getElementById('aimbotToggle');
                this.statusDot = document.getElementById('statusDot');
                this.statusText = document.getElementById('statusText');
                this.fovInput = document.getElementById('fovRadius');
                
                // Estado do sistema
                this.isActive = false;
                this.fovRadius = parseInt(this.fovInput.value) || 150;
                this.target = null;
                
                // Canvas para overlay
                this.canvas = document.createElement('canvas');
                this.ctx = this.canvas.getContext('2d');
                this.setupCanvas();
                
                // Inimigos simulados (para demonstração)
                this.enemies = this.generateEnemies(8);
                
                // Inicializar eventos
                this.initEvents();
                
                // Iniciar loop de renderização
                this.render();
            }

            /**
             * Configura o canvas para overlay
             */
            setupCanvas() {
                this.canvas.style.position = 'fixed';
                this.canvas.style.top = '0';
                this.canvas.style.left = '0';
                this.canvas.style.width = '100vw';
                this.canvas.style.height = '100vh';
                this.canvas.style.pointerEvents = 'none';
                this.canvas.style.zIndex = '9999';
                this.canvas.width = window.innerWidth;
                this.canvas.height = window.innerHeight;
                document.body.appendChild(this.canvas);
                
                // Atualizar tamanho do canvas ao redimensionar
                window.addEventListener('resize', () => {
                    this.canvas.width = window.innerWidth;
                    this.canvas.height = window.innerHeight;
                });
            }

            /**
             * Gera inimigos simulados para demonstração
             */
            generateEnemies(count) {
                const enemies = [];
                for (let i = 0; i < count; i++) {
                    enemies.push({
                        x: Math.random() * window.innerWidth,
                        y: Math.random() * window.innerHeight,
                        vx: (Math.random() - 0.5) * 2,
                        vy: (Math.random() - 0.5) * 2,
                        radius: 20,
                        headRadius: 8,
                        alive: true
                    });
                }
                return enemies;
            }

            /**
             * Inicializa eventos da interface
             */
            initEvents() {
                // Toggle do aimbot
                this.toggleButton.addEventListener('click', () => this.toggle());
                
                // Atualizar FOV
                this.fovInput.addEventListener('input', (e) => {
                    const value = parseInt(e.target.value);
                    if (value >= 50 && value <= 500) {
                        this.fovRadius = value;
                    }
                });
                
                // Tecla de atalho (espaço para ativar/desativar)
                document.addEventListener('keydown', (e) => {
                    if (e.code === 'Space' && !e.repeat) {
                        e.preventDefault();
                        this.toggle();
                    }
                });
            }

            /**
             * Alterna estado do aimbot
             */
            toggle() {
                this.isActive = !this.isActive;
                
                // Atualizar UI
                this.toggleButton.classList.toggle('active');
                this.toggleButton.textContent = this.isActive ? '🔴 Desativar Aimbot' : '⚡ Ativar Aimbot';
                this.statusDot.classList.toggle('active');
                this.statusText.textContent = this.isActive ? 'Sistema ativo - monitorando' : 'Sistema desativado';
                
                if (!this.isActive) {
                    this.target = null;
                    this.canvas.style.display = 'none';
                } else {
                    this.canvas.style.display = 'block';
                }
            }

            /**
             * Encontra o melhor alvo dentro do FOV
             */
            findTarget() {
                if (!this.isActive) return null;
                
                const centerX = window.innerWidth / 2;
                const centerY = window.innerHeight / 2;
                let bestTarget = null;
                let bestDistance = this.fovRadius;
                
                for (const enemy of this.enemies) {
                    if (!enemy.alive) continue;
                    
                    // Calcular distância do centro do FOV até a cabeça do inimigo
                    const dx = enemy.x - centerX;
                    const dy = (enemy.y - enemy.radius + enemy.headRadius) - centerY;
                    const distance = Math.sqrt(dx * dx + dy * dy);
                    
                    if (distance <= this.fovRadius && distance < bestDistance) {
                        bestDistance = distance;
                        bestTarget = enemy;
                    }
                }
                
                return bestTarget;
            }

            /**
             * Atualiza a posição da câmera para seguir o alvo
             */
            updateCamera() {
                if (!this.isActive || !this.target) return;
                
                // Simular movimento da câmera para seguir a cabeça do alvo
                const headX = this.target.x;
                const headY = this.target.y - this.target.radius + this.target.headRadius;
                
                // Em um jogo real, aqui você moveria a câmera
                // Para demonstração, apenas mostramos o rastro
                this.ctx.beginPath();
                this.ctx.arc(headX, headY, 4, 0, Math.PI * 2);
                this.ctx.fillStyle = '#ff4444';
                this.ctx.fill();
            }

            /**
             * Atualiza posição dos inimigos simulados
             */
            updateEnemies() {
                for (const enemy of this.enemies) {
                    enemy.x += enemy.vx;
                    enemy.y += enemy.vy;
                    
                    // Quicar nas bordas
                    if (enemy.x < enemy.radius || enemy.x > window.innerWidth - enemy.radius) {
                        enemy.vx *= -1;
                    }
                    if (enemy.y < enemy.radius || enemy.y > window.innerHeight - enemy.radius) {
                        enemy.vy *= -1;
                    }
                }
            }

            /**
             * Renderiza o overlay
             */
            render() {
                // Limpar canvas
                this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
                
                if (this.isActive) {
                    const centerX = window.innerWidth / 2;
                    const centerY = window.innerHeight / 2;
                    
                    // Desenhar círculo FOV
                    this.ctx.beginPath();
                    this.ctx.arc(centerX, centerY, this.fovRadius, 0, Math.PI * 2);
                    this.ctx.strokeStyle = 'rgba(100, 200, 255, 0.6)';
                    this.ctx.lineWidth = 2;
                    this.ctx.stroke();
                    
                    // Preenchimento sutil do FOV
                    this.ctx.beginPath();
                    this.ctx.arc(centerX, centerY, this.fovRadius, 0, Math.PI * 2);
                    this.ctx.fillStyle = 'rgba(100, 200, 255, 0.05)';
                    this.ctx.fill();
                    
                    // Desenhar inimigos
                    for (const enemy of this.enemies) {
                        if (!enemy.alive) continue;
                        
                        // Corpo do inimigo
                        this.ctx.beginPath();
                        this.ctx.arc(enemy.x, enemy.y, enemy.radius, 0, Math.PI * 2);
                        this.ctx.fillStyle = 'rgba(255, 100, 100, 0.3)';
                        this.ctx.fill();
                        this.ctx.strokeStyle = 'rgba(255, 100, 100, 0.5)';
                        this.ctx.lineWidth = 1;
                        this.ctx.stroke();
                        
                        // Cabeça do inimigo
                        this.ctx.beginPath();
                        this.ctx.arc(enemy.x, enemy.y - enemy.radius + enemy.headRadius, enemy.headRadius, 0, Math.PI * 2);
                        this.ctx.fillStyle = 'rgba(255, 50, 50, 0.6)';
                        this.ctx.fill();
                    }
                    
                    // Encontrar e atualizar alvo
                    this.target = this.findTarget();
                    
                    // Destacar alvo atual
                    if (this.target) {
                        this.ctx.beginPath();
                        this.ctx.arc(this.target.x, this.target.y - this.target.radius + this.target.headRadius, 
                                    this.target.headRadius + 4, 0, Math.PI * 2);
                        this.ctx.strokeStyle = '#00ff88';
                        this.ctx.lineWidth = 2;
                        this.ctx.stroke();
                        
                        // Linha do centro até o alvo
                        this.ctx.beginPath();
                        this.ctx.moveTo(centerX, centerY);
                        this.ctx.lineTo(this.target.x, this.target.y - this.target.radius + this.target.headRadius);
                        this.ctx.strokeStyle = 'rgba(0, 255, 136, 0.2)';
                        this.ctx.setLineDash([5, 5]);
                        this.ctx.stroke();
                        this.ctx.setLineDash([]);
                        
                        // Atualizar câmera para seguir o alvo
                        this.updateCamera();
                    }
                }
                
                // Atualizar inimigos
                this.updateEnemies();
                
                // Próximo frame
                requestAnimationFrame(() => this.render());
            }
        }

        // Inicializar sistema quando a página carregar
        document.addEventListener('DOMContentLoaded', () => {
            new AimbotSystem();
        });
    </script>
</body>
</html>
