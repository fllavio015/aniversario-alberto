# Convite – Aniversário do Alberto 🦖

Site: https://fllavio015.github.io/aniversario-alberto/

## Passo 1 – Planilha que recebe as confirmações (5 min)

1. Acesse https://sheets.new e dê o nome **Convite Alberto – Confirmações**.
2. Menu **Extensões → Apps Script**.
3. Apague o conteúdo e cole todo o arquivo `apps-script/Code.gs`. Salve (💾).
4. No seletor de funções, escolha **configurar** e clique **Executar**. Autorize com sua conta Google
   (em "Google não verificou este app", clique *Avançado → Acessar (não seguro)* — o app é seu).
5. Clique **Implantar → Nova implantação** → engrenagem → **App da Web**:
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
6. Clique **Implantar** e copie a **URL do app da Web** (termina em `/exec`).
7. Abra `config.js` e cole a URL em `SCRIPT_URL: "https://script.google.com/.../exec"`.

As respostas aparecem na aba **Confirmações** e o total de convidados na aba **Resumo**.

> Registro único: cada número de WhatsApp só confirma uma vez (verificado na planilha).
> Para liberar alguém a confirmar de novo, apague a linha dessa pessoa na planilha.

## Passo 2 – Publicar no GitHub Pages

1. Em https://github.com/new crie o repositório **aniversario-alberto** (público, sem README).
2. Envie os arquivos desta pasta (exceto `_work`) — pelo botão *uploading an existing file*
   ou com git (`git push`).
3. No repositório: **Settings → Pages → Branch: main / (root) → Save**.
4. Em 1–2 minutos o convite estará em https://fllavio015.github.io/aniversario-alberto/

Se usar outro nome de repositório, troque o endereço em `index.html` (og:image) e `assets/evento.ics`.
