🛡️ Detector de Phishing com IA (n8n)

Este projeto implementa um workflow no n8n que utiliza Inteligência Artificial (Google Gemini) para analisar mensagens e identificar possíveis tentativas de phishing.

O fluxo:

Recebe mensagens via Webhook (ex: e-mail, formulário, chat, etc.)

Normaliza os dados recebidos

Envia a mensagem para a IA analisar

Classifica o risco como: baixo, médio ou alto

Envia alerta via Telegram para riscos médio e alto

Salva o histórico no Google Sheets

Retorna resposta pelo Webhook

🚀 Funcionalidades

✅ Recebe mensagens via Webhook

✅ Análise automática com IA (Google Gemini)

✅ Classificação de risco: baixo / médio / alto

✅ Alerta automático no Telegram

✅ Registro de histórico no Google Sheets

✅ Estrutura pronta para uso em ambientes corporativos

✅ Sem exposição de tokens ou credenciais no repositório

🧠 Casos de uso

SOC / Blue Team

Monitoramento de phishing em empresas

Triagem automática de mensagens suspeitas

Projetos de automação com n8n + IA

Demonstração de portfólio em cibersegurança e automação

🗂️ Estrutura do Workflow

Webhook - Receber Mensagem

Set - Normalizar Mensagem (padroniza campos: mensagem, origem, remetente)

AI Agent (Google Gemini) analisa o conteúdo

IF - Risco Alto / Médio / Baixo faz a decisão de rota

Telegram - Alerta (para risco médio e alto)

Google Sheets - Histórico salva:

Data

Mensagem

Risco

Origem

Remetente

Respond to Webhook retorna a resposta ao chamador

⚙️ Como usar
1️⃣ Importar o workflow no n8n

Abra seu n8n

Vá em Workflows → Import

Cole o JSON deste repositório

Salve o workflow

2️⃣ Configurar credenciais (OBRIGATÓRIO)

Este projeto usa:

🤖 Telegram Bot API

📊 Google Sheets API

🧠 Google Gemini API

⚠️ Por segurança, nenhuma credencial está incluída neste repositório.
Você deve criar e configurar suas próprias credenciais no n8n.

No n8n:

Vá em Credentials

Crie:

Telegram API

Google Sheets OAuth

Google Gemini / PaLM API

Depois, associe cada credencial ao respectivo node do workflow

3️⃣ Configurar o Chat ID do Telegram

Nos nodes:

Telegram - Alerta Alto

Telegram - Alerta Médio

Substitua:

SEU_CHAT_ID


Pelo ID do seu chat no Telegram, por exemplo:

123456789

4️⃣ Configurar o Google Sheets

No node Google Sheets - Histórico:

Selecione sua planilha

Crie uma aba chamada: Historico

Crie as seguintes colunas na primeira linha:

data | mensagem | risco | origem | remetente


O workflow já está preparado para preencher essas colunas automaticamente.

🔐 Segurança

✅ Nenhum token, API key ou credencial sensível é exposto neste repositório

✅ Cada usuário deve configurar suas próprias credenciais

✅ O campo SEU_CHAT_ID é apenas um placeholder

✅ Pronto para uso em ambientes reais e corporativos

🧪 Exemplo de uso

Você pode enviar uma requisição POST para o Webhook com um JSON como:

{
  "message": "Sua conta foi comprometida, clique aqui para recuperar agora!"
}


O sistema irá:

Analisar com IA

Classificar o risco

Enviar alerta (se médio ou alto)

Registrar no Google Sheets

📌 Tecnologias utilizadas

n8n

Google Gemini (IA)

Telegram Bot API

Google Sheets API

Webhooks REST

👨‍💻 Autor 

Paula Sabino

Projeto desenvolvido para fins de automação, cibersegurança e portfólio profissional.