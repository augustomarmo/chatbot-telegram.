# 🌤️ Chatbot Telegram - Consulta de Temperatura (N8N + OpenWeather)

## 📌 Descrição do Projeto

Este projeto implementa um chatbot no Telegram utilizando o N8N.  
O bot recebe o nome de uma cidade e retorna a temperatura atual utilizando a API da OpenWeather.

Exemplo de uso:

Usuário envia:
Curitiba,PR

Resposta do bot:
🌤️ A temperatura em Curitiba é de 18°C.


Em caso de erro:

❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).


---

## 🛠 Tecnologias Utilizadas

- N8N
- Telegram Bot API
- OpenWeather API
- Docker (ambiente de execução)

---

## 📂 Arquivos Entregues

- `workflow-chatbot-telegram.json` → Workflow exportado do N8N
- `README.md` → Documentação do projeto

---

# 🚀 Como importar o workflow no N8N

1. Acesse o N8N.
2. Vá em **Workflows**.
3. Clique em **Import from File**.
4. Selecione o arquivo `workflow-chatbot-telegram.json`.
5. Salve o workflow.

---

# 🔐 Configuração das Credenciais

## 1️⃣ Telegram

1. Criar um bot no Telegram via BotFather.
2. Copiar o token gerado.
3. No N8N:
   - Vá em **Credentials**
   - Criar nova credencial do tipo **Telegram API**
   - Inserir o token (`TELEGRAM_BOT_TOKEN`)
   - Salvar

---

## 2️⃣ OpenWeather

1. Criar uma conta em: https://openweathermap.org/
2. Gerar uma API Key.
3. No ambiente Docker (Stack do N8N), adicionar a variável:
OPENWEATHER_API_KEY=SUA_CHAVE_AQUI


Após alterar a stack, atualizar o container.

---

# ⚙️ Variáveis Esperadas

| Variável | Descrição |
|----------|------------|
| OPENWEATHER_API_KEY | API Key da OpenWeather |
| TELEGRAM_BOT_TOKEN | Token do Bot do Telegram |

---

# ▶️ Como Executar o Chatbot

1. Ativar o workflow no N8N.
2. Enviar uma mensagem para o bot no Telegram.
3. Exemplo de teste:

Curitiba,PR
São Paulo,SP
Gramado,RS


---

# 🔎 Funcionamento do Workflow

1. Telegram Trigger recebe a mensagem.
2. Set node formata a entrada.
3. HTTP Request consulta a OpenWeather.
4. IF valida o status da resposta.
5. Envia a temperatura ou mensagem de erro ao usuário.

---

# 🔒 Segurança

- O arquivo JSON exportado não contém tokens ou chaves sensíveis.
- As credenciais são configuradas separadamente no N8N.
- A API Key da OpenWeather é armazenada como variável de ambiente.

---

# 📌 Observações

- Caso a cidade não seja encontrada, verifique o formato `Cidade,UF`.
- A API da OpenWeather pode levar alguns minutos para ativar a chave recém criada.

