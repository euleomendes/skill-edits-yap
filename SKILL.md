---
name: skill-edits-yap
description: Edita um vídeo bruto de "talking head" (pessoa falando pra câmera, com microfone) no estilo Reels de autoridade/infoproduto — hook com número grande no topo, títulos de seção que mudam a cada ideia, legenda discreta de uma palavra por vez, prints de prova flutuando, jump cuts sem nenhuma pausa, voz seca com efeitos sonoros reais (caixa registradora, whoosh, cliques, notificação) e CTA "comente PALAVRA". Estilo aprendido frame a frame de Thalassa Coutinho, Pedro Tor4, Stella Soragi e Kateyrae Dixon. Use quando a pessoa pedir a "skill edits YAP", "edita no YAP", ou pedir pra editar um Reels/TikTok/Short de alguém falando, "edita no estilo da pasta", "no estilo Stella/Thalassa/Pedro", "edita no Edits", "faz a decupagem e legenda", ou mandar um vídeo bruto vertical de fala.
---

# Skill Edits YAP — Reels de autoridade (talking head premium)

Estilo medido em 5 Reels de referência (9 min, todos os frames passaram por detecção de corte; frames a 2 fps e os 3 s iniciais frame a frame). Números exatos e exemplos estão em `references/analise.md`. Leia esse arquivo antes da primeira edição.

## A ideia do estilo em uma frase
A pessoa fala sem parar; **o texto no topo da tela é o roteiro resumido** (o espectador entende o vídeo sem som), a legenda falada é pequena e discreta, e o resto é limpo: luz natural, sem música, só efeitos sonoros reais e discretos marcando cada ideia.

## PADRÃO APROVADO DOS TÍTULOS (vale para toda edição)
O usuário aprovou este estilo como o tipo de **todas** as edições. Se outra seção divergir, vale esta.

1. **Hook curto**: duas linhas, só PT Serif. Linha 1 em **dourado** (#F5C542), máquina de escrever com som de teclado, ~15 letras ("Redes só aos 15?"). Linha 2 branca, menor, com emoji/bandeira ("o novo projeto da França 🇫🇷"). Nada de título longo em 3–4 linhas nem manuscrita no hook: foi recusado como "muita informação".
2. **Títulos em duas camadas**: linha 1 em PT Serif branca com um emoji ("Mas atenção ⚠️"); linha 2 em **Kalam-Bold**, entrando **no instante em que a palavra é dita** ("ainda não está valendo"). Dourada quando é a informação-chave, branca quando é só complemento. Dê segunda linha à maioria dos títulos, não a todos: uns poucos de uma linha dão respiro.
3. **Listas que acumulam**: sempre que a fala enumerar coisas ou comparar regras. Cabeçalho dourado + itens em PT Serif com **emoji colorido ❌ / ✅** (não os sinais ✗ ✓), um a um no ritmo da fala, com clique em cada um. Quatro itens curtos: duas colunas de dois.
4. **Alternância**: nunca vários títulos seguidos todos brancos, de uma linha e iguais. Essa versão foi recusada como pouco estratégica.
5. **Final**: pergunta + *comenta aqui 💬* (dourado, com notificação) e depois "Segue pra mais 📲" + *assunto do perfil* (dourado, digitado).
6. **Som de cada entrada**: whoosh 0,15 s antes da troca de título; clique na segunda linha que entra pronta; teclado na que é digitada (máquina de escrever em ~3 segundas linhas por vídeo).

**Medidas no Edits** (x 0,5; `boxWidth` 1,2; ênfase `liftShadow`):

| Elemento | Tamanho | y |
|---|---|---|
| Hook linha 1 / linha 2 | 39 / 24 | 0,155 / 0,206 |
| Título linha 1 | 34 (14–16 letras), 32 (19), 28–30 (22–24) | 0,155 (0,165 se for linha única) |
| Segunda linha Kalam | 27 (25 se passar de 24 letras) | 0,203 |
| Cabeçalho de lista | 30 | 0,147 |
| Itens, uma coluna (alinhado à esquerda, `boxWidth` 0,8, x 0,52) | 22 | 0,189 / 0,218 |
| Itens, duas colunas (à esquerda; col. 1 x 0,335 `boxWidth` 0,52; col. 2 x 0,765 `boxWidth` 0,46) | 17,5 | 0,19 / 0,219 |
| Legenda (escala 0,85) | 36 | 0,68 |

**Tempo da máquina de escrever / som de teclado**: 15 letras ≈ 0,75 s; 18 ≈ 0,85 s; 20 ≈ 0,95 s; 22 ≈ 1,05 s. Teclado a 0,5 no hook e 0,4 nas segundas linhas.

**Espaço para o texto**: se o cabelo estiver acima de y ≈ 0,22, aproxime e desça o clipe (ex.: escala 1,28 em y 0,64, punch-in 1,42 em y 0,71; y nunca maior que metade da escala, senão aparece borda preta em cima).

## Fluxo de trabalho

1. **Receber o bruto.** Vertical 9:16 (se vier 16:9, recorte central para 1080×1920). Confira duração, fps e áudio com `ffprobe`.
2. **Transcrever com tempo por palavra**: `whisper audio.wav --model medium --language pt --word_timestamps True --output_format json` (o `base` serve para rascunho rápido).
3. **Decupagem** (seção abaixo) → lista de cortes (in/out em segundos).
4. **Roteiro de tela**: a partir da transcrição, escreva o hook, os títulos de seção, os destaques, os prints e o CTA num `timeline.json` (formato em `references/analise.md`). Siga o "PADRÃO APROVADO DOS TÍTULOS". O estilo já está aprovado: aplique direto e resuma os textos na entrega.
5. **Aplicar**:
   - **No Edits (app do Instagram para Mac) via MCP "edits"**, se o conector estiver conectado: use as ferramentas que ele expõe para cortar, adicionar textos, legendas e sons seguindo esta skill. Fontes do Edits: **PT Serif** (`PTSerif-Regular`, títulos e legendas editoriais) + **Kalam** (`Kalam-Bold`, manuscrita), ou Filson Soft no estilo bold social. **Não use Instrument Serif nem Mirtha Display com números**: o "1" delas parece um "l" ("Era só l vídeo"). Playfair usa números antigos (o "1" fica pequeno). No **Kalam o "1" também parece "l"**: escreva o número por extenso na linha manuscrita ("passou uma hora"). Teste sempre a frase com números num `captureFrame` antes de aplicar em tudo. Se o conector não responder, diga isso em uma linha e peça para abrir o Edits e reconectar; não invente ferramentas.
   - **Sem o Edits**: monte com HyperFrames (skills `hyperframes` + `hyperframes-cli`; vídeo de fundo + camadas de texto) ou ffmpeg + legendas ASS. Fontes livres equivalentes: Filson Soft → **Nunito Black Italic**; serif → **Instrument Serif** ou **Playfair Display**; Kalam → **Kalam** (Google Fonts).
6. **Checar**: extraia frames do hook (0–3 s, a cada 3 frames) e um frame no meio de cada título; leia as imagens. Procure texto cortado, texto em cima do rosto, legenda escondida pela mão, título que ficou mais de 8 s parado.
7. **Exportar**: 1080×1920, 30 fps, H.264, AAC 48 kHz, voz em -14 a -16 LUFS (as referências estão em -17; o Instagram normaliza).

## Decupagem (corte)
- **A primeira palavra sai no frame 0.** Nada de "oi gente", respiração ou olhar pro lado antes. Corte a abertura até a primeira palavra útil do hook.
- **Remova toda pausa acima de ~0,3 s** (as referências têm pausa máxima de 0,3–0,7 s; Pedro: zero pausas acima de 0,35 s). Deixe 2–4 frames de respiro em cada ponta do corte para não comer sílaba.
- Tomada repetida: fique com a **última**. Gaguejada, "é…", "né", "tipo": fora.
- **Ritmo**: escolha um dos dois modos (pergunte se não estiver claro; padrão = rápido):
  - **Rápido** (Thalassa/Pedro): plano mediano de 1,1–1,5 s, ~280 palavras/min. Pode acelerar a fala 1,05–1,1× se ela for lenta.
  - **Calmo** (Stella/Kateyrae): planos de 4–8 s, 180–240 palavras/min, pausas curtas mantidas para dar peso.
- **Jump cut com troca de enquadramento**: a cada corte, alterne entre o enquadramento original (100 %) e um punch-in de 110–125 % centrado no rosto. Nunca dois cortes seguidos no mesmo zoom se o fundo não muda. Sem transição: corte seco.

## Hook (0–3 s)
- **Fala**: resultado ou número concreto + contexto que gera curiosidade. Ex.: "Como eu fiz R$ 40.885 em 18 dias com um produto de R$ 47", "22 mil reais de prejuízo", "Dezenas de pessoas fazendo esse vídeo… hoje eu te ensino a editar ele usando o Claude".
- **Tela**: título no **terço superior** (topo do texto a ~5–8 % da altura), centralizado, aparecendo até 0,1 s depois da fala:
  - Linha 1, grande (~7–9 % da altura do quadro): o número ou a frase de impacto, na **serif** (Thalassa/Stella) ou **bold** (Kateyrae/Pedro).
  - Linha 2, menor (~45–55 % da linha 1): o complemento. Sem manuscrita no hook (ver padrão aprovado).
  - **Dinheiro e números de resultado em amarelo-ouro** (#F5C542); o resto em branco.
- **Revelação**: estilo máquina de escrever, letra por letra, sincronizado com a fala (Stella, Kateyrae), ou linha por linha entrando no momento em que a palavra é dita (Thalassa). Duração da revelação: 0,4–1,0 s.
- O título do hook fica na tela durante toda a primeira frase e sai com corte seco quando entra o primeiro título de seção.

## Safe zone do Reels (cuidado, não regra cega)
Medidas em 1080×1920 e em coordenada normalizada do Edits (0–1, origem no topo à esquerda):

| Margem | px | Normalizado | O que cobre |
|---|---|---|---|
| Topo | 250 | y < 0,13 | "Reels" e câmera |
| Baixo | 420 | y > 0,78 | nome do perfil, legenda do post, música |
| Esquerda | 70 | x < 0,065 | borda |
| Direita, parte de cima (até y 0,58) | 55 | x > 0,95 | borda |
| Direita, parte de baixo (y > 0,58) | 193 | x > 0,82 | curtir, comentar, enviar |

- **Títulos**: centro em y ≈ 0,165 (o topo da letra fica em ~0,14); linha 2 em ~0,21; listas em 0,198 / 0,231 / 0,264. Hook: número em 0,17, linha 2 em 0,22, manuscrita em 0,258.
- **Largura**: a linha mais longa tem que caber entre x 0,07 e 0,93. Com PT Serif no Edits, isso dá título de 1 linha em tamanho 32, cabeçalho de lista 26, itens 22, manuscrita 24–26, hook 44 (com `boxWidth` 1,2 para não quebrar linha). Frase com mais de ~24 letras: diminua o tamanho ou encurte o texto ("Desligar a rolagem infinita" → "Sem rolagem infinita").
- **Legendas** abaixo de y 0,70 e longe da faixa direita de baixo.

## Títulos de seção (o coração do estilo)
- **Sempre tem um título no topo.** Cada ideia nova da fala = título novo (2–5 palavras), trocando a cada **3–8 s**. Ele resume, não transcreve: "A IA edita por você", "O problema", "Ainda não basta ⚠️", "Agosto de 2023", "Mais complicado 💣".
- **Duas camadas**: linha 1 curta e forte; linha 2 opcional em **Kalam ou itálico menor**, digitada ao vivo junto com a fala ("…não ficava nada legal", "o app do Instagram").
- **Famílias tipográficas** (não misture mais de duas por vídeo):
  - *Editorial*: serif condensada + manuscrita (Thalassa, Stella, Pedro em partes).
  - *Bold social*: Filson Soft Black Italic branca com sombra suave (Pedro, Stella na parte final).
  - *Minimal clean*: manuscrita fina pequena em cima + sans bold embaixo (Kateyrae).
- **Emoji no fim do título**, um só, quando reforça a emoção: 😭 ⚠️ 💣 🔍 💬 💻 🤯 👀 ✨.
- **Listas**: ✅ / ❌ (emoji colorido) no início de cada linha, linhas **acumulando** uma a uma no ritmo da fala ("✅ Sabia lançar" → "+ ✅ Tinha feito +R$ 5M").
- **Passos numerados** em tutoriais: "1. …", "2. Conecte via MCP", "3. Skill de edição".
- **Contas e comparações** em manuscrita amarela: "R$ 47 + R$ 37 = R$ 84".
- Sombra: drop shadow preta 30–40 %, desfoque 6–10 px, sem contorno nem caixa de fundo.

## Legenda falada
- **Uma palavra por vez**, pequena (≈2,5–3,5 % da altura, ~40–60 px em 1080×1920), branca, **ao lado do rosto** (na altura do queixo, à direita ou à esquerda, onde não houver mão). Não é a legenda grande centralizada: o título faz o trabalho pesado.
  - **No Edits**: legenda gerada com o estilo "Short Hard Cut", fonte trocada para a do vídeo, `setTextPosition` x 0,5 / y 0,64 (no peito, abaixo do queixo) e `setTransform` scale 0,85. Ao lado do rosto só funciona se a palavra mais longa ("recomendações", "determinações") couber antes da margem direita da safe zone; com serif larga, centralize no peito. Troque número por extenso na legenda ("doze" → "12") com `editCaption`.
- Fonte da legenda = a família do vídeo: serif (Pedro, Stella), sans bold (Thalassa) ou manuscrita a ~60 % de opacidade (Kateyrae).
- Números escritos como número ("22.000", "R$ 37", "5.000").

## Elementos visuais
- **Prints de prova** (dashboard de vendas, página do produto, perfil do Instagram, formulário): cartão com canto levemente arredondado e sombra, flutuando **no terço superior** (por cima do título ou trocando com ele), largura de 45–60 % do quadro, entrada com pop (escala 85 %→100 % em 0,15 s). Ficam 1–3 s, só enquanto a fala cita a coisa.
- **Stickers recortados** (PNG sem fundo) de objetos citados, espalhados nas bordas, entrando um a um (Thalassa: produtos da loja).
- **PiP de referência**: vídeo ou print pequeno (≈25 % da largura) no canto superior quando a fala cita outro vídeo/criador.
- **Tela dividida em tutorial**: pessoa em cima (~60 %), gravação de tela embaixo (~40 %) enquanto explica um passo no computador.
- Sem molduras, sem barras, sem transições chamativas, sem B-roll de banco de imagens.

## Cor
**Não mexa na cor nem na iluminação.** Sem filtro, sem camada de ajuste, sem LUT: o vídeo sai com a imagem original da câmera. (O usuário testou uma correção leve — exposição e sombras levantadas, temperatura +5 — e a pele ficou pastel, sem nitidez nem realismo; uma versão com mais contraste também foi recusada.) Só corrija cor se a pessoa pedir explicitamente, e mostre um antes/depois do rosto antes de exportar.

## Som
- **Voz seca**, limpa e alta (referências: -17 a -19 LUFS integrado, variação de 2–6 LU). Aplique: passa-alta a 80 Hz, de-esser leve, compressor suave, `loudnorm` para -15 LUFS.
- **Sem música de fundo** (nenhuma referência tem música detectável). Se a pessoa quiser música: lo-fi ou piano instrumental a -30 dB sob a voz, sem letra.
- **Efeitos sonoros REAIS, nunca de desenho animado.** Use só sons gravados de objetos e interfaces de verdade (caixa registradora, clique de mouse, notificação de celular, relógio, impacto abafado). **Proibido**: "ding mágico", sino, pop de desenho, "boing", buzina, risada, meme sonoro ou qualquer coisa com "(desenho animado)", "(mágico)", "(ficção científica)" ou "(jogos)" no nome. O som deve parecer que aconteceu no ambiente, não colado por cima.
- **Mapa de onde vai cada som** (1 som por ideia, nunca dois ao mesmo tempo):

  | Momento | Som real | Nome no Edits (id) | Volume |
  |---|---|---|---|
  | Primeiro frame do hook | impacto grave | "Impacto (grave)" `1426566535902695` | 0,35 (0,25 se houver digitação) |
  | Número de dinheiro aparece | caixa registradora | "Caixa registradora" `1500116367839672` (ka-ching, 2 s) | 0,40 |
  | Troca de título de seção | whoosh leve, **0,15 s antes** do texto | "Zunido (leve) 8" `2398146380920271` | 0,30 |
  | Cada item de lista ✗/✓ entrando | clique de mouse | "Clique do mouse (único) 8" `1786424675896175` | 0,55 |
  | Fala de rolar/feed/app/tela | deslizar de tela | "Deslizar no menu" `1153520360881827` | 0,35 |
  | Tempo, horas, prazo, "passou 1 hora" | tique-taque | "Temporizador funcionando" `2474131782983352` (3 s) | 0,25 |
  | Notícia séria, justiça, recurso, punição | impacto abafado | "Impacto (abafado) 3" `1352486730136163` | 0,45 |
  | CTA "comenta aqui 💬" | notificação de mensagem | "Notificação (conversa) 2" `1415693766642916` | 0,40 |
  | Print de prova/dashboard entrando | obturador de câmera | "Obturador de câmera (mecânico)" `1213310931041870` | 0,40 |
  | **Hook com animação de máquina de escrever (obrigatório)** | digitação real de teclado, **cortada para durar exatamente o tempo das letras aparecendo** | "Digitação no teclado 2" `1898984544810981` (2 s; corte com `trim` lado direito) | 0,50 |

  **Sincronia do typewriter**: meça quando a primeira e a última letra aparecem (ffmpeg a 10 fps recortando o topo, ou `captureFrame` em 0,1 s de intervalo). No Edits o `typewriter` num título de ~13 caracteres vai de ~0,1 s a ~0,7 s. Coloque o som 0,02 s antes da primeira letra e corte para terminar junto com a última. Com digitação no hook, baixe o impacto grave para 0,25 para não embolar. Todo texto com animação de digitação leva esse som, não só o hook.

  Volumes são ganho linear no Edits (`applyEdits` op `setVolume`, chave `"volume"`), com a voz em ~1,4. Os efeitos ficam abaixo da voz e o integrado final fica em -15 a -16 LUFS.
- **Como buscar no Edits**: `searchSoundEffects` só acha bem com **uma palavra em inglês** ("cash", "click", "whoosh", "impact", "clock", "swipe", "camera shutter", "riser"); buscas em português com várias palavras voltam lixo. Troque um som já colocado com `replaceSoundEffect` em vez de apagar e recolocar.
- **Cuidado com voz escondida**: alguns efeitos têm fala gravada (ex.: "Sessão encerrada (juiz)" diz "This session is adjourned" — **não usar**). Antes de entregar, isole os efeitos (exportação atual menos uma exportação sem efeitos, com inversão de fase no ffmpeg) e passe o whisper: não pode aparecer nenhuma palavra.
- **Se o Edits não tiver o som real**, pegue de acervo aberto/público com licença livre (CC0 ou domínio público, ex.: Freesound com filtro CC0, BBC Sound Effects para uso permitido, Pixabay Sounds). Baixe numa pasta própria, confira a licença, importe com `importMedia`/`addMedia` como áudio. Nunca troque por um som de desenho só porque é o que tem.
- Sem música de fundo, mesmo com mais efeitos: os efeitos substituem a trilha.

## Final (CTA)
Sem outro, sem tela preta, sem logo. O último título é o CTA e o vídeo termina na fala:
- **Palavra-chave**: "Comente AGÊNCIA 💬" + linha 2 "te chamo no direct" (Pedro, Kateyrae: "comment STUDIO").
- **Série**: "próximo vídeo" em manuscrita amarela + "te conto o que eu fiz pra ter esse resultado" (Thalassa).
- Corte o vídeo 0,3–0,5 s depois da última palavra.

## Checklist antes de entregar
- [ ] Primeira palavra no frame 0; título do hook visível até 0,1 s depois.
- [ ] Nenhuma pausa acima de 0,35 s (modo rápido) ou 0,7 s (modo calmo).
- [ ] Sempre há um título no topo; nenhum fica mais de 8 s.
- [ ] Números de dinheiro em amarelo-ouro, com caixa registradora real.
- [ ] Som de digitação sincronizado em todo texto com animação de máquina de escrever.
- [ ] Whoosh em toda troca de título, clique em todo item de lista, nenhum som de desenho, e nenhuma voz escondida nos efeitos (conferido com whisper).
- [ ] Legenda pequena, uma palavra por vez, sem cobrir rosto nem mão.
- [ ] Texto dentro da safe zone do Reels (ver seção "Safe zone"), conferido num `frameSheet` do vídeo inteiro.
- [ ] Padrão aprovado aplicado: hook em duas linhas com dourado, segundas linhas em Kalam no tempo da fala, ao menos uma lista ❌/✅ quando a fala permitir.
- [ ] No máximo duas famílias de fonte (PT Serif + Kalam).
- [ ] Termina no CTA, sem outro.
