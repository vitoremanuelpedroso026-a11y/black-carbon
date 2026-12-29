# Black Carbon — Documentação Técnica Completa

> **Aplicativo Android (React Native 0.83.1)** com foco em execução local/híbrida, privacidade por padrão, aprovação explícita de ferramentas sensíveis, citações RAG rastreáveis e suporte a modelos gratuitos (`:free`) via OpenRouter e Groq.

![Black Carbon Feature Graphic](../feature-graphic.png)

---

## 1. Visão Geral

O **Black Carbon** evoluiu a base do app mobile com uma camada completa de **Privacidade, Runtime Control, Segurança de Tools, Memória Local e RAG com citações**, mantendo compatibilidade com o fluxo de chat e geração existentes.

### Principais diferenciais
- **4 modos de execução:** `offline`, `local`, `online` e `hybrid`.
- **Modo Somente grátis (`freeOnlyMode`):** bloqueia rotas pagas ou desconhecidas; `denylist` sempre tem prioridade sobre `allowlist` (LAN privada continua permitida).
- **Budget diário local:** limites configuráveis por escopo (`local`, `remote`, `online_tool`) para requisições e tokens por dia.
- **Confirmação real de tools sensíveis:** modal nativo com **Negar**, **Permitir 1x** e **Permitir 5 min**, com sanitização de argumentos e comportamento *fail-closed* sem UI montada.
- **Citações RAG no chat:** exibição estruturada com **fonte**, **parte**, **página**, **intervalo de caracteres** e trecho expansível.
- **Memória local opt-in & Perfis Carbon:** sincronizada com o `SetupScreen`, com escopo `global` e `project`.
- **Provedores grátis (`:free`):** presets de OpenRouter e Groq, aviso quando falta chave e filtro visual de modelos gratuitos.
- **Compactação de contexto:** `contextCompactionService` restaurado e integrado aos fluxos P1 (`summarizeMessages`, `buildContextPack`, `injectContextPack`).

---

## 2. Artes e Vídeo do Projeto

As imagens geradas com IA e o vídeo promocional estão em `website/assets/`:
- `website/assets/hero.jpg` — Hero Android Carbon & Titanium
- `website/assets/privacy.jpg` — Conceito visual de Privacidade & Runtime
- `website/assets/rag.jpg` — Conceito visual de RAG & Citações
- `website/assets/black-carbon-demo.mp4` — Vídeo promocional 1280×720 H.264 (`faststart`)
- `website/assets/logo.png` — Logo oficial do app

---

## 3. Arquitetura de Arquivos Principais

| Módulo | Arquivo | Responsabilidade |
|---|---|---|
| Privacidade & Runtime UI | `src/screens/PrivacySettingsScreen.tsx` | Modos, free-only, allowlist/denylist, budget diário, telemetria, memória, perfis Carbon e tools sensíveis |
| Store de privacidade | `src/stores/privacyStore.ts` | Persistência AsyncStorage da política de execução e listas |
| Budget diário | `src/services/usageBudget.ts` | Controle local diário por escopo (`local`, `remote`, `online_tool`) |
| Confirmação de tools (store) | `src/stores/toolConfirmationStore.ts` | Fila reativa, sanitização de argumentos e *fail-closed* headless |
| Confirmação de tools (modal) | `src/components/ToolConfirmationModal.tsx` | Modal **Negar / Permitir 1x / Permitir 5 min** |
| Handlers & Tool loop | `src/services/tools/handlers.ts`, `src/services/generationToolLoop.ts` | Autorização, confirmação, rate-limit e telemetria sanitizada |
| Citações RAG UI | `src/components/ChatMessage/components/RagCitationsList.tsx` | Parser `parseRagCitations` e cards expansíveis no chat |
| Chat Message | `src/components/ChatMessage/index.tsx` | Alerta visual (`shield-off`) para bloqueios e renderização de citações |
| Setup & Memória | `src/screens/SetupScreen.tsx`, `src/services/generationPromptAugmentation.ts` | Sincronização de memória e injeção de escopo `global` + `project` |
| Provedores grátis | `src/constants/freeModels.ts`, `src/components/RemoteServerModal/index.tsx`, `src/screens/RemoteServersScreen.tsx` | Presets OpenRouter/Groq, curadoria `:free` e filtro visual |
| Compactação de contexto | `src/services/contextCompaction.ts`, `src/services/index.ts` | `contextCompactionService` + helpers P1 |

---

## 4. Testes e Validação Executados

```powershell
# Suíte de inovação (12/12 suites, 57/57 testes PASS)
npx jest __tests__/unit/innovation --no-coverage --silent

# Compactação de contexto e P1 (3/3 suites, 37/37 testes PASS)
npx jest __tests__/unit/services/contextCompaction.test.ts __tests__/unit/services/liteRTCompaction.test.ts __tests__/unit/innovation/p1Services.test.ts --no-coverage --silent

# TypeScript fora do submodule pro/ (0 erros)
.\node_modules\.bin\tsc.cmd --noEmit
```

---

## 5. Como Gerar o APK Debug (Android)

### Pré-requisitos
- Node.js `>= 20`
- JDK 21 (ex.: `C:\Program Files\Eclipse Adoptium\jdk-21.0.6.7-hotspot`)
- Android SDK com `platforms;android-36`, `build-tools;36.0.0`, `cmake;3.22.1` e **`ndk;27.1.12297006`**
- Pelo menos **10 GB livres** no disco `C:`

### Comandos PowerShell
```powershell
cd android
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-21.0.6.7-hotspot"
$env:ANDROID_HOME = "C:\Users\dejes\AppData\Local\Android\Sdk"
$env:ANDROID_SDK_ROOT = "C:\Users\dejes\AppData\Local\Android\Sdk"
.\gradlew.bat :app:assembleDebug --no-daemon
```

O APK será gerado em:
`android/app/build/outputs/apk/debug/app-debug.apk`

---

## 6. Site (Vercel)

O site estático responsivo está em `website/` com:
- `website/index.html`
- `website/styles.css`
- `website/app.js`
- `website/vercel.json`
- `website/assets/` (imagens IA, vídeo demo e logo)

Para republicar manualmente:
```powershell
cd website
vercel deploy --prod --yes
```

---

## 7. Bloqueios e Pendências Conhecidas

- **APK local:** download do `NDK 27.1.12297006` foi interrompido por queda de conexão do host (`SocketException`); basta reexecutar `.\gradlew.bat :app:assembleDebug --no-daemon` com conexão estável ou instalar o NDK 27 pelo Android Studio SDK Manager.
- **GitHub:** a pasta `v7_design` ainda não possui `.git` inicializado e o CLI `gh` precisa de autenticação para publicar/renomear o repositório remoto.
- **Submodule `pro/`:** ausente neste workspace (ignorado por `jest.config.js` e `tsconfig.json` via stub `@offgrid/pro`).
- **P2 (estudo/contrato):** Gemini Nano/ML Kit, benchmark real de roteamento, voz E2E offline e estudo 40B/10GB.
