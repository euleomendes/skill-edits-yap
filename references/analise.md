# Análise das referências (medida em 17/12/2026)

Origem: pasta `~/Desktop/TUDO COM CLAUDE E GPT/CONEXÃO COM EDITS`. Todos 720×1280 (9:16).

| Vídeo | Duração | fps | Cortes (cena > 0,08) | Plano mediano | Palavras/min | Pausas > 0,35 s | Loudness |
|---|---|---|---|---|---|---|---|
| thalassacoutinho_DfCtvaMRSrM (PT) | 71 s | 30 | 50 | 1,1 s | 285 | 2 | -17,6 LUFS, LRA 5,8 |
| pedro.tor4_DfbIhJINGVP (PT) | 102 s | 24 | 68 | 1,5 s | 288 | 0 | -17,5 LUFS, LRA 4,4 |
| stella.soragi_Dg26g8lRGfK (PT) | 88 s | 30 | 18 | 4,7 s | 178 | 6 | -18,9 LUFS, LRA 4,3 |
| itskateyraedixon_DgWvoQYJmDU (EN) | 132 s | 30 | 25 | 3,8 s | 239 | 8 | -17,1 LUFS, LRA 4,1 |
| itskateyraedixon_Dg61lo1Tqqo (EN) | 161 s | 30 | 18 | 7,6 s | 210 | 5 | -17,1 LUFS, LRA 1,7 |

Em todos a primeira palavra começa em 0,00 s. Nenhum tem trecho abaixo de -45 dB por mais de 0,3 s (pausas totalmente cortadas). Nenhuma música de fundo detectada nos espectrogramas.

## Hooks (fala → texto na tela)
- **Thalassa**: "Como eu fiz 40.885 reais em 18 dias com produto de 47" → serif amarela "R$ 40.885" + branca "em 18 dias" + manuscrita "com um" + "produto de **R$ 47**" (entra em ~5 s com "ding").
- **Pedro**: abre com PiP/clipe de outra criadora + "Dezenas de pessoas fazendo esse vídeo" (serif branca), corta para ele em ~1,9 s: "Hoje eu te ensino" (serif) + "a editar usando o Claude" (Kalam itálico).
- **Stella**: "22 mil reais de prejuízo" (serif grande, 2 linhas) + Kalam digitando "1 pix gerado que nunca foi pago".
- **Kateyrae 1**: manuscrita fina digitando "i refuse to spend" + sans bold "my life editing".
- **Kateyrae 2**: manuscrita "what i did differently" + serif/sans "to make $46,000 in 10 days".

Padrão: número/resultado + prazo ou contraste; duas camadas tipográficas; revelação sincronizada com a fala.

## Títulos de seção observados
Pedro: "A IA edita por você" · "Esse vídeo aqui / 100% editado por ela 🤯" · "Corri pra te mostrar 🏃" · "Até ontem / isso era impossível" · "A legenda 👀 / é o que entrega o formato" · "Fontes da Meta / Filson Soft / Kalam" · "Só no Edits 📱 / o app do Instagram" · "O problema / só existia pra celular" · "Claude = computador 💻" · "✅ Cortar o vídeo" · "❌ Essas legendas / não ficava nada legal" · "Ontem / Edits pra Mac 💻" · "Já com MCP 🔌 / o Claude conversa com outros apps" · "2. Conecte via MCP / Configurações → Automation" · "Ainda não basta ⚠️ / o Claude precisa aprender a editar" · "3. Skill de edição / um manual de como se edita" · "Não tem skill? / assiste esse vídeo aqui" · "Conectei e pedi 💬" · "Frame a frame 🔍 / do criador que você gosta" · "Comente agência 💬 / te chamo no direct".

Stella: "Nesse dia eu 😭😭😭" · "Agosto de 2023" · "✅ Sabia lançar / ✅ Tinha feito +R$5M" · "✅ Tinha minha própria audiência" · "Mais complicado 💣" · "Eu achava que ia ser o mais lucrativo 💸" · "E os 22 mil reais de anúncio eu paguei sozinha" · "😩 Dor de barriga antes de cada live" · "🥵 Coração saindo pela boca" · "😞 Sentimento de derrota" · "Tem gente que ARRASA em live… / …e esse não é meu caso 🫠" · "Não é 😮‍💨".

Thalassa: "R$ 12.262, / vieram do que ela colocou a mais no carrinho" · "❌💰😫" (emoji soltos) · "R$47 + R$37 = R$ 84" (manuscrita, resultado em amarelo) · "✨💰🤝 chega nos seus / R$ 10.000" · "Qual dos 3 / vende mais?" · "R$ 37" · "234 vendas / e contando" · "próximo vídeo / te conto o que eu fiz pra ter esse resultado".

Kateyrae: "sitting on so much / potential" · "more content / same hours" · "the signature / edit studio" · "opened the doors / and hoped" · "maybe digital products / weren't for me" · "product two / validated first".

## Elementos
- Prints de prova flutuando no topo (Thalassa: páginas do produto, checkout com order bump, perfil do Instagram, quiz do produto em sequência rápida, 0,5–1 s cada).
- Stickers recortados de produtos entrando um a um (Thalassa, ~20 s).
- PiP no canto superior (Pedro: vídeo da Stella; Pedro: "assiste esse vídeo aqui").
- Tela dividida: Pedro em cima, gravação de tela do Claude embaixo (~40 %), durante os passos do tutorial.
- Punch-in visível na Thalassa a cada poucos cortes (enquadramento mais fechado no rosto e no microfone).

## Som
- Voz seca, microfone de lapela ou de mesa visível (faz parte da estética).
- Thalassa, 4,7–5,5 s: sininho de dois tons (2,7 kHz + 6,2 kHz) quando aparece "produto de R$ 47". É o único tipo de SFX claramente identificado; o estilo é econômico em efeitos.

## Formato do `timeline.json` (roteiro de tela)
```json
{
  "fonte": "bruto.mp4",
  "modo": "rapido",
  "familia": "editorial",
  "cortes": [{"in": 0.42, "out": 3.10, "zoom": 1.0}, {"in": 3.30, "out": 4.85, "zoom": 1.18}],
  "titulos": [
    {"t": 0.0, "fim": 4.0, "linhas": [
      {"texto": "R$ 40.885", "estilo": "serif-grande", "cor": "#F5C542", "revelar": "digitar"},
      {"texto": "em 18 dias", "estilo": "serif-media"},
      {"texto": "com um", "estilo": "manuscrita"}
    ]},
    {"t": 4.0, "fim": 9.5, "linhas": [{"texto": "❌ Essas legendas", "estilo": "bold-italico"}, {"texto": "não ficava nada legal", "estilo": "manuscrita", "revelar": "digitar"}]}
  ],
  "prints": [{"arquivo": "print-vendas.png", "t": 12.3, "fim": 14.0}],
  "sfx": [{"tipo": "impacto-grave", "t": 0.0}, {"tipo": "caixa-registradora", "t": 4.7}, {"tipo": "whoosh", "t": 7.85}, {"tipo": "clique", "t": 9.2}],
  "cta": {"t": 68.0, "linhas": ["Comente AGÊNCIA 💬", "te chamo no direct"]}
}
```
Tempos em segundos do vídeo **já cortado**.

## Ajuste do usuário (17/12/2026)
Depois do primeiro vídeo editado (multa do TikTok), o usuário pediu **mais efeitos sonoros e nada "de desenho"/artificial: sons reais**. O padrão da skill passou de "ding raro" para o mapa de sons reais em SKILL.md (impacto grave no hook, caixa registradora no dinheiro, whoosh nas trocas de título, clique nos itens de lista, deslizar, relógio, impacto abafado, notificação no CTA). Se o Edits não tiver o som real, pode buscar em acervo público de licença livre.
