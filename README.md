> [!WARNING]
> **A instalação abaixo não funciona mais para skills novas.** Desde 08/12/2026,
> a Amazon [não permite criar skills Alexa-hosted](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/alexa-hosted-skills-create.html).
> Quem já tem uma precisa migrá-la até março de 2027 para mantê-la.
>
> Estou preparando um novo guia com AWS Lambda própria, pensado para iniciantes.
> Acompanhe na [issue #2](https://github.com/Bravodin/claude-skill-alexa/issues/2).
> Enquanto isso, o [fork em espanhol](https://github.com/bourbouze12/alexa-con-claude)
> já traz esse passo a passo.

# Assistente Chat — Alexa + Claude

Skill Alexa (pt-BR) que envia o que você fala para o [Claude](https://www.anthropic.com/claude) e lê a resposta em voz alta.

```
Alexa, pergunte ao assistente chat o que é um buraco negro
Alexa, pergunte ao assistente chat (abre a skill e espera a pergunta)
```

Cada pergunta é respondida e a skill fecha em seguida, como os comandos nativos da Alexa ("ligar a TV", "tocar no Spotify").

## Adaptações da comunidade

Este projeto já recebeu sua primeira adaptação da comunidade! 🎉

Um agradecimento especial a [@bourbouze12](https://github.com/bourbouze12), do Chile, por criar um fork com versões em inglês e espanhol e uma experiência de instalação mais simples para quem não é desenvolvedor — incluindo releases prontas para baixar.

A adaptação é mantida no repositório independente abaixo. O projeto original continua aqui, em português:

- 🌎 [Community fork — Alexa con Claude](https://github.com/bourbouze12/alexa-con-claude)
- 🇧🇷 [Projeto original — Assistente Chat](https://github.com/Bravodin/claude-skill-alexa)

É muito legal ver uma ideia ganhar novos caminhos e chegar a mais pessoas. Obrigado pela iniciativa e por dar crédito ao projeto original!

## Arquitetura

![Arquitetura da skill Assistente Chat](screenshot/arquitetura.png)

Fonte editável: [`screenshot/arquitetura.svg`](screenshot/arquitetura.svg).

## Estrutura

| Caminho | O que é |
|---|---|
| `skill.json` | Manifesto da skill (nome, locale, endpoints do Lambda hospedado) |
| `interactionModels/custom/pt-BR.json` | Modelo de interação: invocação `assistente chat` e o `ChatIntent` |
| `lambda/lambda_function.py` | Código da skill (ASK SDK + Anthropic SDK) |
| `lambda/requirements.txt` | Dependências Python (`ask-sdk-core`, `anthropic`, `boto3`) |
| `lambda/anthropic_key.txt` | **Sua chave do Claude — não vem no repositório** (está no `.gitignore`) |
| `scripts/build-zip.ps1` | Gera `dist/assistente-chat-lambda.zip` para o botão **Import Code** do console |

---

## 1. Criar a skill no console da Alexa

1. Acesse o [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) com a mesma conta Amazon do seu Echo.
2. Clique em **Create Skill**.
3. Preencha:
   - **Skill name:** `Assistente Chat`
   - **Primary locale:** `Portuguese (BR)`
   - **Type of experience:** Other → **Custom**
   - **Hosting services:** **Alexa-hosted (Python)**
   - **Hosting region:** a que preferir (ex.: US East)
4. Em **Templates**, escolha **Start from Scratch** e clique em **Create Skill**. A criação leva cerca de 1 minuto.

## 2. Baixar o código-fonte

Escolha uma das opções:

- **Pelo console:** na aba **Code**, clique em **Download Skill** para baixar um `.zip` com `skill.json`, `interactionModels/` e `lambda/`.
- **Pelo ASK CLI:**
  ```bash
  npm install -g ask-cli
  ask configure
  ask init --hosted-skill-id <ID-da-skill>   # o ID aparece em "Copy Skill ID" na lista de skills
  ```
- **Deste repositório:**
  ```bash
  git clone https://github.com/Bravodin/claude-skill-alexa.git
  ```
  Neste caso, use o código daqui no lugar do template gerado no passo 1.

> **Importante:** o repositório **não traz a chave do Claude**. Depois de clonar, você precisa criar o arquivo `lambda/anthropic_key.txt` com a sua própria chave (passos 3 e 4). Sem ele, a Alexa responde *"A chave da API do Claude não está configurada corretamente."*

## 3. Obter a chave da API do Claude

1. Acesse o [Claude Console](https://console.anthropic.com/) e faça login.
2. Em **Billing**, adicione créditos. A API é paga por uso, separada da assinatura do Claude.ai.
3. Em **API Keys**, clique em **Create Key** e copie a chave (`sk-ant-...`). Ela só é mostrada uma vez.

> Nunca faça commit da chave. O arquivo `lambda/anthropic_key.txt` já está no `.gitignore`.

## 4. Integrar com o Claude (subir o código)

### Modelo de interação
1. No console da Alexa, aba **Build** → **Interaction Model** → **JSON Editor**.
2. Cole o conteúdo de `interactionModels/custom/pt-BR.json`.
3. Clique em **Save** e depois em **Build skill**.

### Código do Lambda — opção A: Import Code (recomendado)

Envia o código direto do seu PC, já com a chave.

1. Crie o arquivo `lambda/anthropic_key.txt` no seu PC e cole **só a chave**, sem aspas e sem espaços.
2. No terminal do VS Code (PowerShell), na pasta do projeto, gere o zip:
   ```powershell
   .\scripts\build-zip.ps1
   ```
   Isso cria `dist/assistente-chat-lambda.zip` com uma pasta `lambda/` na raiz, contendo `lambda_function.py`, `utils.py`, `requirements.txt` e `anthropic_key.txt`. O Import Code exige essa pasta `lambda/` na raiz do zip.
3. No console da Alexa, aba **Code** → **Import Code** → escolha `dist/assistente-chat-lambda.zip`.
4. Confira se os 4 arquivos apareceram dentro da pasta `lambda`.
5. Clique em **Deploy**. O primeiro deploy instala o pacote `anthropic` e leva um pouco mais.

Repita os passos 2 a 5 sempre que alterar o código.

> Se o PowerShell bloquear o script ("execution of scripts is disabled"), rode `powershell -ExecutionPolicy Bypass -File .\scripts\build-zip.ps1`.

### Código do Lambda — opção B: manual pelo editor do console

1. Aba **Code**.
2. Substitua `lambda/lambda_function.py` e `lambda/requirements.txt` pelos deste repositório.
3. Clique com o botão direito na pasta `lambda` → **Create File** → `lambda/anthropic_key.txt`.
4. Cole **só a chave** no arquivo, sem aspas e sem espaços.
5. Clique em **Save** e depois em **Deploy**.

> O **Import Code** envia só o código. O modelo de interação (`pt-BR.json`) continua indo pelo **Build → JSON Editor**, e só precisa ser colado de novo quando você mudar as frases ou o nome de invocação.

> O código também aceita a chave pela variável de ambiente `ANTHROPIC_API_KEY`, mas skills Alexa-hosted não permitem configurar variáveis de ambiente. Por isso usamos o arquivo.

### A chave fica exposta?

Não. O código de uma skill Alexa-hosted fica num repositório **privado** da Amazon.

| Consegue ver o código (e a chave)? | |
|---|---|
| Você, na sua conta de desenvolvedor | Sim |
| Colaboradores que você adicionar à skill no console | Sim |
| Quem usa a skill pelo Echo ou pelo app da Alexa | **Não**, só recebe as respostas |
| Revisores da Amazon na certificação | **Não**, eles testam a skill, não leem o código |

Cuidados:
- A chave não vai para o GitHub: `lambda/anthropic_key.txt` e `dist/` estão no `.gitignore`.
- **Não compartilhe o `dist/assistente-chat-lambda.zip`**, porque ele contém a chave.
- Se a chave vazar, apague-a no Claude Console (**API Keys**) e crie outra.

## 5. Testar

1. Aba **Test** → mude de *Off* para **Development** e o idioma ao lado para **Portuguese (BR)**.
2. Digite ou fale:
   - `pergunte ao assistente chat qual a capital da Austrália`
   - `pergunte ao assistente chat` → depois `me explica como funciona um arco-íris` (responde e fecha)
3. Com a skill em *Development*, ela já funciona em qualquer Echo logado na mesma conta Amazon.

### Como fazer perguntas

A pergunta precisa começar com uma das frases do `ChatIntent`, por exemplo: *me diga, me explica, me conta, quero saber, o que é, qual, quem, quando, onde, como, por que, quanto*. Para aceitar outras formas, acrescente amostras em `interactionModels/custom/pt-BR.json`.

## Configuração

No topo de `lambda/lambda_function.py`:

| Constante | Padrão | Para quê |
|---|---|---|
| `MODEL` | `claude-haiku-5-5` | Modelo usado. Rápido e barato, bom para voz. Veja [Custos](#custos-e-billing) antes de trocar. |
| `CLAUDE_TIMEOUT_SECONDS` | `7.0` | A Alexa espera cerca de 8s pela resposta. |
| `MAX_TURNS` | `6` | Trocas guardadas na sessão antes de recomeçar a conversa. |
| `SYSTEM_PROMPT` | — | Personalidade e estilo das respostas (curtas, sem markdown). |
| `ANSWER_PREFIX` | `"Assistente Chat disse o seguinte: "` | Frase falada antes de cada resposta do Claude, para diferenciar da busca da própria Alexa. Use `""` para desligar. |

## Custos e billing

A skill é paga com os **créditos da API** do [Claude Console](https://console.anthropic.com/), e não com a assinatura do Claude.ai.

| | Assinatura Claude.ai (Pro/Max) | Créditos da API (Console) |
|---|---|---|
| Para que serve | Site, app e Claude Code com login da conta | Chamadas feitas com a chave `sk-ant-...` |
| Usado por esta skill? | **Não** | **Sim** |
| Cobrança | Mensal, fixa | Pré-paga, por token, em dólar |

### Quanto custa cada pergunta

São valores aproximados: o custo varia com o tamanho da resposta e com o histórico da conversa, que é reenviado a cada pergunta.

| Modelo | Preço (entrada / saída por 1M tokens) | Por pergunta | Com ~US$2,70 (≈ R$15) |
|---|---|---|---|
| `claude-haiku-5-5` (padrão) | US$0,10 / US$0,50 | ~US$0,0005 | vários milhares de perguntas |
| `claude-sonnet-5-5` | US$2 / US$10 | ~US$0,007 | ~400 perguntas |
| `claude-opus-5-5` | US$4 / US$20 | ~US$0,01 a 0,02 | ~150 a 250 perguntas |

Modelos maiores também demoram mais e podem estourar o limite de ~8s da Alexa.

### Acompanhar e limitar o gasto

- **Usage** e **Billing** no Console mostram o consumo e o saldo.
- Em **Settings → Limits**, defina um limite de gasto mensal para evitar surpresas.
- Sem créditos, a API retorna erro e a Alexa diz *"Tive um problema ao falar com o Claude."*

## Problemas comuns

| A Alexa diz… | Causa provável |
|---|---|
| "A chave da API do Claude não está configurada corretamente." | `lambda/anthropic_key.txt` está faltando, vazio ou com a chave errada. |
| "O Claude demorou demais para responder." | A resposta passou dos 7s. Faça uma pergunta mais curta. |
| A Alexa diz que não entendeu e o **JSON Input** fica vazio | A requisição nem chegou à skill: confira o idioma do simulador (**Portuguese (BR)**) e se o **Build skill** terminou com o nome de invocação `assistente chat`. |
| "Não entendi…" | A frase não bateu com nenhuma amostra do `ChatIntent`. Comece com "me diga", "o que é" etc. |
| "Tive um problema ao falar com o Claude." | Erro da API (ex.: sem créditos). Veja os logs em **Code → CloudWatch Logs**. |

## Melhorias futuras (TODO)

- **Migrar para AWS Lambda própria e trocar o guia de instalação.** Passos em [Migrar para AWS Lambda própria](#migrar-para-aws-lambda-própria-e-criar-instalação-para-iniciantes).
- **Adicionar uma licença** (arquivo `LICENSE`), para deixar claro como o projeto pode ser usado e adaptado.
- **Enviar por email o resumo da conversa** ("me manda por email o resumo"). Detalhes no `# TODO` em `lambda/lambda_function.py`:
  - ferramenta `enviar_email` para o Claude;
  - envio pelo Gmail com senha de app;
  - histórico guardado no S3 para resumir sessões anteriores.
- **Perguntar o consumo por voz** ("quanto eu gastei"). Detalhes no `# TODO` em `lambda/lambda_function.py`:
  - somar os tokens de cada resposta e guardar o total no S3;
  - novo intent que fala os tokens usados e o custo estimado;
  - conta só o uso da skill. O saldo de créditos não tem API e só aparece no Claude Console.

# Migrar para AWS Lambda própria e criar instalação para iniciantes

## Contexto
Desde 08/12/2026 não dá mais para criar skills Alexa-hosted, então o
passo 1 do README não funciona para novos usuários. Skills existentes
devem ser migradas até março de 2027.

Fonte: https://developer.amazon.com/en-US/docs/alexa/hosted-skills/alexa-hosted-skills-create.html

## 1. Migrar a minha skill (antes de março/2027)
- [ ] Baixar um backup pela aba Code
- [ ] Criar a função Lambda na minha conta AWS
- [ ] Pôr a chave em `ANTHROPIC_API_KEY` (o código já aceita)
- [ ] Adicionar o gatilho da Alexa com verificação do Skill ID
- [ ] Trocar o endpoint em Build > Endpoint pelo ARN da Lambda
- [ ] Testar no console e no Echo

## 2. Instalação para iniciantes
- [ ] Trocar "Alexa-hosted" por "Provision your own" no README
- [ ] Passo a passo sem exigir programação: Anthropic, AWS, skill, Lambda, teste
- [ ] Alerta de gasto zero na AWS e limite de gasto na Anthropic
- [ ] Release com zip pronto, com as bibliotecas e SEM a chave
- [ ] Atualizar "Problemas comuns", "A chave fica exposta?" e a arquitetura

## 3. Extras
- [ ] Corrigir o agradecimento: o fork tem espanhol (EUA, México e
      Espanha), não inglês
- [ ] Avaliar modo de pergunta livre, limite de tempo e testes do fork

Inspirado em https://github.com/bourbouze12/alexa-con-claude, com crédito
a @bourbouze12.
