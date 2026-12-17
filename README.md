# Skill Edits YAP

Skill do Claude Code para editar vídeos de "talking head" (pessoa falando pra câmera) no estilo Reels de autoridade, direto no app **Edits** (Instagram) via MCP.

- Decupagem sem pausas e jump cuts com zoom alternado
- Hook com número grande no topo, títulos de seção que mudam a cada ideia
- Legenda discreta de uma palavra por vez
- Imagem original da câmera: sem filtro nem correção de cor
- Efeitos sonoros **reais** (caixa registradora, whoosh, cliques, notificação), sem sons de desenho
- Som de digitação sincronizado com o hook em máquina de escrever
- Textos dentro da **safe zone do Reels** (topo 13 %, baixo 22 %, laterais e botões da direita)
- Fontes com números legíveis (PT Serif + Kalam; nada de "1" que parece "l")
- CTA "comente PALAVRA" no final

## Instalação

```bash
git clone https://github.com/euleomendes/skill-edits-yap ~/.claude/skills/skill-edits-yap
```

Depois é só pedir no Claude Code: "edita no YAP" ou "usa a skill edits YAP".

## Arquivos

- `SKILL.md`: estilo completo, fluxo de trabalho e mapa de efeitos sonoros
- `references/analise.md`: análise frame a frame dos vídeos de referência
