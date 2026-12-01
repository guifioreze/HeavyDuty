# Heavy Duty

A Mike Mentzer HIT workout tracker. Log, track and analyse your Heavy Duty training - built as a single-file PWA. No account, no server, no subscriptions.

**[Open the app →](https://guifioreze.github.io/HeavyDuty/)**

> Cópia pessoal (fork) de [zeroaid/HeavyDuty](https://github.com/zeroaid/HeavyDuty), licença MIT, mantida por [guifioreze](https://github.com/guifioreze/HeavyDuty) na branch `custom`. Todo o crédito pelo app original é do autor, ZeroAid.

---

## What is Heavy Duty?

Heavy Duty is Mike Mentzer's High Intensity Training methodology - brief, brutal, and basic. One working set per exercise, taken to absolute muscular failure, with full recovery between sessions. No junk volume, no guesswork.

This app gives you everything you need to follow the system. Consolidated and Legacy splits with a full exercise library, progressive overload tracking, rest-pause logging, exercise variations, custom workouts, and an in-app guide with form cues and Mentzer quotes for every movement. Log your active recovery sessions with photos and let Claude pull your equipment stats (distance, speed, heart rate, calories) straight from the display. AI-powered training analysis, overload trends and HIT-specific coaching - all running locally in your browser with your own API key.

---

## Features

### Workout Tracking
- **Workout logging** - full Heavy Duty exercise library covering HD I, HD II, HIT Mentzer Way and Consolidated routines, plus custom workouts
- **Exercise variations** - for exercises like Pec Deck / Dumbbell Flyes, pick which variation you actually performed
- **Progressive overload** - see your last performance on every exercise before you lift
- **Rest-pause support** - log RP clusters the way Mentzer prescribed
- **Workout history** - full session log with calendar view and date filtering
- **Exercise guide** - form cues, technique notes and Mentzer quotes for every movement

### Active Recovery
- **Recovery logging** - log light cardio and movement sessions between heavy training days
- **Photo capture** - attach a photo to each session via camera or gallery
- **AI photo analysis** - Claude identifies the activity, heart rate zone, duration and recovery observations
- **Equipment stats** - reads distance, speed, heart rate and calories directly from equipment displays, converting to your preferred unit system on the fly
- **Bulk import** - import multiple sessions at once from your camera roll
- **Duplicate detection** - SHA-256 fingerprinting so the same photo can't be imported twice
- **Re-analyse** - re-run AI analysis on any session or all sessions at once
- **Filtering** - filter by activity type, zone, time of day or month

### AI Insights
- **Training analysis** - Claude-powered deep-dive into your workout history, progressive overload trends and recovery patterns
- **HIT-specific coaching** - analysis framed around Heavy Duty principles, not generic fitness advice
- **Mentzer's Verdict** - modify a built-in workout and Claude analyses your changes through the lens of Heavy Duty principles
- **Athlete profile** - age, training history, goal and lifestyle factors fed into every analysis
- **API key management** - bring your own Anthropic key, stored only in `localStorage`

### Data & Backup
- **JSON backup / restore** - full export including workouts, recovery logs, photos and athlete profile
- **Backup pelo celular** (nesta cópia) - Ajustes → *Salvar backup no Drive* abre o menu de compartilhar com o arquivo; no Android escolha *Salvar no Drive*. Como o Chrome não compartilha `.json`, o arquivo sai como `.txt` (a importação aceita os dois). Se passar 7 dias com treinos novos sem backup, aparece o aviso *Backup* na tela inicial.
- **Google Drive auto-backup** - syncs after every save, surfaces a reconnect prompt when the session expires
- **IndexedDB photo storage** - no localStorage quota limits
- **Auto migration** - existing photos move from localStorage to IndexedDB on first launch

### App
- **Offline-first PWA** - works without a connection once installed
- **Metric / Imperial** - switch between kg and lbs in Settings; weights, AI analysis and recovery stats all convert on the fly
- **Calendar view** - monthly overview of training and recovery sessions
- **Dark theme** - high-contrast UI optimised for gym and outdoor lighting
- **User manual** - in-app help accessible from Settings
- **Reps validation** - can't save a workout with missing reps

---

## Install

### Browser (PWA)
Visit **[guifioreze.github.io/HeavyDuty](https://guifioreze.github.io/HeavyDuty/)** and tap *Add to Home Screen*.

---

## AI Insights setup

The AI tab uses the [Anthropic Claude API](https://console.anthropic.com/). You supply your own key - it's stored in your browser's `localStorage` and only ever sent directly to Anthropic's API.

1. Get an API key at [console.anthropic.com](https://console.anthropic.com/)
2. Open the app → Insights tab → paste your key

> Use uma chave exclusiva para este app e defina um limite de gasto para ela no console da Anthropic. A chave fica no `localStorage` do navegador.

---

## Backup no Google Drive (opcional)

Nesta cópia o backup no Drive vem **desligado**: a constante `GD_CLIENT_ID`, no topo do `<script>` do `index.html`, está vazia. Assim a opção some da interface e o script `accounts.google.com/gsi/client` nunca é carregado. O backup em JSON (Configurações → Export / Import JSON) funciona sem o Drive.

Para ligar com o seu próprio OAuth Client ID:

1. No [Google Cloud Console](https://console.cloud.google.com/), crie um projeto (ou use um existente).
2. **APIs e serviços → Biblioteca**: ative a **Google Drive API**.
3. **APIs e serviços → Tela de consentimento OAuth**: tipo de usuário **Externo**, deixe o app em **modo de teste** e adicione o seu e-mail em **Usuários de teste**. Escopos usados pelo app: `.../auth/drive.file` e `.../auth/userinfo.email`.
4. **APIs e serviços → Credenciais → Criar credenciais → ID do cliente OAuth**, tipo **Aplicativo da Web**. Em **Origens JavaScript autorizadas**, informe `https://<seu-usuario>.github.io` (sem caminho e sem barra no fim). Não é preciso URI de redirecionamento.
5. Copie o ID do cliente (`....apps.googleusercontent.com`) e cole em `const GD_CLIENT_ID='';` no `index.html`. Faça commit na branch `custom` e envie: o deploy do Pages republica o app.

O escopo `drive.file` só dá acesso aos arquivos que o próprio app cria (um único `HeavyDuty-backup.json`). Em modo de teste, só os e-mails cadastrados como testadores conseguem autorizar. O token de acesso dura cerca de 1 hora; quando expira, o app mostra "Reconectar" em Ajustes.

---

## Data & privacy

- All workout and recovery data stored in `localStorage`
- Photos stored in `IndexedDB`
- No server, no account, no analytics
- Export your data any time via Settings → Export JSON Backup
- Optional Google Drive backup - stores one JSON file in your own Drive account (desligado por padrão nesta cópia; veja acima)
- Your Claude API key never leaves your device

---

## Tech stack

| Layer | Detail |
|---|---|
| App | Single-file HTML/CSS/JS (`index.html`) |
| Hosting | GitHub Pages |
| PWA | Service worker (`sw.js`), Web App Manifest |
| AI | Anthropic Claude API - raw `fetch`. Modelos em `MODEL_ANALISE` / `MODEL_FOTO` (padrão `claude-opus-4-8`), trocáveis em Ajustes → Análise com IA |
| Storage | `localStorage` + `IndexedDB` (photos) |
| Build | GitHub Actions (deploy do GitHub Pages) |

---

## Changelog

O histórico de versões do app original está no [README do upstream](https://github.com/zeroaid/HeavyDuty#changelog).

---

## Como atualizar

Branches: `main` espelha o original (`zeroaid/HeavyDuty`); `custom` tem as mudanças desta cópia e é a que publica no GitHub Pages. O remote `upstream` aponta para o original e está com push desativado.

1. Buscar as novidades:
   ```powershell
   git fetch upstream
   ```
2. Revisar o que mudou **antes** de juntar:
   ```powershell
   git log --oneline main..upstream/main
   git diff main upstream/main --stat
   git diff main upstream/main -- index.html sw.js manifest.json .github/
   ```
   Procure em especial:
   - nova saída de rede: `fetch(`, `XMLHttpRequest`, `sendBeacon`, `WebSocket`, `EventSource`, `<script src`, `<iframe`, `<img` ou `url(` apontando para fora, `importScripts`;
   - domínio novo além de `api.anthropic.com` e `googleapis.com` / `accounts.google.com`;
   - mudança no uso de `localStorage` / `IndexedDB` (chaves novas, renomeadas ou apagadas, formato do backup);
   - workflow novo em `.github/workflows/` (o original publica a partir da `main`; aqui só a `custom` pode publicar);
   - um novo `GD_CLIENT_ID` (aqui ele fica vazio no topo do script).

   Um atalho para a primeira checagem:
   ```powershell
   git diff main upstream/main -- index.html | Select-String -Pattern 'fetch\(|XMLHttpRequest|sendBeacon|WebSocket|EventSource|<script|<iframe|https?://|localStorage|indexedDB'
   ```
3. Atualizar a `main` (só avança, sem commits seus) e enviar:
   ```powershell
   git switch main
   git merge --ff-only upstream/main
   git push origin main
   ```
   O push na `main` dispara o workflow do original, mas o deploy falha de propósito: o ambiente `github-pages` deste fork só aceita a branch `custom`. Um "X" vermelho nessa execução é esperado.
4. Levar para a `custom`, resolver conflitos, testar localmente e publicar:
   ```powershell
   git switch custom
   git merge main
   git push origin custom
   ```
   O que esperar dos conflitos:
   - **`index.html`**: o código é minificado em linhas muito longas e a tradução mexeu em mais de 600 pontos. Qualquer mudança do original numa dessas linhas vira conflito da linha inteira. Se forem muitos, é mais seguro partir do `index.html` novo do original e reaplicar as mudanças desta cópia (Drive desligado, escape de HTML, modelos, datas, tradução e `EX_PT`) do que resolver linha a linha.
   - **Arquivos apagados aqui** (`twa-app/`, `twa-manifest.json`, `.well-known/assetlinks.json`, `twa.yml`, `check-youtube-links.yml`, `.claude/settings.json`): se o original mexer neles, o Git acusa conflito "modificado lá, apagado aqui". Mantenha a remoção (`git rm <arquivo>`). Em especial, não deixe voltar o `.claude/settings.json`: ele tinha um hook que fazia commit e push automáticos na `main`.
   - **`sw.js`**: troque o nome do cache para um valor novo (por exemplo `heavy-duty-gf-v2`) para os aparelhos baixarem a versão nova.
   - **Textos novos** do original chegam em inglês: traduza-os. Nomes de exercícios novos precisam entrar em `EX_PT` (topo do script); o nome em inglês continua sendo a chave gravada.

> Não use o botão **Sync fork** do GitHub com a `custom` aberta para merge automático sem revisar: ele pula o passo 2.

---

## Contributing

Issues and PRs are welcome. A few things to know:

- The whole app is `index.html` - one file, intentionally
- No build step, no bundler, no dependencies
- CSS design tokens live in `:root` at the top of `<style>`
- Workout types and exercises are in the JS constants near the top of `<script>`
- Bump the service worker cache version in `sw.js` if you change any static assets

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

---

## License

MIT - see [LICENSE](LICENSE).

---

## Disclaimer

This app has no affiliation with [mikementzer.org](https://mikementzer.org) or Mike Mentzer's estate. Built independently to help followers of the Heavy Duty / HIT methodology track their progress.

If the estate wishes to get in contact: **zeroaid@gmail.com**

---

## Acknowledgements

Inspired by the work and philosophy of **Mike Mentzer** (1951–2001), whose *Heavy Duty* system proved that intensity, not volume, is the stimulus for growth.

> *"The only way to achieve the goal you desire is to take the exact steps necessary to get there."*
> - Mike Mentzer
