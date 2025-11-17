<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal RM - A. Menarini | Simulador IA</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>
        body {
            background-color: #000000;
            color: #E5E7EB;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        .neon-red { color: #DC143C; text-shadow: 0 0 10px #DC143C, 0 0 20px #DC143C; }
        .neon-blue { color: #00D4FF; text-shadow: 0 0 10px #00D4FF, 0 0 20px #00D4FF; }
        .btn-neon-red {
            background: linear-gradient(135deg, #DC143C, #B22222);
            color: white;
            box-shadow: 0 0 15px #DC143C;
            transition: all 0.3s ease;
        }
        .btn-neon-red:hover {
            box-shadow: 0 0 25px #DC143C, 0 0 40px #DC143C;
            transform: scale(1.05);
        }
        .btn-neon-blue {
            background: linear-gradient(135deg, #00D4FF, #1E90FF);
            color: #000;
            font-weight: bold;
            box-shadow: 0 0 15px #00D4FF;
        }
        .btn-neon-blue:hover {
            box-shadow: 0 0 25px #00D4FF, 0 0 40px #00D4FF;
            transform: scale(1.05);
        }
        .card-neon {
            background: rgba(20, 20, 30, 0.8);
            border: 1px solid #333;
            backdrop-filter: blur(8px);
            transition: all 0.3s ease;
        }
        .card-neon:hover {
            border-color: #DC143C;
            box-shadow: 0 0 20px rgba(220, 20, 60, 0.5);
        }
        .img-neon {
            border: 2px solid #00D4FF;
            box-shadow: 0 0 20px #00D4FF, 0 0 40px rgba(0, 212, 255, 0.3);
            transition: all 0.3s ease;
            border-radius: 1rem;
        }
        .img-neon:hover {
            box-shadow: 0 0 30px #00D4FF, 0 0 60px rgba(0, 212, 255, 0.6);
        }
        .modal-did {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.95);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 100;
            padding: 1rem;
        }
        .modal-did iframe {
            width: 100%;
            max-width: 900px;
            height: 80vh;
            border: 2px solid #00D4FF;
            border-radius: 1rem;
            box-shadow: 0 0 30px #00D4FF;
        }
        .checkbox-neon:checked {
            accent-color: #00D4FF;
            box-shadow: 0 0 15px #00D4FF;
        }
        .progress-bar {
            height: 20px;
            background: #333;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 0 15px rgba(0, 212, 255, 0.3);
        }
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #00D4FF, #1E90FF);
            transition: width 0.5s ease;
        }
        .voice-status {
            position: absolute;
            bottom: 10px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0, 212, 255, 0.2);
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.9rem;
            color: #00D4FF;
            backdrop-filter: blur(5px);
            border: 1px solid #00D4FF;
        }
        .transcript-box {
            position: absolute;
            bottom: 60px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0, 0, 0, 0.8);
            padding: 12px 16px;
            border-radius: 12px;
            max-width: 90%;
            max-height: 120px;
            overflow-y: auto;
            border: 1px solid #00D4FF;
            font-size: 0.85rem;
        }
        #feedback-box {
            background: rgba(0, 212, 255, 0.1);
            border-color: #00D4FF;
            backdrop-filter: blur(5px);
        }
        #feedback-box.show {
            opacity: 1;
            transform: scale(1);
        }
    </style>
</head>
<body class="min-h-screen">

    <!-- Header -->
    <header class="bg-black border-b border-gray-800 shadow-lg fixed w-full z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold neon-red">
                <i class="fas fa-heartbeat mr-2"></i> A. Menarini - Portal RM
            </div>
            <ul class="flex space-x-8 text-gray-300">
                <li><a href="#simulador" class="hover:neon-blue transition">Simulador IA</a></li>
                <li><a href="#autoformacion" class="hover:neon-blue transition">Autoformación</a></li>
                <li><a href="#performance" class="hover:neon-blue transition">Performance</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero -->
    <section class="pt-32 pb-20 text-center bg-gradient-to-b from-black to-gray-900">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center justify-center gap-6 mb-6">
                <h1 class="text-4xl md:text-6xl font-bold neon-red leading-tight text-center md:text-left">
                    Simulador IA:<br>Entrena con Médicos Virtuales
                </h1>
                <img src="LOGO.png" alt="Logo Menarini" class="w-32 md:w-40 h-auto object-contain">
            </div>
            <p class="text-xl text-gray-300 mb-8 max-w-3xl mx-auto">
                Practica roleplays con agentes IA especializados. Meta: <strong class="neon-blue">80% respuestas adecuadas</strong> | <strong class="neon-blue">10 prácticas/mes</strong>
            </p>
            <button onclick="startSimulator('general')" class="btn-neon-red px-10 py-4 rounded-lg text-lg font-bold">
                Iniciar Roleplay General
            </button>
        </div>
    </section>

    <!-- Simulador Central -->
    <section id="simulador" class="py-20">
        <div class="container mx-auto px-6">
            <h2 class="text-4xl font-bold text-center neon-red mb-12">Simulador de Entrenamiento IA</h2>
            <p class="text-center text-gray-400 mb-16 max-w-2xl mx-auto">
                Elige tu nivel y practica con agentes IA que responden como médicos reales.
            </p>
            <div class="grid md:grid-cols-3 gap-8 mb-12">
                <div class="card-neon p-8 rounded-xl text-center">
                    <h3 class="text-2xl font-bold neon-blue mb-3">Nivel Básico</h3>
                    <p class="text-gray-400 mb-4">Diálogos introductorios</p>
                    <button onclick="startSimulator('basico')" class="btn-neon-blue w-full py-3 rounded-lg">Iniciar</button>
                </div>
                <div class="card-neon p-8 rounded-xl text-center">
                    <h3 class="text-2xl font-bold neon-blue mb-3">Nivel Pleno</h3>
                    <p class="text-gray-400 mb-4">Objeciones técnicas</p>
                    <button onclick="startSimulator('pleno')" class="btn-neon-blue w-full py-3 rounded-lg">Iniciar</button>
                </div>
                <div class="card-neon p-8 rounded-xl text-center">
                    <h3 class="text-2xl font-bold neon-blue mb-3">Nivel Excelente</h3>
                    <p class="text-gray-400 mb-4">Cierre y manejo avanzado</p>
                    <button onclick="startSimulator('excelente')" class="btn-neon-blue w-full py-3 rounded-lg">Iniciar</button>
                </div>
            </div>
        </div>
    </section>

    <!-- AUTOformación PRÁCTICA -->
    <section id="autoformacion" class="py-20 bg-gray-900">
        <div class="container mx-auto px-6">
            <h2 class="text-4xl font-bold text-center neon-red mb-16">Autoformación Práctica con IA</h2>

            <!-- LÍNEA MENARINI -->
            <div class="mb-20">
                <h3 class="text-3xl font-bold text-center neon-blue mb-8">Línea Menarini</h3>
                <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-10 items-center">
                    <div class="text-center">
                        <img src="Cardio.png" alt="Cardiólogo" class="w-full max-w-md mx-auto img-neon">
                    </div>
                    <div class="flex flex-col justify-center">
                        <p class="text-gray-300 mb-6">Entrena con un médico virtual realista (D-ID).</p>
                        <button onclick="openDIDAgentWithVoice()"
                                class="btn-neon-red w-full py-5 rounded-xl text-xl font-bold">
                            Roleplay
                        </button>
                    </div>
                </div>
            </div>

            <!-- LÍNEA GUIDOTTI -->
            <div>
                <h3 class="text-3xl font-bold text-center neon-blue mb-8">Línea Guidotti</h3>
                <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-10 items-center">
                    <div class="order-2 md:order-1 flex flex-col justify-center">
                        <p class="text-gray-300 mb-6">Entrena con un agente IA especializado en esta línea.</p>
                        <button onclick="startSimulator('guidotti')"
                                class="btn-neon-red w-full py-5 rounded-xl text-xl font-bold">
                            Roleplay
                        </button>
                    </div>
                    <div class="order-1 md:order-2 text-center">
                        <img src="General.png" alt="Médico General" class="w-full max-w-md mx-auto img-neon">
                    </div>
                </div>
            </div>

            <!-- Contador -->
            <div class="text-center mt-16 bg-black p-8 rounded-xl card-neon max-w-md mx-auto">
                <p class="text-lg font-semibold text-gray-400">Prácticas completadas este mes:</p>
                <p class="text-5xl font-bold neon-blue" id="practicas-count">0</p>
                <p class="text-sm text-gray-500">Meta: 10 prácticas</p>
            </div>
        </div>
    </section>

    <!-- PERFORMANCE -->
    <section id="performance" class="py-20">
        <div class="container mx-auto px-6">
            <h2 class="text-4xl font-bold text-center neon-red mb-12">Evaluación de Performance</h2>

            <!-- Progreso Mensual -->
            <div class="card-neon p-6 rounded-xl max-w-2xl mx-auto mb-12">
                <h3 class="text-xl neon-blue mb-4 text-center">Progreso Mensual</h3>
                <div class="space-y-3">
                    <div>
                        <p class="text-sm text-gray-400">Prácticas completadas: <span id="monthly-practices">0</span>/10</p>
                        <div class="progress-bar">
                            <div id="practices-progress" class="progress-fill w-0"></div>
                        </div>
                    </div>
                    <div>
                        <p class="text-sm text-gray-400">Promedio de cumplimiento: <span id="avg-percentage">0%</span></p>
                        <div class="progress-bar">
                            <div id="compliance-progress" class="progress-fill w-0"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Evaluación Actual -->
            <div class="card-neon p-10 rounded-xl max-w-5xl mx-auto mb-12">
                <p class="text-center text-gray-400 mb-8">Criterios evaluados automáticamente desde tu voz en D-ID</p>
                <div class="grid md:grid-cols-2 gap-6" id="criteria-list"></div>

                <div class="mt-10 p-6 bg-black bg-opacity-50 rounded-lg text-center border border-gray-700">
                    <p class="text-lg text-gray-400">Puntaje Actual:</p>
                    <p class="text-5xl font-bold neon-blue" id="total-score">0</p>
                    <p class="text-xl mt-2">
                        <span id="percentage">0%</span> de cumplimiento
                        <span class="block text-sm mt-1 text-gray-500">(Meta: 80% = 8/10)</span>
                    </p>

                    <!-- CAJA DE RETROALIMENTACIÓN -->
                    <div id="feedback-box" class="mt-6 p-4 rounded-lg border text-sm font-medium transition-all duration-500 opacity-0 scale-95">
                        <p id="feedback-text" class="text-gray-300"></p>
                    </div>
                </div>

                <div class="mt-6 flex justify-center gap-4">
                    <button onclick="exportPDF()" class="btn-neon-blue px-6 py-3 rounded-lg text-sm">
                        <i class="fas fa-file-pdf mr-2"></i> Exportar PDF
                    </button>
                    <button onclick="resetPerformance()" class="btn-neon-red px-6 py-3 rounded-lg text-sm">
                        Reiniciar
                    </button>
                </div>
            </div>

            <!-- Historial -->
            <div class="card-neon p-8 rounded-xl max-w-5xl mx-auto">
                <h3 class="text-2xl neon-blue mb-6 text-center">Historial de Evaluaciones</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-sm text-left text-gray-300">
                        <thead class="text-xs uppercase bg-gray-900">
                            <tr>
                                <th class="px-4 py-3">Fecha</th>
                                <th class="px-4 py-3">Puntaje</th>
                                <th class="px-4 py-3">% Cumplimiento</th>
                                <th class="px-4 py-3">Criterios</th>
                            </tr>
                        </thead>
                        <tbody id="history-body"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </section>

    <!-- Modal D-ID -->
    <div id="didModal" class="hidden modal-did">
        <div class="relative w-full max-w-4xl">
            <button onclick="closeDIDAgent()" class="absolute top-4 right-4 bg-black text-white px-4 py-2 rounded-lg neon-red z-10">
                X Salir
            </button>
            <iframe
                src="https://studio.d-id.com/agents/share?id=v2_agt_C_J257on&utm_source=copy&key=WjI5dloyeGxMVzloZFhSb01ud3hNVEU0TkRjek9EZzNORGN3TVRBNU5EYzJNak02TURKSFpIaFVYMEl4V1VSc2NrczBSVjlsTWpkcA=="
                frameborder="0"
                allow="camera; microphone; autoplay"
                class="w-full h-full">
            </iframe>
            <div class="voice-status" id="voice-status">Cargando...</div>
            <div class="transcript-box">
                <p class="text-xs text-gray-400 mb-1">Transcripción en vivo:</p>
                <p id="voice-transcript" class="text-sm text-neon-blue"></p>
            </div>
        </div>
    </div>

    <!-- Modal Simulador -->
    <div id="simModal" class="fixed inset-0 bg-black bg-opacity-90 hidden flex items-center justify-center z-50 p-4">
        <div class="card-neon p-8 rounded-xl max-w-3xl w-full h-[600px] flex flex-col">
            <h3 id="simTitle" class="text-2xl font-bold neon-blue mb-4 text-center">Roleplay en curso...</h3>
            <div id="simContent" class="flex-1 overflow-y-auto bg-gray-900 p-6 rounded-lg mb-4 space-y-4 border border-gray-700">
                <p class="text-sm"><strong class="neon-blue">Médico IA:</strong> Buenos días, ¿qué producto desea discutir?</p>
            </div>
            <div class="flex gap-3">
                <input id="userInput" type="text" class="flex-1 p-4 bg-gray-800 border border-gray-700 rounded-lg text-white placeholder-gray-500 focus:border-neon-blue" placeholder="Escribe tu respuesta...">
                <button onclick="sendResponse()" class="btn-neon-blue px-8 py-4 rounded-lg font-bold">Enviar</button>
            </div>
            <button onclick="endSimulator()" class="mt-4 neon-red hover:underline text-center">Finalizar y Registrar</button>
            <button onclick="closeSimulator()" class="mt-2 text-gray-500 hover:underline text-center">Salir</button>
        </div>
    </div>

    <!-- SCRIPT COMPLETO -->
    <script>
        // === CONFIGURACIÓN ===
        const AIRTABLE_API_KEY = 'TU_API_KEY_AQUI';
        const AIRTABLE_BASE_ID = 'TU_BASE_ID_AQUI';
        const AIRTABLE_TABLE = 'Performance';

        // === VARIABLES GLOBALES ===
        let practiceCount = 0;
        let evaluation = {};
        let voiceTranscript = '';
        let recognition = null;

        const criteria = [
            "El representante se presentó con su nombre y el nombre de Menarini",
            "El representante abre retomando la visita anterior o mencionando el objetivo de la visita",
            "Mencionó la marca del producto al menos 3 veces",
            "Explicó el mecanismo de acción del producto",
            "Hizo preguntas abiertas sobre las necesidades del médico",
            "Contestó las preguntas del médico",
            "Solicitó al médico usar el producto en un paciente",
            "Mencionó la presentación y dosis del producto",
            "Refirió las farmacias en las que se puede localizar el producto",
            "Mencionó en qué farmacia puede encontrar el producto y el precio"
        ];

        // === INICIALIZACIÓN ===
        document.addEventListener('DOMContentLoaded', () => {
            try {
                practiceCount = parseInt(localStorage.getItem('practices') || '0');
                const saved = localStorage.getItem('lastEvaluation');
                if (saved) evaluation = JSON.parse(saved);
                updatePracticeCount();
                loadHistory();
                renderCriteria();
                updateMonthlyProgress();
            } catch (e) {
                console.error(e);
                localStorage.clear();
                location.reload();
            }
        });

        // === VOZ: Web Speech API ===
        function startVoiceRecognition() {
            if (!('SpeechRecognition' in window) && !('webkitSpeechRecognition' in window)) {
                alert('Tu navegador no soporta reconocimiento de voz. Usa Chrome.');
                return false;
            }

            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            recognition = new SpeechRecognition();
            recognition.lang = 'es-MX';
            recognition.interimResults = true;
            recognition.continuous = true;

            voiceTranscript = '';

            recognition.onresult = (event) => {
                let final = '';
                for (let i = event.resultIndex; i < event.results.length; i++) {
                    if (event.results[i].isFinal) {
                        final += event.results[i][0].transcript + ' ';
                    }
                }
                if (final) {
                    voiceTranscript += final;
                    document.getElementById('voice-transcript').textContent = voiceTranscript.trim();
                    evaluateLive(voiceTranscript);
                }
            };

            recognition.onerror = () => {
                document.getElementById('voice-status').textContent = 'Error de micrófono';
            };

            recognition.onend = () => {
                if (!document.getElementById('didModal').classList.contains('hidden')) {
                    recognition.start();
                }
            };

            try {
                recognition.start();
                return true;
            } catch (e) {
                return false;
            }
        }

        // === EVALUACIÓN EN VIVO ===
        function evaluateLive(text) {
            const l = text.toLowerCase().replace(/[^\w\sáéíóúñ]/gi, ' ');
            evaluation = {
                0: /(hola|buenos|buenas).*menarini.*(nombre|soy)/i.test(l),
                1: /(objetivo.*visita|visita anterior|retomando)/i.test(l),
                2: (l.match(/\bmenarinin?\b/gi) || []).length >= 3,
                3: /(mecanismo.*acción|cómo funciona|actúa|bloquea|inhibe)/i.test(l),
                4: /(qué necesita|cómo le va|cuénteme|qué opina|necesidades)/i.test(l),
                5: true,
                6: /(usar.*paciente|probar.*paciente|recetar|administrar)/i.test(l),
                7: /(presentación|dosis|mg|comprimido|cápsula)/i.test(l),
                8: /(farmacia.*disponible|encuentra.*farmacia|vend.*farmacia)/i.test(l),
                9: /(farmacia.*precio|costo.*farmacia|\d+ pesos)/i.test(l)
            };
            renderCriteria();
        }

        // === D-ID ===
        function openDIDAgentWithVoice() {
            const modal = document.getElementById('didModal');
            const status = document.getElementById('voice-status');
            const transcript = document.getElementById('voice-transcript');
            if (!modal || !status || !transcript) return;

            modal.classList.remove('hidden');
            status.textContent = 'Iniciando voz...';
            transcript.textContent = '';

            if (startVoiceRecognition()) {
                status.textContent = 'Escuchando...';
            }
        }

        function closeDIDAgent() {
            const modal = document.getElementById('didModal');
            if (modal) modal.classList.add('hidden');
            if (recognition) recognition.stop();

            if (voiceTranscript.trim()) {
                evaluateDIDPerformance(voiceTranscript);
            }

            practiceCount++;
            localStorage.setItem('practices', practiceCount);
            updatePracticeCount();
        }

        function evaluateDIDPerformance(text) {
            evaluateLive(text);
            const score = Object.values(evaluation).filter(Boolean).length;
            saveEvaluation(score);
        }

        // === RENDER CRITERIOS ===
        function renderCriteria() {
            const c = document.getElementById('criteria-list');
            if (!c) return;
            c.innerHTML = '';
            criteria.forEach((t, i) => {
                const checked = !!evaluation[i];
                c.innerHTML += `
                    <label class="flex items-center space-x-3 cursor-pointer group">
                        <input type="checkbox" class="checkbox-neon w-5 h-5" ${checked ? 'checked' : ''} disabled>
                        <span class="text-base md:text-lg ${checked ? 'neon-blue font-bold' : 'text-gray-300'} group-hover:neon-blue transition">
                            ${checked ? 'Checkmark ' : ''}${t}
                        </span>
                    </label>
                `;
            });
            updateScoreDisplay();
        }

        // === ACTUALIZAR PUNTAJE Y RETROALIMENTACIÓN ===
        function updateScoreDisplay() {
            const s = Object.values(evaluation).filter(Boolean).length;
            const t = document.getElementById('total-score');
            const p = document.getElementById('percentage');
            if (t) t.textContent = s;
            if (p) {
                const pct = Math.round((s / 10) * 100);
                p.textContent = `${pct}%`;
                p.className = pct >= 80 ? 'neon-blue' : 'neon-red';
            }
            updateFeedback();
        }

        function updateFeedback() {
            const percentage = Math.round((Object.values(evaluation).filter(Boolean).length / 10) * 100);
            const box = document.getElementById('feedback-box');
            const text = document.getElementById('feedback-text');

            let message = '';
            let colorClass = '';

            if (percentage <= 49) {
                message = "Debes seguir preparándote, revisa los criterios de evaluación e inténtalo de nuevo";
                colorClass = 'text-red-400 border-red-500 bg-red-900/20';
            } else if (percentage <= 79) {
                message = "Estás progresando, sigue esforzándote para que consigas el puntaje aprobatorio. Revisa los criterios que te faltaron en la tabla de criterios.";
                colorClass = 'text-yellow-400 border-yellow-500 bg-yellow-900/20';
            } else if (percentage <= 89) {
                message = "Estás haciendo un gran trabajo, sigue practicando por la excelencia";
                colorClass = 'text-cyan-400 border-cyan-500 bg-cyan-900/20';
            } else if (percentage <= 95) {
                message = "Muy bien, eres uno de los mejores en este ejercicio, mantente así y lograrás grandes resultados con tus médicos";
                colorClass = 'text-green-400 border-green-500 bg-green-900/20';
            } else {
                message = "Excelente trabajo, aplica todo lo que sabes con tus médicos y comparte tu experiencia con tus compañeros";
                colorClass = 'text-emerald-400 border-emerald-500 bg-emerald-900/20 font-bold';
            }

            text.textContent = message;
            box.className = `mt-6 p-4 rounded-lg border text-sm font-medium transition-all duration-500 show ${colorClass}`;
        }

        // === GUARDAR, HISTORIAL, PDF ===
        async function saveEvaluation(score) {
            const pct = Math.round((score / 10) * 100);
            const rec = {
                fields: {
                    Fecha: new Date().toISOString().split('T')[0],
                    Puntaje: score,
                    Porcentaje: pct,
                    Criterios: criteria.filter((_,i) => evaluation[i]).join(' | '),
                    Usuario: localStorage.getItem('userName') || 'RM'
                }
            };

            if (AIRTABLE_API_KEY !== 'TU_API_KEY_AQUI') {
                await fetch(`https://api.airtable.com/v0/${AIRTABLE_BASE_ID}/${AIRTABLE_TABLE}`, {
                    method: 'POST',
                    headers: { 'Authorization': `Bearer ${AIRTABLE_API_KEY}`, 'Content-Type': 'application/json' },
                    body: JSON.stringify({ records: [rec] })
                }).catch(() => {});
            }

            const h = JSON.parse(localStorage.getItem('evalHistory') || '[]');
            h.push({ date: new Date().toLocaleDateString('es-MX'), score, percentage: pct, criteria: rec.fields.Criterios });
            localStorage.setItem('evalHistory', JSON.stringify(h));
            localStorage.setItem('lastEvaluation', JSON.stringify(evaluation));
            loadHistory();
            updateMonthlyProgress();
        }

        function loadHistory() {
            const b = document.getElementById('history-body');
            if (!b) return;
            const h = JSON.parse(localStorage.getItem('evalHistory') || '[]').slice(-10).reverse();
            b.innerHTML = h.map(r => `
                <tr class="border-b border-gray-800">
                    <td class="px-4 py-3">${r.date}</td>
                    <td class="px-4 py-3">${r.score}/10</td>
                    <td class="px-4 py-3 ${r.percentage >= 80 ? 'neon-blue' : 'neon-red'}">${r.percentage}%</td>
                    <td class="px-4 py-3 text-xs">${r.criteria}</td>
                </tr>
            `).join('');
        }

        function updateMonthlyProgress() {
            const h = JSON.parse(localStorage.getItem('evalHistory') || '[]');
            const avg = h.length ? Math.round(h.reduce((a,b)=>a+b.percentage,0)/h.length) : 0;
            const e = document.getElementById('avg-percentage');
            const b = document.getElementById('compliance-progress');
            if (e) e.textContent = `${avg}%`;
            if (b) b.style.width = `${avg}%`;
        }

        function updatePracticeCount() {
            const c = document.getElementById('practicas-count');
            const m = document.getElementById('monthly-practices');
            const b = document.getElementById('practices-progress');
            if (c) c.textContent = practiceCount;
            if (m) m.textContent = practiceCount;
            if (b) b.style.width = `${Math.min((practiceCount/10)*100,100)}%`;
        }

        function exportPDF() {
            if (!window.jspdf) return alert('jsPDF no cargó.');
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF();
            doc.setFontSize(16); doc.text('Reporte Performance - Menarini', 20, 20);
            doc.setFontSize(12); doc.text(`Fecha: ${new Date().toLocaleDateString('es-MX')}`, 20, 30);
            doc.text(`Puntaje: ${document.getElementById('total-score')?.textContent || '0'}/10`, 20, 40);
            doc.text(`Cumplimiento: ${document.getElementById('percentage')?.textContent || '0%'}`, 20, 50);
            doc.text('Criterios:', 20, 70);
            let y = 80;
            criteria.forEach((c,i) => { if (evaluation[i]) { doc.text(`Checkmark ${c}`, 30, y); y+=8; } });
            doc.save('performance_menarini.pdf');
        }

        function resetPerformance() {
            if (confirm('¿Reiniciar evaluación actual?')) {
                evaluation = {}; 
                voiceTranscript = '';
                localStorage.removeItem('lastEvaluation');
                document.getElementById('voice-transcript').textContent = '';
                renderCriteria();
                updateFeedback();
            }
        }

        // === SIMULADOR TEXTO ===
        function startSimulator(s) {
            const t = { guidotti: 'Línea Guidotti', general: 'General', basico: 'Básico', pleno: 'Pleno', excelente: 'Excelente' };
            const m = document.getElementById('simModal');
            const title = document.getElementById('simTitle');
            const c = document.getElementById('simContent');
            if (!m || !title || !c) return;
            title.textContent = `Roleplay – ${t[s] || 'Iniciado'}`;
            m.classList.remove('hidden');
            c.innerHTML = `<p class="text-sm"><strong class="neon-blue">Médico IA:</strong> Buenos días, ¿qué producto desea discutir?</p>`;
        }

        function sendResponse() {
            const i = document.getElementById('userInput');
            const c = document.getElementById('simContent');
            if (!i || !c || !i.value.trim()) return;
            c.innerHTML += `<p class="text-sm text-right"><strong class="neon-red">Tú:</strong> ${i.value}</p>`;
            setTimeout(() => {
                const r = ["¿Mecanismo de acción?", "¿Comparado con otros?", "¿Costo?"];
                c.innerHTML += `<p class="text-sm"><strong class="neon-blue">Médico IA:</strong> ${r[Math.floor(Math.random()*r.length)]}</p>`;
                c.scrollTop = c.scrollHeight;
            }, 1200);
            i.value = '';
        }

        function endSimulator() {
            practiceCount++; localStorage.setItem('practices', practiceCount); updatePracticeCount();
            alert('Práctica registrada.'); closeSimulator();
        }

        function closeSimulator() {
            const m = document.getElementById('simModal');
            if (m) m.classList.add('hidden');
        }
    </script>

    <!-- CHATBOT GoGry -->
    <script src="https://cdn.botpress.cloud/webchat/v3.4/inject.js"></script>
    <script src="https://files.bpcontent.cloud/2025/10/21/14/20251021142223-UG6D10B0.js" defer></script>

</body>
</html>
