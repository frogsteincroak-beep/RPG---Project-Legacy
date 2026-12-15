# Imagens padronizadas

Cópias padronizadas para uso direto no jogo (seleção, cartas de combate, menus),
**sem alterar os originais** de `../imagens/`. Mesma estrutura de pastas e mesmos
nomes de arquivo: troque `imagens/` por `imagens-padronizadas/` no caminho.

Repositório público: https://github.com/frogsteincroak-beep/RPG---Project-Legacy
(baixável sem login; clone ou baixe o ZIP do repositório).

## Padrões

| Categoria | Quantidade | Antes | Depois |
|---|---:|---|---|
| Personagens (padrão + roupas dos 12 Legados) | 52 | 640x1280 (38), 640x960 (13, Ren), 640x693 (1, Melody Rebeldia) | **640x1280** todos |
| Símbolos dos Legados (+ sem Legado) | 13 | 480x480 (12), 480x320 (1, Marés) | **512x512** todos |
| Selos elementais | 11 | 300x300 | **512x512** todos |
| Ícones de habilidade (+ variantes salvas) | 25 | vários quadrados (394–1600) e 1 retangular 1344x1728 | **512x512** todos |

Total: **101 imagens padronizadas**. As 6 referências/pranchas restantes
(`legados-todos-65`, `selos-elementais` e as 4 de `hud-e-prototipos/`) são só
consulta e ficam apenas em `../imagens/`, sem cópia aqui.

## Como foi padronizado

- **Personagens:** normalização **pela altura** para 1280px, pés alinhados na
  base, sem esticar e sem cortar o personagem. Ren (640x960) e Melody Rebeldia
  (640x693) foram ampliados proporcionalmente até a mesma altura visual dos
  demais; como a moldura inteira ampliada fica mais larga que 640px, só o
  excesso de fundo lateral foi aparado (o personagem fica inteiro dentro dos
  640px centrais). Sem isso, eles continuariam menores que os outros na tela.
  As 38 artes que já eram 640x1280 são cópias idênticas, sem recompressão.
- **Símbolos, selos e ícones:** escala proporcional para caber em 512x512 e
  preenchimento (pad) com a cor de fundo amostrada da borda, centralizado.
  O ícone retangular da variante No Pain, No Gain + Atitude (1344x1728) foi
  preservado inteiro com pad lateral — nada do ícone foi cortado.
- Ampliação em nearest-neighbor (pixel art sem borrar); redução em Lanczos.
- Detalhe arquivo a arquivo em `manifest-padronizadas.json`.

## Qual usar

- **No jogo** (seleção, carta de combate, símbolo do Secundário, menu de
  habilidades, selos): use `imagens-padronizadas/` — todos do mesmo tamanho
  por campo, sem precisar corrigir escala na engine/CSS.
- **Fonte da verdade / arte aprovada:** `../imagens/` (originais intactos).
  Nunca edite nem substitua os originais a partir das cópias padronizadas.
