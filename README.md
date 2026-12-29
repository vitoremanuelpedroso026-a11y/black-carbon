<div align="center">
  <img src="assets/logo.png" alt="Black Carbon Logo" width="110" />
  <h1>Black Carbon</h1>
  <p><strong>IA no celular, com privacidade real, controle de runtime, aprovação de tools e citações RAG.</strong></p>
  <p>
    <a href="https://black-carbon.vercel.app"><strong>🌐 Acessar Site Oficial (Vercel)</strong></a> ·
    <a href="docs/DOCUMENTACAO_COMPLETA.md"><strong>📘 Documentação Completa</strong></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Android-React%20Native%200.83-09090B?style=for-the-badge&logo=react" alt="React Native" />
    <img src="https://img.shields.io/badge/TypeScript-0%20Erros%20(core)-22c55e?style=for-the-badge&logo=typescript" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Testes-57%2F57%20Inovação%20PASS-38bdf8?style=for-the-badge&logo=jest" alt="Jest" />
    <img src="https://img.shields.io/badge/Site-Vercel%20Live-000000?style=for-the-badge&logo=vercel" alt="Vercel" />
  </p>
</div>

<p align="center">
  <img src="assets/feature-graphic.png" alt="Black Carbon Banner" width="100%" />
</p>

> **Nota de transição:** este repositório era anteriormente chamado `chromo-vaz` e foi atualizado e renomeado para **`black-carbon`**.

---

## Prévia Visual & Conceitos (IA)

| Execução Híbrida Inteligente | Privacidade & Runtime | RAG Híbrido & Citações |
| :---: | :---: | :---: |
| ![Hero Android](assets/hero.jpg) | ![Privacidade e Runtime](assets/privacy.jpg) | ![RAG e Citações](assets/rag.jpg) |

🎥 **Vídeo promocional (1280×720 H.264):** disponível em [`assets/black-carbon-demo.mp4`](assets/black-carbon-demo.mp4) e reproduzido direto na página inicial de **[https://black-carbon.vercel.app](https://black-carbon.vercel.app)**.

---

## Funcionalidades Principais

| Recurso | Descrição |
| :--- | :--- |
| **Privacidade & Runtime** | Modos `offline`, `local`, `online` e `hybrid`; modo **Somente grátis** com `allowlist` e `denylist` *(denylist sempre vence)* |
| **Budget Diário Local** | Limites configuráveis por escopo (`local`, `remote`, `online_tool`) para requisições e tokens/dia, com reset manual |
| **Confirmação de Tools Sensíveis** | Modal nativo **Negar / Permitir 1x / Permitir 5 min** com sanitização de argumentos e fallback *fail-closed* sem UI |
| **Citações RAG no Chat** | Cards expansíveis com **fonte**, **parte**, **página**, **intervalo de caracteres** e trecho direto da base de conhecimento |
| **Memória & Perfis Carbon** | Memória local opt-in sincronizada com o `SetupScreen`, escopos `global` e `project`, perfis Carbon e agent specs |
| **Provedores Grátis (`:free`)** | Presets **OpenRouter** e **Groq**, filtro visual `:free`, aviso de chave ausente e curadoria local |
| **Compactação de Contexto** | `contextCompactionService` restaurado e integrado aos helpers P1 (`summarizeMessages`, `buildContextPack`, `injectContextPack`) |

---

## Como o Código Está Estruturado

### Política de Execução & Budget Diário
```ts
// src/stores/privacyStore.ts & src/services/usageBudget.ts
executionMode: 'offline' | 'local' | 'online' | 'hybrid';
freeOnlyMode: boolean; // denylist sempre tem prioridade sobre allowlist
scopes: { local, remote, online_tool }; // requestsPerDay / tokensPerDay (null = ilimitado)
```

### Modal Real de Confirmação de Tool
```ts
// src/stores/toolConfirmationStore.ts + src/components/ToolConfirmationModal.tsx
const decision = await requestToolConfirmation({
  toolName: call.name,
  arguments: call.arguments, // sanitizado antes de exibir
  reason: authorization.reason,
});
// Sem UI montada (testes/headless): fail-closed -> 'deny'
```

### Parser e Cards de Citações RAG
```ts
// src/components/ChatMessage/components/RagCitationsList.tsx
// Extrai: [1] arquivo.pdf (part 1, p.2, chars 0-120): trecho...
const citations = parseRagCitations(message.content);
```

### Mapa de Arquivos-Chave
- `src/screens/PrivacySettingsScreen.tsx` — UI completa de execução, allowlist/denylist, budget, telemetria, memória, perfis e tools sensíveis
- `src/stores/toolConfirmationStore.ts` — fila reativa de aprovação (*fail-closed*)
- `src/components/ToolConfirmationModal.tsx` — modal de confirmação no chat
- `src/components/ChatMessage/components/RagCitationsList.tsx` — cards expansíveis de citações RAG
- `src/components/ChatMessage/index.tsx` — alerta visual `shield-off` para bloqueios + integração RAG
- `src/screens/SetupScreen.tsx` — onboarding e sincronização com `useLocalMemoryStore`
- `src/services/generationPromptAugmentation.ts` — injeção de memória `global` + `project` e perfil Carbon ativo
- `src/constants/freeModels.ts` — presets e curadoria de modelos `:free`
- `src/components/RemoteServerModal/index.tsx` & `src/screens/RemoteServersScreen.tsx` — filtro grátis e aviso de chave ausente
- `src/services/contextCompaction.ts` & `src/services/index.ts` — `contextCompactionService` restaurado + helpers P1

---

## Modelos Grátis Curados (`:free` / Free Tier)

| Modelo | Provedor | ID | Perfil |
| :--- | :--- | :--- | :--- |
| OpenRouter Auto Free | OpenRouter | `openrouter/free` | Roteador automático para modelos `:free` |
| Llama 3.3 70B Instruct | OpenRouter | `meta-llama/llama-3.3-70b-instruct:free` | Uso geral e raciocínio |
| Gemini 2.0 Flash Exp | OpenRouter | `google/gemini-2.0-flash-exp:free` | Chat rápido e resumo |
| DeepSeek R1 (`:free`) | OpenRouter | `deepseek/deepseek-r1:free` | Raciocínio passo a passo |
| Llama 3.3 70B Versatile | Groq | `llama-3.3-70b-versatile` | Baixa latência no free tier |
| Llama 3.1 8B Instant | Groq | `llama-3.1-8b-instant` | Respostas curtas e classificação |

> *Disponibilidade e quotas reais variam de acordo com cada provedor e a conta do usuário.*

---

## Evidências de Testes e Checagens

- **Jest (`__tests__/unit/innovation`):** **12/12 suites (57/57 testes) PASS**
- **Jest (`contextCompaction`, `liteRTCompaction`, `p1Services`):** **3/3 suites (37/37 testes) PASS**
- **ESLint (`src/services/contextCompaction.ts`):** **0 erros, 0 warnings**
- **TypeScript (`tsc --noEmit` fora de `pro/`):** **0 erros**

---

## Build Android (APK Debug)

```powershell
cd android
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-21.0.6.7-hotspot"
$env:ANDROID_HOME = "C:\Users\dejes\AppData\Local\Android\Sdk"
$env:ANDROID_SDK_ROOT = "C:\Users\dejes\AppData\Local\Android\Sdk"
.\gradlew.bat :app:assembleDebug --no-daemon
```

> Saída esperada: `android/app/build/outputs/apk/debug/app-debug.apk`.

---

## Status Atual e Próximos Passos

- [x] Privacidade & Runtime completo (allowlist/denylist, budget diário, telemetria local, tools sensíveis)
- [x] Modal real de confirmação de tools sensíveis + destaque visual de bloqueio no chat
- [x] Citações RAG expansíveis no chat
- [x] Sincronização de Memória/Perfis Carbon + escopo de projeto
- [x] Curadoria/filtro de modelos grátis OpenRouter/Groq
- [x] Restauração de `contextCompactionService` (0 erros TS fora de `pro/`)
- [x] Site publicado na Vercel com vídeo e imagens geradas com IA ([black-carbon.vercel.app](https://black-carbon.vercel.app))
- [x] Documentação técnica completa ([`docs/DOCUMENTACAO_COMPLETA.md`](docs/DOCUMENTACAO_COMPLETA.md))
- [ ] Concluir download do `NDK 27.1.12297006` e gerar APK/AAB (última tentativa sofreu queda de conexão do host)
- [ ] Capturar screenshots reais em aparelho/emulador Android após gerar o APK
- [ ] Submodule privado `pro/` e validação real com chaves OpenRouter/Groq
- [ ] Recursos P2 (Gemini Nano/ML Kit, benchmark real de roteamento, voz E2E offline)
