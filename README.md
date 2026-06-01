<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Gerador de Senhas Fortes | SecurityPro</title>
    <meta name="description" content="Gerador de senhas seguras com múltiplas funcionalidades: força, personalização e avaliação de segurança.">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Roboto', sans-serif;
        }

        body {
            background: linear-gradient(145deg, #0b1120 0%, #111827 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 1.5rem;
        }

        .card {
            max-width: 680px;
            width: 100%;
            background: rgba(17, 24, 39, 0.85);
            backdrop-filter: blur(2px);
            border-radius: 2.5rem;
            box-shadow: 0 25px 45px -12px rgba(0, 0, 0, 0.5), 0 0 0 1px rgba(74, 144, 226, 0.15);
            overflow: hidden;
            transition: transform 0.2s ease;
        }

        .card:hover {
            transform: scale(1.01);
        }

        .header {
            background: rgba(31, 41, 55, 0.7);
            padding: 1.6rem 2rem;
            border-bottom: 1px solid rgba(59, 130, 246, 0.3);
        }

        .header h1 {
            font-size: 1.9rem;
            font-weight: 700;
            background: linear-gradient(135deg, #c084fc, #60a5fa);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.3px;
            display: inline-flex;
            align-items: center;
            gap: 12px;
        }

        .header p {
            color: #9ca3af;
            margin-top: 0.5rem;
            font-size: 0.95rem;
        }

        .content {
            padding: 2rem 2rem 2rem 2rem;
        }

        /* Área da senha principal */
        .password-area {
            background: #0f172ad9;
            border-radius: 1.8rem;
            padding: 0.25rem;
            border: 1px solid #334155;
            transition: all 0.2s;
            margin-bottom: 1.8rem;
        }

        .password-wrapper {
            display: flex;
            align-items: center;
            background: #0a0f1c;
            border-radius: 1.6rem;
            padding: 0.2rem 0.2rem 0.2rem 1.5rem;
            flex-wrap: wrap;
            gap: 0.6rem;
        }

        #senhaOutput {
            flex: 1;
            background: transparent;
            border: none;
            font-size: 1.5rem;
            font-weight: 600;
            font-family: 'Menlo', 'Fira Code', monospace;
            color: #e2e8f0;
            padding: 1rem 0;
            letter-spacing: 1px;
            outline: none;
            word-break: break-all;
        }

        .btn-icon {
            background: #1e293b;
            border: none;
            color: #94a3b8;
            padding: 0.85rem 1.2rem;
            border-radius: 1.5rem;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
        }

        .btn-icon:hover {
            background: #2d3a52;
            color: white;
            transform: translateY(-2px);
        }

        .btn-primary {
            background: #3b82f6;
            color: white;
            box-shadow: 0 4px 12px rgba(59,130,246,0.3);
        }

        .btn-primary:hover {
            background: #2563eb;
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(59,130,246,0.4);
        }

        /* opções de personalização */
        .options-grid {
            background: #11182770;
            padding: 1.4rem 1.4rem;
            border-radius: 1.8rem;
            margin: 1.5rem 0;
            border: 1px solid #2d3a4e;
        }

        .row-opt {
            display: flex;
            flex-wrap: wrap;
            gap: 1.2rem;
            justify-content: space-between;
            margin-bottom: 1.4rem;
        }

        .opt-item {
            display: flex;
            align-items: center;
            gap: 10px;
            background: #0f172a;
            padding: 0.5rem 1rem;
            border-radius: 2rem;
        }

        .opt-item label {
            color: #cbd5e6;
            font-weight: 500;
        }

        input[type="checkbox"] {
            width: 18px;
            height: 18px;
            accent-color: #3b82f6;
            cursor: pointer;
        }

        input[type="range"] {
            width: 180px;
            cursor: pointer;
            background: #2d3a52;
            height: 4px;
            border-radius: 10px;
        }

        .length-value {
            background: #1e293b;
            padding: 0.2rem 0.7rem;
            border-radius: 2rem;
            font-weight: 600;
            color: #60a5fa;
        }

        .strength-section {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 1rem;
            margin: 1.2rem 0 0.8rem;
        }

        .strength-meter {
            flex: 1;
            height: 10px;
            background: #1e293b;
            border-radius: 12px;
            overflow: hidden;
        }

        .strength-fill {
            width: 0%;
            height: 100%;
            transition: width 0.25s ease;
            background: #ef4444;
        }

        .strength-text {
            font-weight: 700;
            font-size: 0.85rem;
            padding: 0.2rem 0.9rem;
            background: #0f172a;
            border-radius: 20px;
            color: #e2e8f0;
        }

        /* nova seção de melhorias: gerar múltiplas senhas e histórico */
        .advanced-features {
            margin-top: 2rem;
            border-top: 1px solid #2d3a4e;
            padding-top: 1.5rem;
        }

        .badge {
            background: #3b82f620;
            color: #60a5fa;
            font-size: 0.7rem;
            border-radius: 30px;
            padding: 0.2rem 0.7rem;
            font-weight: 500;
        }

        .history-box {
            background: #0a0f1c;
            border-radius: 1.4rem;
            padding: 0.8rem;
            margin: 1rem 0;
        }

        .history-list {
            max-height: 160px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .history-item {
            background: #111827;
            padding: 0.6rem 1rem;
            border-radius: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-family: monospace;
            font-size: 0.85rem;
            border-left: 3px solid #3b82f6;
            word-break: break-all;
        }

        .copy-history {
            background: none;
            border: none;
            color: #60a5fa;
            cursor: pointer;
            font-size: 1.1rem;
        }

        .btn-secondary {
            background: #2d3a52;
            color: #e2e8f0;
            border: none;
            padding: 0.6rem 1rem;
            border-radius: 2rem;
            font-weight: 500;
            cursor: pointer;
            transition: 0.2s;
        }

        .btn-secondary:hover {
            background: #405a7a;
        }

        .flex-btns {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            margin-top: 12px;
        }

        @media (max-width: 560px) {
            .content {
                padding: 1.5rem;
            }
            #senhaOutput {
                font-size: 1rem;
            }
            .opt-item {
                padding: 0.3rem 0.8rem;
            }
        }
        .toast-msg {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: #1e293bdd;
            backdrop-filter: blur(8px);
            color: #fff;
            padding: 8px 18px;
            border-radius: 40px;
            font-size: 0.8rem;
            z-index: 999;
            pointer-events: none;
            opacity: 0;
            transition: opacity 0.2s;
        }
    </style>
</head>
<body>
<div class="card">
    <div class="header">
        <h1>🔐 Gerador Forte <span style="font-size: 1.8rem;">⚡</span></h1>
        <p>Crie senhas robustas com critérios avançados e análise de força</p>
    </div>
    <div class="content">
        <!-- Exibição da senha principal -->
        <div class="password-area">
            <div class="password-wrapper">
                <input type="text" id="senhaOutput" readonly placeholder="Clique em Gerar" value="S3nh@F0rt3#2025">
                <button class="btn-icon" id="copyMainBtn" title="Copiar senha">📋 Copiar</button>
                <button class="btn-icon btn-primary" id="generateBtn">🔄 Gerar nova</button>
            </div>
        </div>

        <!-- Painel de opções de personalização (melhorias extensivas) -->
        <div class="options-grid">
            <div class="row-opt">
                <div class="opt-item"><label>🔠 Maiúsculas</label><input type="checkbox" id="uppercase" checked></div>
                <div class="opt-item"><label>🔡 Minúsculas</label><input type="checkbox" id="lowercase" checked></div>
                <div class="opt-item"><label>🔢 Números</label><input type="checkbox" id="numbers" checked></div>
                <div class="opt-item"><label>✨ Símbolos</label><input type="checkbox" id="symbols" checked></div>
            </div>
            <div class="row-opt">
                <div class="opt-item"><label>📏 Comprimento:</label><input type="range" id="lengthSlider" min="6" max="32" value="14"><span id="lengthValue" class="length-value">14</span></div>
                <div class="opt-item"><label>🚫 Evitar ambíguos?</label><input type="checkbox" id="noAmbiguous"></div>
            </div>
        </div>

        <!-- Medidor de força (melhoria de avaliação) -->
        <div class="strength-section">
            <div class="strength-meter"><div class="strength-fill" id="strengthFill"></div></div>
            <span class="strength-text" id="strengthLabel">Força: Média</span>
        </div>

        <!-- melhorias extras: Gerador de múltiplas senhas (lote) e histórico -->
        <div class="advanced-features">
            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px;">
                <h3 style="color: #e2e8f0; font-size: 1.2rem;">📋 Gerar Lote & Histórico</h3>
                <span class="badge">⭐ Melhoria Pro</span>
            </div>
            <div class="flex-btns">
                <button id="generateFiveBtn" class="btn-secondary">🎲 Gerar 5 senhas fortes</button>
                <button id="clearHistoryBtn" class="btn-secondary">🗑️ Limpar histórico</button>
            </div>
            <div class="history-box">
                <div style="font-size:0.75rem; color:#9ca3af; margin-bottom:6px;">Últimas senhas geradas (clique 📋 para copiar)</div>
                <div id="historyList" class="history-list">
                    <div class="history-item" style="opacity:0.6;">Nenhuma senha no histórico</div>
                </div>
            </div>
            <div class="flex-btns">
                <button id="copyAllHistoryBtn" class="btn-secondary" style="background:#2c3e66;">📑 Copiar todas</button>
            </div>
            <p style="font-size: 0.7rem; color: #6b7280; margin-top: 16px;">💡 Melhorias aplicadas: medidor de força em tempo real, geração em lote, histórico persistente (localStorage), exclusão de caracteres ambíguos, e botão de copiar com feedback.</p>
        </div>
    </div>
</div>
<div id="toastMsg" class="toast-msg">✅ Copiado!</div>

<script>
    // -------- DOM elements ----------
    const senhaInput = document.getElementById('senhaOutput');
    const generateBtn = document.getElementById('generateBtn');
    const copyMainBtn = document.getElementById('copyMainBtn');
    const uppercaseCheck = document.getElementById('uppercase');
    const lowercaseCheck = document.getElementById('lowercase');
    const numbersCheck = document.getElementById('numbers');
    const symbolsCheck = document.getElementById('symbols');
    const lengthSlider = document.getElementById('lengthSlider');
    const lengthSpan = document.getElementById('lengthValue');
    const noAmbiguousCheck = document.getElementById('noAmbiguous');
    const strengthFill = document.getElementById('strengthFill');
    const strengthLabel = document.getElementById('strengthLabel');
    const generateFiveBtn = document.getElementById('generateFiveBtn');
    const clearHistoryBtn = document.getElementById('clearHistoryBtn');
    const historyContainer = document.getElementById('historyList');
    const copyAllHistoryBtn = document.getElementById('copyAllHistoryBtn');

    // conjuntos de caracteres
    const UPPER = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
    const LOWER = 'abcdefghijklmnopqrstuvwxyz';
    const NUMBERS = '0123456789';
    const SYMBOLS = '!@#$%^&*()_+[]{}<>?/.,;:~-=';

    // caracteres ambíguos (I, l, 1, O, 0, etc)
    const AMBIGUOUS_UPPER = 'IO';
    const AMBIGUOUS_LOWER = 'il';
    const AMBIGUOUS_NUM = '01';
    const AMBIGUOUS_SYMBOLS = '|\\/`';

    // Histórico (array máximo 10)
    let passwordHistory = [];

    // Carregar histórico do localStorage (melhoria extra)
    function loadHistoryFromStorage() {
        const stored = localStorage.getItem('securePassHistory');
        if(stored) {
            try {
                passwordHistory = JSON.parse(stored);
                if(!Array.isArray(passwordHistory)) passwordHistory = [];
                if(passwordHistory.length > 12) passwordHistory = passwordHistory.slice(0,12);
                renderHistory();
            } catch(e) { passwordHistory = []; }
        }
    }

    function saveHistoryToStorage() {
        localStorage.setItem('securePassHistory', JSON.stringify(passwordHistory.slice(0,12)));
    }

    function addToHistory(password) {
        // evitar duplicados consecutivos? não precisa, mas mantém últimas
        if(password && password.length > 0) {
            passwordHistory.unshift(password);
            if(passwordHistory.length > 12) passwordHistory.pop();
            renderHistory();
            saveHistoryToStorage();
        }
    }

    function renderHistory() {
        if(!historyContainer) return;
        if(passwordHistory.length === 0) {
            historyContainer.innerHTML = `<div class="history-item" style="opacity:0.6;">Nenhuma senha no histórico</div>`;
            return;
        }
        historyContainer.innerHTML = passwordHistory.map((pass, idx) => `
            <div class="history-item">
                <span style="font-family: monospace; flex:1; overflow-x: auto;">${escapeHtml(pass)}</span>
                <button class="copy-history" data-password="${escapeHtml(pass)}" title="Copiar esta senha">📋</button>
            </div>
        `).join('');
        // adicionar eventos para cada botão de copiar do histórico
        document.querySelectorAll('.copy-history').forEach(btn => {
            btn.addEventListener('click', (e) => {
                e.stopPropagation();
                const pwd = btn.getAttribute('data-password');
                if(pwd) copyToClipboard(pwd, "Senha copiada!");
            });
        });
    }

    function escapeHtml(str) {
        return str.replace(/[&<>]/g, function(m) {
            if(m === '&') return '&amp;';
            if(m === '<') return '&lt;';
            if(m === '>') return '&gt;';
            return m;
        }).replace(/[\uD800-\uDBFF][\uDC00-\uDFFF]/g, function(c) {
            return c;
        });
    }

    // gerar caracteres baseado nas opções
    function getCharacterSet() {
        let charset = '';
        if (uppercaseCheck.checked) charset += UPPER;
        if (lowercaseCheck.checked) charset += LOWER;
        if (numbersCheck.checked) charset += NUMBERS;
        if (symbolsCheck.checked) charset += SYMBOLS;

        if (noAmbiguousCheck.checked) {
            // remove caracteres ambíguos do charset
            let filtered = '';
            for(let ch of charset) {
                let isAmb = false;
                if(AMBIGUOUS_UPPER.includes(ch) && uppercaseCheck.checked) isAmb = true;
                if(AMBIGUOUS_LOWER.includes(ch) && lowercaseCheck.checked) isAmb = true;
                if(AMBIGUOUS_NUM.includes(ch) && numbersCheck.checked) isAmb = true;
                if(AMBIGUOUS_SYMBOLS.includes(ch) && symbolsCheck.checked) isAmb = true;
                if(!isAmb) filtered += ch;
            }
            return filtered;
        }
        return charset;
    }

    // gerar senha aleatória
    function generateRandomPassword() {
        let charset = getCharacterSet();
        let length = parseInt(lengthSlider.value, 10);
        if (charset.length === 0) return "Selecione ao menos 1 tipo!";
        let password = '';
        for (let i = 0; i < length; i++) {
            const randomIndex = Math.floor(Math.random() * charset.length);
            password += charset[randomIndex];
        }
        // Garantir que contenha pelo menos um caractere de cada tipo selecionado (optional - melhoria de robustez)
        password = enforceAtLeastOnePerType(password, charset, length);
        return password;
    }

    // função extra para garantir que a senha tenha ao menos um de cada categoria ativa (melhoria de qualidade)
    function enforceAtLeastOnePerType(password, charset, targetLen) {
        // verifica se algum grupo ativo não está presente
        let needed = [];
        if (uppercaseCheck.checked && !/[A-Z]/.test(password)) needed.push(getRandomChar(UPPER));
        if (lowercaseCheck.checked && !/[a-z]/.test(password)) needed.push(getRandomChar(LOWER));
        if (numbersCheck.checked && !/[0-9]/.test(password)) needed.push(getRandomChar(NUMBERS));
        if (symbolsCheck.checked && !/[!@#$%^&*()_+[\]{}<>?/.,;:~=-]/.test(password)) needed.push(getRandomChar(SYMBOLS));
        if (noAmbiguousCheck.checked) {
            // re-filtrar os caracteres adicionados para não incluir ambiguos
            needed = needed.filter(ch => {
                if(AMBIGUOUS_UPPER.includes(ch)) return false;
                if(AMBIGUOUS_LOWER.includes(ch)) return false;
                if(AMBIGUOUS_NUM.includes(ch)) return false;
                if(AMBIGUOUS_SYMBOLS.includes(ch)) return false;
                return true;
            });
        }
        if (needed.length > 0) {
            let passArr = password.split('');
            for (let req of needed) {
                if (passArr.length > 0) {
                    let replaceIndex = Math.floor(Math.random() * passArr.length);
                    passArr[replaceIndex] = req;
                } else {
                    passArr.push(req);
                }
            }
            let newPass = passArr.join('');
            if (newPass.length < targetLen && targetLen > newPass.length) {
                let charsetFill = getCharacterSet();
                while(newPass.length < targetLen && charsetFill.length) {
                    newPass += charsetFill[Math.floor(Math.random() * charsetFill.length)];
                }
            } else if (newPass.length > targetLen) {
                newPass = newPass.slice(0, targetLen);
            }
            return newPass;
        }
        return password;
    }

    function getRandomChar(str) {
        if(!str || str.length===0) return 'A';
        return str[Math.floor(Math.random() * str.length)];
    }

    // medidor de força (avaliação com base em comprimento, variedade)
    function evaluateStrength(password) {
        let score = 0;
        let len = password.length;
        let hasUpper = /[A-Z]/.test(password);
        let hasLower = /[a-z]/.test(password);
        let hasNum = /[0-9]/.test(password);
        let hasSymb = /[!@#$%^&*()_+[\]{}<>?/.,;:~=-]/.test(password);
        let variety = (hasUpper?1:0)+(hasLower?1:0)+(hasNum?1:0)+(hasSymb?1:0);

        score += Math.min(len * 4, 40);
        score += variety * 12;
        if (len >= 12) score += 10;
        if (len >= 16) score += 10;
        if (variety >= 3) score += 15;
        if (variety === 4) score += 10;

        if (score >= 80) return { level: 'FORTÍSSIMA', color: '#10b981', width: '100%' };
        if (score >= 60) return { level: 'FORTE', color: '#3b82f6', width: '75%' };
        if (score >= 40) return { level: 'MÉDIA', color: '#f59e0b', width: '50%' };
        return { level: 'FRACA', color: '#ef4444', width: '30%' };
    }

    function updateStrengthMeter(password) {
        const evalObj = evaluateStrength(password);
        strengthFill.style.backgroundColor = evalObj.color;
        strengthFill.style.width = evalObj.width;
        strengthLabel.innerText = `Força: ${evalObj.level}`;
        strengthLabel.style.color = evalObj.color;
    }

    // gerar e atualizar tela principal com histórico automático
    function generateAndDisplay() {
        let newPass = generateRandomPassword();
        if(newPass === "Selecione ao menos 1 tipo!") {
            senhaInput.value = newPass;
            updateStrengthMeter("Selecione opções");
            return;
        }
        senhaInput.value = newPass;
        updateStrengthMeter(newPass);
        addToHistory(newPass);
    }

    // gerar lote de 5 senhas e adicionar ao histórico sem recarregar principal
    function generateBatch(count = 5) {
        let batchPasswords = [];
        for(let i=0; i<count; i++) {
            let pwd = generateRandomPassword();
            if(pwd && pwd !== "Selecione ao menos 1 tipo!") {
                batchPasswords.push(pwd);
            } else {
                batchPasswords.push("[erro] marque tipos");
            }
        }
        // adicionar ao histórico (cada uma)
        for(let p of batchPasswords) {
            if(p && !p.includes("erro")) addToHistory(p);
        }
        // Opcional: exibir a última gerada na principal
        if(batchPasswords.length && batchPasswords[0] !== "[erro] marque tipos") {
            senhaInput.value = batchPasswords[0];
            updateStrengthMeter(batchPasswords[0]);
        }
        showToast(`✅ ${batchPasswords.length} senhas geradas!`);
    }

    function copyToClipboard(text, successMsg = "Copiado!") {
        if (!text) return;
        navigator.clipboard.writeText(text).then(() => {
            showToast(successMsg);
        }).catch(() => {
            alert("Não foi possível copiar.");
        });
    }

    function showToast(msg) {
        const toast = document.getElementById('toastMsg');
        if(toast) {
            toast.innerText = msg;
            toast.style.opacity = '1';
            setTimeout(() => { toast.style.opacity = '0'; }, 1500);
        }
    }

    // eventos
    generateBtn.addEventListener('click', () => generateAndDisplay());
    copyMainBtn.addEventListener('click', () => {
        if(senhaInput.value && senhaInput.value !== "Selecione ao menos 1 tipo!") {
            copyToClipboard(senhaInput.value, "Senha copiada!");
        } else {
            showToast("Nenhuma senha válida");
        }
    });

    lengthSlider.addEventListener('input', () => {
        lengthSpan.innerText = lengthSlider.value;
        if(senhaInput.value && !senhaInput.value.includes("Selecione")) generateAndDisplay(); // atualiza ao mudar comprimento
        else generateAndDisplay();
    });

    // atualiza opções: quando qualquer checkbox mudar, gerar nova
    const checkboxes = [uppercaseCheck, lowercaseCheck, numbersCheck, symbolsCheck, noAmbiguousCheck];
    checkboxes.forEach(ch => {
        ch.addEventListener('change', () => generateAndDisplay());
    });

    generateFiveBtn.addEventListener('click', () => generateBatch(5));
    clearHistoryBtn.addEventListener('click', () => {
        passwordHistory = [];
        renderHistory();
        saveHistoryToStorage();
        showToast("Histórico limpo");
    });
    copyAllHistoryBtn.addEventListener('click', () => {
        if(passwordHistory.length === 0) {
            showToast("Nenhuma senha no histórico");
            return;
        }
        const allPasswords = passwordHistory.join('\n');
        copyToClipboard(allPasswords, `${passwordHistory.length} senhas copiadas!`);
    });

    // inicializar
    loadHistoryFromStorage();
    generateAndDisplay();
</script>
</body>
</html>