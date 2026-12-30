# Black Carbon Chat, versão 2

**Situação:** código-fonte não compilado nem testado, sem APK e sem motor de IA.

## O que o código traz
- Cabeçalho com menu, título, modelo e nova conversa.
- Menu lateral com pesquisa local expansível, renomear e excluir (com confirmação).
- Histórico e as preferências de aparência salvos no aparelho (`SharedPreferences`, JSON).
- Sugestões que preenchem o campo, envio que vira "parar", resposta parcial preservada.
- Copiar, editar (leva o texto ao campo, sem apagar a original), compartilhar e refazer.
- Blocos de código. Não há Markdown completo.

## Arquivos
`App.kt` (telas, histórico), `Components.kt` (busca e campo), `Design.kt` (materiais), `Studio.kt` (aparência), `Extras.kt` (anexos e ditado), `MainActivity.kt` (conecte o motor aqui).

## Como gerar o APK
1. Instale o Android Studio e extraia o ZIP.
2. **Open** na pasta extraída e aguarde a sincronização. Se pedir a versão do Gradle, use 8.9.
3. **Build > Build APK(s)**. Se der erro, envie a mensagem completa.

No app original: faça uma cópia, leve os arquivos de interface e ligue-os ao motor, ao histórico e à navegação que já existem.

## Falta
Motor local, importar e carregar modelos, projetos, envio de anexos ao motor, voz em tempo real, avaliação de resposta, Markdown completo, agrupamento por data, perfis de desempenho completos, exportação, logotipo e os 18 testes de aceitação.
