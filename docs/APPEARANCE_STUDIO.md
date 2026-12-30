# Estúdio de aparência

Fica em **Configurações**. As mudanças valem na hora e ficam salvas no aparelho.

- **Cinco perfis:** Carbon Stealth, Smoked Glass, Chrome Accent, Titanium Studio e Stainless Precision.
- **Controles:** carbono, opacidade do vidro, brilho das bordas, resposta tátil, modo foco e modo econômico.
- **Restaurar padrão:** volta ao Carbon Stealth.

## Como foi feito
`Studio.kt` guarda perfis e preferências. `Design.kt` desenha os materiais com gradientes e linhas: a trama usa linhas cruzadas e o metal escovado usa riscos horizontais. São simulações simples, não texturas fotorrealistas nem blur real.

## Como testar
Abra o projeto no Android Studio (veja `COMO_FOI_FEITO.md`), troque cada perfil, mova os controles, feche e reabra o app.

## Estado
Não compilado nem testado em aparelho.
