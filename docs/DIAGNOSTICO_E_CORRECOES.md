# Diagnóstico Completo e Correções — Black Carbon v1.0.4

**Autor:** Vitor Emanuel (`mstervpe`)  
**Site oficial:** https://noktra-ai.vercel.app  
**Repositório GitHub:** https://github.com/vitoremanuelpedroso026-a11y/black-carbon

---

## 1. Por que o app estava em inglês?
O app foi baseado no código original em inglês e não tinha camada de tradução (`i18n`).  
**Correção aplicada:**
- Criado [`src/i18n/index.ts`](../src/i18n/index.ts) com suporte a **PT-BR** (padrão) e **EN**.
- Adicionado **botão de troca rápida de idioma (`PT` / `EN`)** no cabeçalho da tela principal (`HomeScreen`) e seletor **Idioma (`PT-BR` / `EN`)** em `SettingsScreen`.
- Conectado ao `usePersonalizationStore` (persistido no aparelho).

---

## 2. Por que a IA local não funcionava?
Ao testar ao vivo no **Infinix HOT 60 Pro+ (`Infinix X6886`, Android 16)** via `adb`:
- O aparelho estava com **`2,16 GB` de RAM livre** no momento do boot.
- Os modelos exibidos na tela inicial eram **`Gemma 4 E2B` (`2,41 GB`)** e **`Gemma 4 E4B` (`3,41 GB`)** — ambos maiores que a RAM disponível.
- Além disso, nenhum modelo `.gguf`/`.litertlm` estava baixado ainda no aparelho.

**Correção aplicada:**
- Adicionado aviso claro e honesto na tela inicial (`HomeScreen`) explicando o limite de RAM e orientando a usar um modelo leve ou uma API grátis (`OpenRouter` / `Groq`).

---

## 3. Onde estão os modelos de servidores gratuitos?
Os presets de **OpenRouter (Modelos Grátis)** e **Groq (Free Tier)** já existem em `src/stores/remoteServerStore.ts` e a lista curada (`:free`) está em `src/constants/freeModels.ts`.  
No log ao vivo do Infinix, vimos:
- `Registered provider: default-openrouter-free` (`hasApiKey: false`)
- `Registered provider: default-groq-free` (`hasApiKey: false`)
- `Discovered models: 0` (porque sem chave de API cadastrada os provedores não retornam a lista autenticada).

**Como usar:**
1. Na tela inicial, toque em **Servidores Grátis / API**.
2. Toque em **Edit** no **OpenRouter (Modelos Grátis)** ou **Groq (Free Tier)**.
3. Cole sua chave gratuita (`sk-or-v1-...` ou `gsk_...`), toque em **Test Connection** e use o filtro **Filtrar grátis (`:free`)**.

---

## 4. Por que a Política de Privacidade não aparecia no início?
O arquivo `src/constants/privacyPolicy.ts` ainda estava com `'[PREENCHER]'` nas 10 seções. Por segurança, o `SetupScreen` exibia *"Política de privacidade em preparação."* e desabilitava o aceite.

**Correção aplicada:**
- Preenchidas todas as **10 seções reais** da Política de Privacidade em **PT-BR (`PRIVACY_POLICY`)** e **EN (`PRIVACY_POLICY_EN`)**, citando `Vitor Emanuel (mstervpe)`, `https://noktra-ai.vercel.app` e `https://github.com/vitoremanuelpedroso026-a11y/black-carbon`.
- O `SetupScreen` agora mostra a política completa no idioma selecionado e libera o botão de **Li e aceito**.

---

## 5. Por que Settings e About mostravam links de terceiros?
Os arquivos herdados do projeto original ainda apontavam para:
- `https://github.com/off-grid-ai/mobile`
- `https://wednesday.is`
- `https://x.com/alichherawalla`
- Convite do Slack antigo
- `https://getoffgridai.co/desktop`
- `support@offgridmobileai.co`

**Correção aplicada (todos substituídos pelos seus links oficiais):**
- `src/constants/index.ts` → `https://noktra-ai.vercel.app`
- `src/utils/sharePrompt.ts` → `https://github.com/vitoremanuelpedroso026-a11y/black-carbon` e `https://noktra-ai.vercel.app`
- `src/components/MadeWithLove.tsx` → `Criado por Vitor Emanuel (mstervpe)` (`noktra-ai.vercel.app`)
- `src/screens/HomeScreen/components/DesktopPromoCard.tsx` → `Black Carbon Web` (`noktra-ai.vercel.app`)
- `src/screens/SettingsScreen.tsx` → seção **Black Carbon — mstervpe** com **Site oficial**, **Repositório no GitHub** e **Feedback via GitHub Issues**
- `src/screens/AboutScreen.tsx` → **Site oficial**, **GitHub** e crédito **Vitor Emanuel (mstervpe)**

---

## 6. De onde vêm "Off Grid AI Pro" e "Off Grid AI Desktop"?
O código base deste projeto foi derivado do repositório open-source **Off Grid AI (`off-grid-ai/mobile`)**:
- **`Off Grid AI Pro`** (agora renomeado para **`Black Carbon Pro`**, mantendo a tela de upgrade/pagamento intacta para uso futuro): é a camada paga/opcional do projeto original que, quando ativada via chave de licença, desbloqueia recursos do submódulo privado `pro/` (como modo de voz avançado e integrações MCP).
- **`Off Grid AI Desktop`**: era o aplicativo complementar para macOS anunciado pelos criadores originais da base (`getoffgridai.co/desktop`). Os links no app agora apontam para o seu site oficial (`https://noktra-ai.vercel.app`).

---

## 7. Monitor de Memória RAM
Adicionada em **Configurações → Aparelho e Memória RAM** (`DeviceInfoScreen.tsx`):
- Mostra em tempo real: **RAM Total**, **RAM Livre agora**, **Uso deste app (Black Carbon)** e **Sistema e outros apps**.
- Lista o que está carregado dentro do app: **Modelo de texto ativo**, **Modelo de imagem ativo**, **Modelo de voz (Whisper)**, **Memória local** e **Telemetria**.
- Botão **Atualizar leitura de RAM** e dica automática quando a RAM livre está baixa.
