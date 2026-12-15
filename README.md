# RPG Roguelite Urbano

Projeto de RPG roguelite urbano por turnos (CTB) de Matheus: 4 protagonistas (Ren, Leo, Melody, Serah), 12 Legados/Roupas combináveis Primário+Secundário (A+B ≠ B+A), 144 combinações/ressonâncias ordenadas.

Repositório público, baixável sem login: https://github.com/frogsteincroak-beep/RPG---Project-Legacy
(clone ou baixe o ZIP; guia completo para IA em `AGENTS.md`).

## Como está organizado
- `documento/` — as 12 abas do documento completo, um arquivo por aba, mais Contribuições.
- `legados/` — um arquivo por Legado: passiva, mutável, 12 ressonâncias, habilidades por custo e pendências.
- `imagens/` — 107 imagens originais .webp (personagens padrão, roupas, símbolos, selos elementais, ícones por Legado, referências/HUD), sem recompressão, com `LEIAME-GUIA-IA.txt` e `manifest.json`. Fonte da verdade: não editar.
- `imagens-padronizadas/` — 101 cópias no tamanho padrão de cada campo, mesma estrutura/nomes: personagens 640x1280 (52, mesma altura visual e pés alinhados, incluindo Ren e Melody Rebeldia), símbolos 512x512 (13), selos elementais 512x512 (11) e ícones de habilidade 512x512 (25). **É esta pasta que o jogo deve usar**; detalhe em `imagens-padronizadas/README.md`.
- `animacoes/` — frames/GIFs aprovados por Legado (ainda nenhum aprovado).
- `contribuicoes/` — material novo aguardando aprovação.
- `site/` — vitrine estática para GitHub Pages, gerada a partir destes arquivos. A fonte da verdade são os arquivos do repositório, não o site.

## Site (GitHub Pages)
Em Settings → Pages, publique a partir da branch principal, pasta `/ (root)`. O GitHub Pages não aceita `/site` como pasta de publicação (só a raiz ou `/docs`); o `index.html` da raiz redireciona para `site/` e o `.nojekyll` faz os arquivos serem servidos como estão. Assim os links do site para `../imagens/`, `../documento/` e `../legados/` funcionam, e os downloads apontam para arquivos reais do repositório (`documento-completo.md` e imagens), servidos publicamente sem login. Passo a passo completo em `SUBIR-NO-GITHUB.md`.

## Estado
Fase 1 de habilidades completa (Atitude, Resiliência, Resoluto, Rebeldia); 8 Legados a definir. Artes 65/65 (62 aprovadas, 3 por enquanto). Ícones/variantes mutáveis em andamento. Veja `documento/12-decisoes-e-pendencias.md`.
