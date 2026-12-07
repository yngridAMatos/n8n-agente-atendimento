# Agente de Atendimento ao Cliente 24/7 com n8n

Agente de atendimento que responde dúvidas frequentes de clientes pelo **Telegram**, usando uma base de perguntas e respostas no **Google Sheets** e a IA do **Google Gemini**. Quando a IA não encontra a resposta na base, o agente **encaminha a pergunta para um atendente humano** e registra tudo em uma planilha de log.

![Diagrama do fluxo](docs/diagrama.png)

## ✨ O que ele faz

- Recebe mensagens dos clientes pelo Telegram, a qualquer hora.
- Consulta a aba **FAQ** do Google Sheets e envia a base como contexto para o Gemini.
- Responde **somente com base na FAQ**, sem inventar informações.
- Se não encontrar a resposta, avisa o cliente e **notifica o atendente** com a pergunta.
- Registra cada atendimento na aba **Log** (data, usuário, pergunta, resposta e origem: `IA` ou `humano`).

> O Log mostra quais perguntas chegam ao atendente. Filtrando a coluna `origem` por `humano`, você descobre o que falta adicionar na FAQ.

## 🎬 Demonstração

<!-- Troque pelos seus arquivos em docs/imagens/ -->
| Pergunta respondida pela IA ||
|---|---|
| ![Conversa com resposta da IA](docs/imagens/03-conversa-ia.png)|

| Workflow no n8n | Planilha (FAQ e Log) |
|---|---|
| ![Workflow no n8n](docs/imagens/01-workflow-n8n.png) | ![Planilha](docs/imagens/04-planilha-log.png) |

## 🧩 Como funciona

1. **Telegram Trigger** recebe a mensagem do cliente.
2. **Google Sheets** lê todas as linhas da aba `FAQ`.
3. **Code (Montar contexto)** junta a FAQ em um texto e guarda a pergunta, o `chat_id` e o nome do usuário.
4. **Gemini** recebe a FAQ e a pergunta e devolve um JSON: `{"encontrada": true/false, "resposta": "..."}`.
5. **Code (Ler JSON)** interpreta a saída da IA. Se o JSON vier inválido, o caso vai para o atendente em vez de quebrar o fluxo.
6. **If** decide o caminho:
   - `encontrada = true`: responde ao cliente e registra no Log com `origem = IA`.
   - `encontrada = false`: avisa o cliente, notifica o atendente e registra no Log com `origem = humano`.

Em vez de procurar a pergunta exata na planilha (o que falha quando o cliente escreve de outro jeito), a FAQ inteira vai como contexto para o modelo. Isso funciona bem para bases de até algumas centenas de linhas. Para bases maiores, o ideal é usar busca semântica (veja [Próximos passos](#-próximos-passos)).

## 🛠️ Ferramentas

| Ferramenta | Uso |
|---|---|
| [n8n](https://n8n.io) | Orquestração do fluxo |
| Telegram Bot API | Canal de entrada e saída |
| Google Sheets | Base de FAQ e log |
| Google Gemini API | Geração das respostas |

## 📁 Estrutura do repositório

```
├── README.md
├── workflow/
│   └── agente_de_atendimento.json    # workflow para importar no n8n
├── planilha/
│   └── modelo_atendimento.xlsx       # modelo com as abas FAQ e Log
└── docs/
    ├── diagrama.png
    ├── diagrama.svg
    └── imagens/                      # prints do projeto
```

## ✅ Pré-requisitos

- n8n instalado (Cloud ou local). Este projeto foi testado com o n8n **local**, iniciado pelo terminal.
- Conta no Telegram.
- Conta Google (Sheets).
- Chave da API do Gemini (a [Google AI Studio](https://aistudio.google.com) oferece plano gratuito com limites).
- **Se estiver rodando o n8n localmente:** uma URL HTTPS pública apontando para ele, porque o Telegram não aceita webhook em `localhost`. Veja [Rodando localmente](#-rodando-localmente).

## 🚀 Como instalar

### 1. Crie a planilha

1. Importe `planilha/modelo_atendimento.xlsx` no Google Sheets (*Arquivo → Importar → Upload*).
2. Confirme que as abas se chamam exatamente **`FAQ`** e **`Log`**, e que os cabeçalhos não foram alterados.
3. Edite a aba `FAQ` com as perguntas e respostas do seu negócio.
4. Copie o **ID da planilha** (o trecho da URL entre `/d/` e `/edit`).

### 2. Crie o bot do Telegram

1. No Telegram, converse com o **@BotFather** e envie `/newbot`.
2. Escolha o nome e o username e copie o **token**.
3. Abra seu bot e envie `/start`, para ele conseguir te enviar mensagens.

### 3. Importe o workflow

1. No n8n, crie um workflow novo e use **⋯ → Import from File**, escolhendo `workflow/agente_de_atendimento.json`.
2. Crie as credenciais e associe aos nodes:
   - **Telegram API**: cole o token do bot.
   - **Google Sheets OAuth2**: veja [Credencial do Google](#-credencial-do-google-sheets-n8n-local).
   - **Google Gemini (PaLM) API**: cole a chave da API do Gemini.
3. Nos **3 nodes do Google Sheets**, substitua `SEU_ID_DA_PLANILHA` pelo ID da sua planilha.
4. No node **`escalar para humano: atendente`**, substitua `SEU_CHAT_ID` pelo `chat_id` do atendente.
   Para descobrir o seu: rode o **Telegram Trigger** em modo de teste, mande uma mensagem ao bot e olhe o campo `message.chat.id` na saída.

### 4. Teste e ative

1. Clique em **Execute workflow** e mande ao bot:
   - uma pergunta que está na FAQ;
   - uma reformulada (ex.: "quanto tempo demora pra chegar?");
   - uma fora do assunto, que deve cair no ramo do atendente.
2. Confira as linhas na aba `Log`.
3. Ative o workflow no toggle **Active** / **Publish**.

## 🏠 Rodando localmente

O Telegram só envia mensagens para URLs **HTTPS** públicas. Com o n8n local, você precisa de um túnel.

**Opção A: túnel nativo do n8n (para testes)**
```bash
n8n start --tunnel
```

**Opção B: Cloudflare Tunnel (testado no Windows)**
```powershell
# Terminal 1
cloudflared tunnel --url http://localhost:5678

# Terminal 2 (troque pela URL gerada, mantendo a barra no final)
$env:WEBHOOK_URL="https://SEU-TUNEL.trycloudflare.com/"
n8n start
```

Observações:
- A URL do `trycloudflare.com` **muda a cada reinício**. Ao trocar, reinicie o n8n com a nova `WEBHOOK_URL` e **desative e reative** o workflow para o Telegram registrar o novo webhook.
- O computador, o túnel e o n8n precisam ficar ligados para o bot responder. Para uso 24/7 de verdade, use o n8n Cloud ou hospede em um servidor (Docker em uma VPS).

## 🔑 Credencial do Google Sheets (n8n local)

No n8n local, é preciso criar o próprio acesso OAuth:

1. No [Google Cloud Console](https://console.cloud.google.com), crie um projeto e ative as APIs **Google Sheets** e **Google Drive**.
2. Configure a **tela de consentimento OAuth** como *Externo* e adicione o seu e-mail em **Usuários de teste**.
3. Crie um **ID do cliente OAuth** do tipo *Aplicativo da Web*, adicionando em *URIs de redirecionamento autorizados* a **OAuth Redirect URL** que o n8n mostra ao criar a credencial.
4. Cole o **Client ID** e o **Client Secret** no n8n e clique em **Sign in with Google**.

## 🔒 Segurança e privacidade

- **Nunca publique** o token do Telegram, a chave do Gemini nem o Client Secret do Google. O arquivo do workflow não contém esses dados, mas confira antes de subir qualquer alteração.
- O `workflow/agente_de_atendimento.json` usa os marcadores `SEU_ID_DA_PLANILHA` e `SEU_CHAT_ID`. Não os substitua por valores reais antes de commitar.
- A aba `Log` guarda o `chat_id`, o nome e as mensagens dos clientes. Em um uso real, trate esses dados conforme a **LGPD** (informe o cliente, limite o acesso à planilha e defina por quanto tempo guardar).
- A IA responde apenas com base na FAQ, mas revise as respostas cadastradas, pois elas são o que o cliente vai receber.

## ⚠️ Limitações

- Envia a FAQ inteira a cada pergunta: o custo e o tamanho do prompt crescem com a base.
- Não tem memória de conversa: cada mensagem é tratada isoladamente.
- O plano gratuito do Gemini tem limite de requisições. Em caso de erro da IA, o fluxo pode encaminhar a pergunta ao atendente.
- O modelo do Gemini usado no workflow pode ser descontinuado com o tempo. Se isso acontecer, escolha outro modelo da família Flash no node **Message a model**.

## 🔭 Próximos passos

- [ ] Memória de conversa com o node **AI Agent** (sessão por `chat_id`).
- [ ] Busca semântica com vector store (Supabase, Pinecone ou Qdrant) para FAQs grandes.
- [ ] Canal **WhatsApp Business** no lugar do Telegram (o miolo do fluxo permanece igual).
- [ ] Canal de e-mail com o trigger do Gmail.
- [ ] Resposta do atendente voltando para o cliente pelo próprio bot.
- [ ] Alerta de erro com um **Error Workflow**.

## 👩‍💻 Autora

**Ingridy Abrantes de Matos**
[GitHub](https://github.com/yngridAMatos) · [LinkedIn](https://linkedin.com/in/ingridymatos)
