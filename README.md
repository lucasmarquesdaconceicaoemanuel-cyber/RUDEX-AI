# RUDEX-AI
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RUDEX AI - Chatbot</title>
</head>
<body style="background: #0d0d0d; color: #ff3333; font-family: 'Courier New', monospace; margin: 0; padding: 15px; display: flex; flex-direction: column; height: 95vh;">

    <h2 style="text-align: center; margin: 5px 0; color: #ff3333; text-shadow: 0 0 10px #ff0000;">RUDEX AI • ASSISTENTE V1</h2>
    
    <div id="chat-box" style="flex: 1; border: 1px solid #ff3333; background: #141414; border-radius: 5px; padding: 10px; overflow-y: auto; margin-bottom: 10px; box-shadow: inset 0 0 10px #000;">
        <div style="color: #888; font-style: italic; margin-bottom: 10px;">[Sistema: RUDEX Inicializado. Digite algo para começar...]</div>
    </div>

    <div style="display: flex; gap: 5px; margin-bottom: 10px;">
        <input type="text" id="user-input" placeholder="Converse com a IA..." style="flex: 1; padding: 10px; background: #1a1a1a; border: 1px solid #ff3333; color: #fff; border-radius: 3px; font-family: monospace;">
        <button onclick="enviarMensagem()" style="background: #ff3333; color: #000; border: none; padding: 10px 15px; font-weight: bold; cursor: pointer; border-radius: 3px;">ENVIAR</button>
    </div>

    <div style="height: 120px; border: 1px solid #00ff00; background: #051a05; border-radius: 5px; padding: 8px; overflow-y: auto;">
        <span style="color: #00ff00; font-weight: bold; font-size: 11px;">[MEMÓRIA ESTÁTICA JSON EM TEMPO REAL]</span>
        <pre id="json-debug" style="margin: 5px 0; color: #00ff00; font-size: 12px;"></pre>
    </div>

    <script>
        // 1. METADE MEMÓRIA: Base de dados estruturada em JSON (Dicionário de intenções)
        let memoriaJSON = {
            "oi": "Olá! Sou o RUDEX AI. Como posso te ajudar hoje?",
            "quem e voce": "Eu sou o RUDEX, uma inteligência artificial assistente criada para rodar localmente.",
            "o que voce faz": "Eu posso conversar com você, processar comandos e aprender novas respostas em tempo real.",
            "daisy bell": "Daisy, Daisy, give me your answer do... Uma IA nunca esquece suas raízes eletrônicas."
        };

        // Variáveis de controle do motor dinâmico
        let modoAprendizado = false;
        let ultimaPerguntaDesconhecida = "";

        const chatBox = document.getElementById('chat-box');
        const userInput = document.getElementById('user-input');
        const jsonDebug = document.getElementById('json-debug');

        // Atualiza a visualização da memória na tela
        function renderizarMemoria() {
            jsonDebug.innerText = JSON.stringify(memoriaJSON, null, 4);
        }

        // Função para limpar e normalizar o texto (remover acentos e pontos)
        function normalizarTexto(texto) {
            return texto.toLowerCase()
                .normalize("NFD").replace(/[\u0300-\u036f]/g, "") // Remove acentos
                .replace(/[?.,!]/g, "") // Remove pontuação
                .trim();
        }

        function adicionarMensagem(autor, texto, cor) {
            const msg = document.createElement('div');
            msg style.marginBottom = "8px";
            msg.innerHTML = `<strong style="color: ${cor}">${autor}:</strong> ${texto}`;
            chatBox.appendChild(msg);
            chatBox.scrollTop = chatBox.scrollHeight; // Rola o chat para baixo
        }

        // 2. METADE PROCESSAMENTO DINÂMICO: O motor lógico da IA
        function enviarMensagem() {
            let textoOriginal = userInput.value;
            let textoLimpo = normalizarTexto(textoOriginal);
            
            if (textoLimpo === "") return;

            // Mostra a fala do usuário no chat
            adicionarMensagem("Você", textoOriginal, "#fff");
            userInput.value = "";

            // Fluxo A: Se a IA estava esperando a resposta para aprender algo novo
            if (modoAprendizado) {
                memoriaJSON[ultimaPerguntaDesconhecida] = textoOriginal; // Salva a resposta exata do usuário
                adicionarMensagem("RUDEX AI", "Entendido! Memorizei essa resposta. Pode testar agora.", "#ff3333");
                modoAprendizado = false;
                ultimaPerguntaDesconhecida = "";
                renderizarMemoria();
                return;
            }

            // Fluxo B: Processamento e busca na memória JSON
            if (memoriaJSON[textoLimpo] !== undefined) {
                // Resposta encontrada
                setTimeout(() => {
                    adicionarMensagem("RUDEX AI", memoriaJSON[textoLimpo], "#ff3333");
                }, 400);
            } else {
                // Resposta NÃO encontrada: Ativa o aprendizado dinâmico
                setTimeout(() => {
                    adicionarMensagem("RUDEX AI", "Eu ainda não sei como responder a isso. O que eu deveria responder?", "#ffcc00");
                    modoAprendizado = true;
                    ultimaPerguntaDesconhecida = textoLimpo;
                }, 400);
            }
        }

        // Permite enviar a mensagem apertando "Enter" no teclado do celular
        userInput.addEventListener("keypress", function(event) {
            if (event.key === "Enter") {
                enviarMensagem();
            }
        });

        // Inicializa a tela mostrando a memória padrão
        renderizarMemoria();
    </script>
</body>
</html>
