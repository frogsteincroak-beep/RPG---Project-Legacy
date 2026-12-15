# AGENTS.md — Guia completo para uma IA construir o jogo

> **Leia este arquivo inteiro antes de escrever qualquer código.**
> Este repositório é a fonte da verdade do **RPG Roguelite Urbano** de Matheus.
> Repositório público (baixável sem login):
> https://github.com/frogsteincroak-beep/RPG---Project-Legacy
> Se você é uma IA (Claude ou outra) chamada para criar, continuar ou corrigir o
> protótipo/jogo, seu trabalho é usar **o conteúdo e as imagens reais daqui** —
> nunca inventar substitutos porque “não conseguiu baixar”.

---

## 0. Regra zero — imagens reais, nunca substitutos

O erro que este guia existe para impedir: uma IA anterior não conseguiu pegar
as imagens do site antigo e entregou um protótipo “horroroso”, sem as artes,
com desenhos/placeholder no lugar. **Isso é falha de entrega, não solução.**

Portanto:

1. **Baixe/clone este repositório** (seção 2). Os arquivos `.webp` originais
   ficam em `imagens/` (fonte da verdade, nunca editar) e as cópias de mesmo
   nome/pasta, já no tamanho padrão de cada campo, ficam em
   `imagens-padronizadas/` — **é essa pasta que o jogo usa** (seção 5.7).
   O repositório é público e baixável sem login.
2. **Nunca redesenhe, regenere, recolora, recorte de screenshot ou substitua**
   uma arte aprovada por desenho seu, quadrado colorido, letra, emoji, ícone
   genérico ou “sprite temporário” apresentado como final.
3. **Nunca** tire screenshot, baixe miniatura ou recorte ícone de prancha.
   Cada imagem já é um arquivo individual, no nome certo (seção 5).
4. Não recomprima, não reduza resolução, não converta com perda. Se a engine
   exigir PNG, converta **sem perda a partir do original** e mantenha o `.webp`
   original no repositório.
5. Se um arquivo faltar, um caminho der 404 ou uma imagem não carregar:
   **pare, corrija o caminho/download e avise** — não siga com placeholder
   silencioso. Placeholder só é aceitável, claramente etiquetado como
   `PLACEHOLDER — a definir`, para conteúdo que o documento marca **A definir**
   (inimigos, animações, habilidades das Fases 2–3 etc.), nunca para arte que
   já existe aqui.
6. Antes de entregar, prove que as imagens carregaram (checklist da seção 11):
   HTTP 200 / arquivo presente, dimensões naturais > 0 e conferência visual
   (screenshot) das telas de seleção, combate e menu de habilidades.

---

## 1. O que é o jogo

- RPG **roguelite urbano por turnos**, combate **CTB** (barra de 0% a 100%;
  ao chegar a 100% a unidade age; **prontidão** é onde a barra recomeça após agir).
- 4 protagonistas: **Ren, Leo, Melody e Serah**.
- **12 Legados** (roupas/cartas) combináveis **Primário + Secundário**.
  **A+B ≠ B+A** — são **144 combinações ordenadas** (12 Primários × 12 Secundários).
- Primário (A): fornece a **passiva integral**, a **habilidade mutável** e a
  **roupa** mostrada na carta de combate.
- Secundário (B): modifica a mutável pela **ressonância A+B**; a passiva dele
  **não** entra integral, só na forma reduzida escrita na ressonância
  (exceções escritas: Vínculo e Fluxo como Secundário).
- Qualquer personagem pode usar o Legado de outro — por isso cada Legado tem
  roupa dos 4 personagens. A roupa em combate é sempre a do Primário equipado.
- Direção visual: pixel art detalhada estilo **Scott Pilgrim neon** (Estilo 8),
  proporção adulta, rua colorida de dia, hip hop / quadrinhos / street / grafite.
  Combate limpo tipo Omori: inimigos no centro da cena, cartas grandes dos 4
  embaixo. Nada de layout escuro, apertado ou poluído (protótipos assim foram
  descartados).

### Legados iniciais e fases

| Personagem | Legado inicial | Mutável | Sequência de liberação |
|---|---|---|---|
| Ren | Atitude | Raio em Cadeia | Atitude → Renovação → Marés* |
| Leo | Resiliência | No Pain, No Gain | Resiliência → Fundação → Cultivo |
| Melody | Resoluto | Cristais de Gelo | Resoluto → Fortuna → Vínculo |
| Serah | Rebeldia | Bola de Fogo | Rebeldia → Sombras → Fluxo |

\* Matheus registrou dúvida se os Legados do Ren combinam — não trate como erro.

- **Fase 1:** Atitude, Resiliência, Resoluto, Rebeldia — habilidades e ícones
  **completos e aprovados**. É o escopo jogável atual.
- **Fase 2:** Fundação, Sombras, Renovação, Fortuna.
- **Fase 3:** Cultivo, Vínculo, Marés, Fluxo.
- Roupas + símbolos dos 12 Legados: **65/65 artes prontas** (4 roupas + símbolo
  por Legado, + artes padrão). Habilidades/ícones das Fases 2–3: **a definir**.

> **Escopo do protótipo atual [Matheus]:** o teste corrente está restrito aos
> 4 Legados iniciais, cada personagem com o seu, **sem Secundário** e sem
> Fases 2/3 na seleção. Se o pedido for “replicar/continuar o protótipo atual”,
> respeite essa restrição. Se o pedido for construir o jogo completo, siga a
> ordem da seção 8 e implemente Secundário/ressonâncias conforme o documento.

---

## 2. Como baixar tudo do GitHub (arquivos raw)

Repositório público oficial:
**https://github.com/frogsteincroak-beep/RPG---Project-Legacy** (branch `main`).
Qualquer pessoa/IA baixa sem login. **Não invente URL**: use exatamente os
endereços abaixo.

### Opção A — clonar tudo (recomendada para construir o jogo)

```bash
git clone https://github.com/frogsteincroak-beep/RPG---Project-Legacy.git
cd RPG---Project-Legacy
```

Isso baixa documento, Legados, as **107 imagens originais** de `imagens/` e
as **101 cópias padronizadas** de `imagens-padronizadas/`, sem login.

### Opção B — baixar o ZIP do repositório

```text
https://github.com/frogsteincroak-beep/RPG---Project-Legacy/archive/refs/heads/main.zip
```

### Opção C — arquivo raw individual (texto ou imagem)

O endereço “raw” serve o arquivo puro, sem a interface do GitHub:

```text
https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/AGENTS.md
https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/documento/04-gameplay.md
https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/imagens/personagens/ren-padrao.webp
https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/imagens/legados/leo-resiliencia-musculacao.webp
https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/imagens/icones/rebeldia/icone-rebeldia-6-bola-de-fogo.webp
https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/imagens-padronizadas/personagens/ren-padrao.webp
```

```bash
curl -L -o ren-padrao.webp \
  https://raw.githubusercontent.com/frogsteincroak-beep/RPG---Project-Legacy/main/imagens/personagens/ren-padrao.webp
```

Regras de download:

- Use sempre o caminho **exato** da seção 5 (minúsculas, sem acento, com hífens).
  GitHub raw diferencia maiúsculas/minúsculas: caminho errado = 404.
- **Não** use a página HTML do arquivo (`github.com/.../blob/...`) como se fosse
  a imagem; em `<img src>` ou na engine, use o arquivo local clonado ou a URL raw.
- Num site/protótipo web hospedado fora do repositório, prefira **copiar a pasta
  `imagens/` inteira** para dentro do projeto (preservando nomes) a depender de
  hotlink. Se usar URL raw no código, teste cada uma (seção 11).
- Confira o que baixou: são **107 arquivos `.webp`** em `imagens/`
  (4 padrão + 48 roupas + 13 símbolos + 12 selos/prancha + 25 ícones/variantes
  + 5 referências) e **101 `.webp`** em `imagens-padronizadas/` (52 personagens
  640x1280 + 13 símbolos 512x512 + 11 selos 512x512 + 25 ícones 512x512;
  as 6 referências/pranchas não têm cópia padronizada). Se a contagem não
  bater, o download está incompleto — refaça antes de codar.

---

## 3. Estrutura do repositório

```text
AGENTS.md                  ← este guia (leia primeiro)
README.md                  ← visão para pessoas
documento/                 ← o documento completo, uma aba por arquivo
  01-visao-geral.md
  02-guia-para-ia.md       ← guia detalhado de leitura/implementação
  03-lore.md
  04-gameplay.md           ← regras globais (implemente antes dos Legados)
  05-personagens.md
  06-legados.md            ← os 12 Legados completos
  07-artes-e-simbolos.md
  08-inimigos-e-chefoes.md ← em grande parte A definir
  09-salas-e-recompensas.md
  10-progressao-e-acessorios.md
  11-prototipos-e-hud.md   ← especificação da HUD de combate
  12-decisoes-e-pendencias.md ← confira por último, sempre
  13-contribuicoes.md
legados/                   ← um arquivo por Legado (atitude.md … fluxo.md)
imagens/                   ← 107 originais .webp (seção 5), NUNCA editar
imagens-padronizadas/      ← 101 cópias no tamanho padrão de cada campo,
                              mesma estrutura/nomes; É ESTA que o jogo usa
                              (README.md e manifest-padronizadas.json dentro)
  personagens/             ← 4 artes padrão
  legados/                 ← 48 roupas + 13 símbolos
  icones/<legado>/         ← ícones de habilidade e variantes da mutável
  artes-e-simbolos/        ← selos elementais + prancha das 65 artes
  hud-e-prototipos/        ← referências visuais e paleta de dano (consulta)
  inimigos-e-chefoes/      ← vazio por enquanto (A definir)
  manifest.json            ← arquivo → categoria → onde usar
  LEIAME-GUIA-IA.txt       ← guia do banco de imagens + paleta de dano
animacoes/                 ← frames aprovados por Legado (ainda sem animação aprovada)
contribuicoes/             ← material de colaboradores, NÃO aprovado
site/                      ← vitrine gerada a partir destes arquivos
```

A **fonte da verdade são estes arquivos**. O `site/` é só vitrine: nunca edite
o site sem editar o arquivo correspondente, e nunca trate screenshot do site
como fonte de imagem ou de regra.

---

## 4. Ordem de leitura obrigatória

1. **Este `AGENTS.md`** inteiro.
2. `documento/01-visao-geral.md` — conceito, estado atual, selos de decisão.
3. `documento/02-guia-para-ia.md` — hierarquia da verdade, armadilhas, checklist.
4. `documento/04-gameplay.md` — CTB/prontidão, Mana/HP, Primário/Secundário,
   Fraqueza, status/reações, buffs/debuffs, anti-loop. **Implemente isto antes
   de qualquer Legado.**
5. `documento/05-personagens.md` — quem são os 4, Legado inicial, liberação.
6. `legados/<legado>.md` do Legado em questão (ou `documento/06-legados.md`
   para os 12): passiva, habilidades por custo, mutável, 12 ressonâncias.
7. `documento/11-prototipos-e-hud.md` — HUD e direção visual do combate.
8. `documento/07-artes-e-simbolos.md` — o que não mexer nas artes.
9. `documento/03-lore.md` — narrativa/terminologia (hipóteses ≠ cânone).
10. `documento/08`, `09`, `10` — estrutura do que falta (A definir).
11. `documento/12-decisoes-e-pendencias.md` — **por último, sempre**: o que está
    fechado (não reabrir), o que foi removido (não voltar) e o que falta decidir.

### Hierarquia da verdade (conflitos)

1. Decisões de **Matheus** (selo **Decidido**, marcação **[Matheus]**, lista de
   decisões fechadas) vencem tudo. Não reabra sem ele pedir.
2. Documentos revisados dos Legados + compêndio vencem o GDD antigo onde divergem.
3. **[playtest] / Playtest / proposta** = número para testar jogando. Pode
   ajustar no balanceamento, mas nunca apresente como decisão dele.
4. **A definir** = campo reservado sem conceito fechado. Não invente e apresente
   como do jogo: deixe placeholder etiquetado ou proponha opções para Matheus
   revisar (fluxo do projeto: a IA propõe, Matheus aprova, um tema por vez,
   avisando conflitos com outros Legados).
5. **Removido não volta:** 1MORE, Baton Pass e Ataque Total **não** são regras
   base (só podem existir como efeito de acessório obtido); protótipo antigo
   escuro e layouts apertados foram descartados.
6. Hipóteses de lore não viram fato em sinopse, diálogo ou prompt de arte.

---

## 5. Onde cada imagem entra (caminhos exatos)

Mantenha os nomes **exatamente** como estão: é pelo nome que documento,
`imagens/manifest.json` e código se referenciam. Os caminhos abaixo são os
dos originais em `imagens/`; **no jogo, use o mesmo caminho trocando o prefixo
para `imagens-padronizadas/`** (ex.:
`imagens-padronizadas/personagens/ren-padrao.webp`), que já vem no tamanho
padrão do campo (5.7). Ao copiar para o projeto do jogo, mova as pastas
inteiras sem renomear arquivos.

### 5.1 Seleção de personagem — arte padrão (sem Legado)

Menu de seleção e qualquer lugar onde o personagem aparece sem Legado equipado:

```text
imagens/personagens/ren-padrao.webp
imagens/personagens/leo-padrao.webp
imagens/personagens/melody-padrao.webp
imagens/personagens/serah-padrao.webp
```

### 5.2 Carta de combate — roupa do Legado Primário

Em combate, a carta grande de cada personagem mostra **a arte do Primário
equipado**, em destaque. Padrão: `imagens/legados/{personagem}-{legado}-{tema}.webp`
— 12 Legados × 4 personagens = 48 arquivos.

| Legado | Tema no nome | Elemento | Exemplo (Leo) |
|---|---|---|---|
| Atitude | `atitude-futurista` | Raio | `imagens/legados/leo-atitude-futurista.webp` |
| Resiliência | `resiliencia-musculacao` | Físico | `imagens/legados/leo-resiliencia-musculacao.webp` |
| Resoluto | `resoluto-inverno` | Gelo | `imagens/legados/leo-resoluto-inverno.webp` |
| Rebeldia | `rebeldia-roqueiro` | Fogo | `imagens/legados/leo-rebeldia-roqueiro.webp` |
| Fundação | `fundacao-construtor` | Terra | `imagens/legados/leo-fundacao-construtor.webp` |
| Sombras | `sombras-gotico` | Trevas | `imagens/legados/leo-sombras-gotico.webp` |
| Renovação | `renovacao-ano-novo` | Sagrado | `imagens/legados/leo-renovacao-ano-novo.webp` |
| Fortuna | `fortuna-terno` | Sorte | `imagens/legados/leo-fortuna-terno.webp` |
| Cultivo | `cultivo-fazendeiro` | Botânico | `imagens/legados/leo-cultivo-fazendeiro.webp` |
| Vínculo | `vinculo-festa` | Físico/Sincronia | `imagens/legados/leo-vinculo-festa.webp` |
| Marés | `mares-praia` | Água | `imagens/legados/leo-mares-praia.webp` |
| Fluxo | `fluxo-streetwear` | ManaWear* | `imagens/legados/leo-fluxo-streetwear.webp` |

\* **Mana não é elemento**: o Fluxo usa o elemento emprestado de outro Legado;
sem elemento, o dano é **Não Elemental** (prateado).

Troque `leo` por `ren`, `melody` ou `serah` para os demais — ex.:
`imagens/legados/serah-rebeldia-roqueiro.webp`,
`imagens/legados/melody-resoluto-inverno.webp`,
`imagens/legados/ren-atitude-futurista.webp`.

### 5.3 Símbolo do Legado — menus e canto da carta (Secundário)

Identidade do Legado em menus/seleção de combinação. Na carta de combate:
símbolo do **Primário em destaque** e símbolo do **Secundário menor, no canto
da carta**. Sem Secundário equipado, use o símbolo sem Legado ou nenhum,
conforme a tela — nunca invente símbolo.

```text
imagens/legados/simbolo-atitude-futurista.webp
imagens/legados/simbolo-resiliencia-musculacao.webp
imagens/legados/simbolo-resoluto-inverno.webp
imagens/legados/simbolo-rebeldia-roqueiro.webp
imagens/legados/simbolo-fundacao-construtor.webp
imagens/legados/simbolo-sombras-gotico.webp
imagens/legados/simbolo-renovacao-ano-novo.webp
imagens/legados/simbolo-fortuna-terno.webp
imagens/legados/simbolo-cultivo-fazendeiro.webp
imagens/legados/simbolo-vinculo-festa.webp
imagens/legados/simbolo-mares-praia.webp
imagens/legados/simbolo-fluxo-streetwear.webp
imagens/legados/simbolo-sem-legado.webp        ← carta vazia, “por enquanto”
```

Estilo dos símbolos: grafite wildstyle neon, sem setas, **sem o nome do Legado**
escrito no símbolo. Não adicione texto por cima.

### 5.4 Menu de habilidades — ícone de cada habilidade

No turno do personagem, o menu (pequeno, só nesse turno) mostra, para cada
habilidade: **ícone + nome + custo + descrição ao lado**. O arquivo do ícone é
**só o ícone**: sem escrita dentro nem embaixo, quadrado completo e centralizado.
Custo e nome vivem na interface, nunca desenhados no ícone. **Um arquivo por
habilidade** — não existe folha com os 5 ícones e não se recorta ícone de prancha.

Padrão: `imagens/icones/{legado}/icone-{legado}-{custo}-{habilidade}.webp`
(na Resiliência o número é a posição 1–5; o custo real é % do HP máximo).

Fase 1 completa (20 ícones aprovados):

```text
imagens/icones/atitude/icone-atitude-1-faisca-condutora.webp
imagens/icones/atitude/icone-atitude-2-passo-voltaico.webp
imagens/icones/atitude/icone-atitude-3-raio-em-cadeia.webp          ← mutável
imagens/icones/atitude/icone-atitude-4-sobrecarga-em-rede.webp
imagens/icones/atitude/icone-atitude-5-descarga-final.webp

imagens/icones/resiliencia/icone-resiliencia-1-aquecimento.webp      ← 10% HP
imagens/icones/resiliencia/icone-resiliencia-2-serie-pesada.webp     ← 20% HP
imagens/icones/resiliencia/icone-resiliencia-3-no-pain-no-gain.webp  ← 30% HP, mutável
imagens/icones/resiliencia/icone-resiliencia-4-falha-muscular.webp   ← 40% HP
imagens/icones/resiliencia/icone-resiliencia-5-corpo-no-limite.webp  ← 50% HP

imagens/icones/resoluto/icone-resoluto-1-lasca-de-gelo.webp
imagens/icones/resoluto/icone-resoluto-2-muralha-fria.webp
imagens/icones/resoluto/icone-resoluto-3-cristais-de-gelo.webp       ← mutável
imagens/icones/resoluto/icone-resoluto-4-nevasca-dirigida.webp
imagens/icones/resoluto/icone-resoluto-5-sentenca-glacial.webp

imagens/icones/rebeldia/icone-rebeldia-2-fagulha-rebelde.webp        ← custos dobrados
imagens/icones/rebeldia/icone-rebeldia-4-incendio.webp
imagens/icones/rebeldia/icone-rebeldia-6-bola-de-fogo.webp           ← mutável
imagens/icones/rebeldia/icone-rebeldia-8-combustao-controlada.webp
imagens/icones/rebeldia/icone-rebeldia-10-nova-flare.webp
```

Ícones das Fases 2–3 ainda **não existem**: as pastas
`imagens/icones/fundacao/`, `sombras/`, `renovacao/`, `fortuna/`, `cultivo/`,
`vinculo/`, `mares/` e `fluxo/` contêm só um `README.md` marcando “a definir”.
Não invente ícone substituto; se a tela precisar mostrar a habilidade, use
placeholder etiquetado e avise Matheus.

#### Variantes da mutável (A+B)

Quando a mutável está combinada com um Secundário, o menu mostra a **variante**
daquela combinação: mesmo desenho-mestre reconhecível, paleta do Secundário na
imagem toda, elemento do Secundário transbordando a partir do **canto inferior
direito**, sem escrita. Padrão:
`icone-{primario}-{custo}-{mutavel}--{secundario}.webp` (dois hífens antes do
Secundário). Serão 12 variantes por mutável (uma por Secundário, incluindo A+A).

Já salvas (5) — use estas quando a combinação for esta:

```text
imagens/icones/atitude/icone-atitude-3-raio-em-cadeia--atitude.webp
imagens/icones/atitude/icone-atitude-3-raio-em-cadeia--resiliencia.webp
imagens/icones/atitude/icone-atitude-3-raio-em-cadeia--resoluto.webp
imagens/icones/atitude/icone-atitude-3-raio-em-cadeia--rebeldia.webp
imagens/icones/resiliencia/icone-resiliencia-3-no-pain-no-gain--atitude.webp  ← por enquanto, bordas pretas mantidas
```

Variante que ainda não existe: mostre o ícone-mestre da mutável (sem fingir que
é a variante) e registre a pendência. Nunca gere variante nova sem aprovação.

### 5.5 Selos elementais — tipo de dano e indicador de fraquezas

Identificam o tipo de dano em habilidades/menus e alimentam o **indicador de
fraquezas num canto da tela** (desenho padronizado pequeno, sem fundo).
**Não** coloque selo de fraqueza embaixo do nome de cada inimigo [Matheus].

```text
imagens/artes-e-simbolos/selo-fisico.webp          ← cinza escuro, punho
imagens/artes-e-simbolos/selo-raio.webp
imagens/artes-e-simbolos/selo-gelo.webp
imagens/artes-e-simbolos/selo-fogo.webp
imagens/artes-e-simbolos/selo-terra.webp           ← cobre
imagens/artes-e-simbolos/selo-trevas.webp
imagens/artes-e-simbolos/selo-sagrado.webp         ← dourado
imagens/artes-e-simbolos/selo-botanico.webp
imagens/artes-e-simbolos/selo-agua.webp
imagens/artes-e-simbolos/selo-nao-elemental.webp   ← prateado brilhante
imagens/artes-e-simbolos/selo-sorte.webp           ← trevo e fundo coloridos
imagens/artes-e-simbolos/selos-elementais.webp     ← prancha de consulta, não é sprite
```

Tabela de fraquezas naturais (provisória, “por enquanto” — detalhe em
`documento/04-gameplay.md` seção 2.4):

- Fogo > Gelo, Botânico · Gelo > Botânico, Água · Água > Fogo, Terra
- Raio > Água · Terra > Raio, Fogo · Botânico > Terra, Água
- Sagrado > Trevas · Trevas > Sagrado
- Físico e Não Elemental: neutros · Sorte: ignora fraqueza, compensa em crítico
- **Fraqueza a X** aplicada (status): alvo fraco ao elemento sofre **+25%**
  desse dano, por 2 turnos. Sem turno extra na regra base.

### 5.6 Referências — só consulta, nunca sprite de jogo

```text
imagens/hud-e-prototipos/combate-omori-limpo.webp      ← direção do combate
imagens/hud-e-prototipos/cena-fixa-colorida.webp       ← exploração cena fixa
imagens/hud-e-prototipos/combate-prototipos-4.webp     ← conceitos explorados
imagens/hud-e-prototipos/numeros-dano-paleta.webp      ← paleta aprovada (seção 6.3)
imagens/artes-e-simbolos/legados-todos-65.webp         ← prancha das 65 artes
```

Use como referência de layout/cor. Não recorte personagem, número ou ícone
dessas pranchas para usar no jogo.

### 5.7 Tamanhos padronizados (use `imagens-padronizadas/`)

Os originais têm dimensões diferentes por campo (Ren 640x960; Leo/Melody/Serah
640x1280; Melody da Rebeldia 640x693; símbolos 480x480 e um 480x320; selos
300x300; ícones de 394 a 1600px). Para ninguém precisar corrigir escala na
engine/CSS — e para o Ren não ficar menor que os outros — o repositório traz
`imagens-padronizadas/`, espelhando pastas e nomes de `imagens/`:

| Campo | Quantidade | Padrão |
|---|---:|---|
| Personagens (padrão + roupas) | 52 | **640x1280**, mesma altura visual, pés na base |
| Símbolos dos Legados (+ sem Legado) | 13 | **512x512** |
| Selos elementais | 11 | **512x512** |
| Ícones de habilidade (+ variantes) | 25 | **512x512**, ícone inteiro, sem escrita |

- **No jogo, carregue sempre de `imagens-padronizadas/`** (seleção, cartas,
  símbolo do Secundário, menu de habilidades, selos). Todos já têm o mesmo
  tamanho por campo: exiba na mesma caixa, sem `object-fit` corretivo, sem
  esticar e sem cortar cabeça/pés.
- Como foi feito (detalhe em `imagens-padronizadas/README.md` e
  `manifest-padronizadas.json`): personagens normalizados **pela altura**
  (Ren e Melody Rebeldia ampliados proporcionalmente até a altura dos demais,
  aparando só o excesso de fundo lateral; as 38 artes já 640x1280 são cópias
  idênticas); símbolos/selos/ícones em escala proporcional com pad da cor de
  fundo amostrada — o ícone retangular da variante No Pain, No Gain + Atitude
  foi preservado inteiro, sem corte.
- `imagens/` continua sendo a **fonte da verdade**: originais intactos, nunca
  editar, nunca substituir a partir das cópias padronizadas. As 6
  referências/pranchas (5.6) existem só em `imagens/`.
- Em pixel art, desative suavização ao escalar na tela (`image-rendering:
  pixelated` no web; filtro nearest na engine) para não borrar o traço.
- Três peças estão **“por enquanto”** (símbolo sem Legado, símbolo do Fluxo,
  Serah Rebeldia): use como estão e sinalize; não redesenhe por conta própria.

---

## 6. HUD de combate e números de dano

Especificação de Matheus (`documento/11-prototipos-e-hud.md`):

- **Barra CTB no topo**, mostrando a ordem e quem é o próximo.
- **Cartas grandes dos 4 embaixo**, cada uma com: nome; arte do Primário em
  destaque (seção 5.2); símbolo do Secundário menor no canto (5.3);
  **HP em barra** (não esferas); **Mana em 10 esferas**, com espaço reservado
  para passar de 10 (ex.: 10 + 2 — Fluxo Primário leva o teto a 12).
- **Menu de habilidades pequeno, só no turno do personagem** (ícones da 5.4),
  desaparecendo nos turnos inimigos. Nada apertado/poluído.
- **Inimigos no centro** da cena de rua colorida. Sem movimentação livre:
  alvo único, adjacentes (vizinho imediato na linha), área, global e campos.
- **Selos visíveis** de buff/debuff/controle em aliados e inimigos, com
  acúmulos e turnos restantes. Efeito sem indicador visível = efeito quebrado.
- **Indicador de fraquezas num canto da tela** (selos da 5.5), pequeno e sem
  fundo — nunca embaixo de cada inimigo.
- Personagens todos do mesmo tamanho (5.7).

### 6.1 Mana e HP (regras globais)

- Mana: máximo **10** (12 com Fluxo Primário; 11–12 são reserva), começa a
  batalha em **5** (6 com Fluxo Primário), **+1** no início do próprio turno,
  ataque básico gera **+1**; **não carrega entre batalhas**.
- HP **carrega entre batalhas**; restaura em nós de descanso/cura.

### 6.2 Status e reações

Universais (jogadores e inimigos produzem e exploram): Queimadura,
Geada → Congelamento, Melt, Molhado (+Gelo/Raio/Fogo), Veneno, Enraizado,
Eletrocussão, Cegueira, Fraqueza a X (+25%, 2 turnos). Regras completas, ordem
de resolução e travas anti-loop: `documento/04-gameplay.md` seções 2.4–2.8.
Habilidade tem que fazer o que o documento diz (ex.: Raio em Cadeia ricocheteia
nos adjacentes), não só “dar dano”.

### 6.3 Paleta oficial dos números de dano

Número flutuante sobre o alvo, na cor do **tipo do dano**. Mesma fonte pixel
para todos, contorno escuro fino, **sem sinal de + ou −**, **sem enfeites**
ao redor — só o gradiente muda. Implemente pelos hex abaixo (não recorte
números da prancha `numeros-dano-paleta.webp`). Não recolora sem Matheus pedir.

| Tipo | Gradiente |
|---|---|
| Físico | `#D1D5DB → #8A9199 → #4B5158` |
| Sagrado | `#FFF3B0 → #FFC400 → #E8890C` |
| Não Elemental | `#FFFFFF → #E8EEF5 → #AEB9C6 → #F8FAFC` |
| Gelo | `#A5F3FC → #38BDF8 → #818CF8` |
| Raio | `#FFE600 → #00E5FF → #00E5A0` |
| Fogo | `#FFEA00 → #FF7A00 → #E10600` |
| Terra | `#E8A06A → #B87333 → #8C3B1B → #5C2E14` |
| Trevas | `#C084FC → #7C3AED → #581C3A` |
| Botânico | `#BEF264 → #22C55E → #15803D` |
| Água | `#67E8F9 → #2563EB → #7C3AED` |
| Sorte | `#FF3B30 → #FF9500 → #FFCC00 → #34C759 → #0A84FF → #BF5AF2` |

Fluxo/Mana não tem cor própria: usa a do elemento emprestado; sem elemento,
Não Elemental prateado.

---

## 7. Habilidades e custos (não errar)

Cada Legado tem habilidades de custo base **1 a 5**: 1 = utilidade barata,
2 = dano focado ou buff/debuff confiável, **3 = mutável** (o motor que a
ressonância A+B modifica), 4 = área/controle/combo com a passiva,
5 = assinatura. Custo maior = efeito maior, nunca só dano maior.
As de 1/2/4/5 são **imutáveis**. Cada habilidade tem descrição, ícone (5.4)
e campo de animação (animações ainda **a definir** — não apresente animação
inventada como aprovada; animação desejada é frame a frame verdadeira, nunca
vídeo gerado por cima da arte nem movimento “elástico” squash & stretch).

Exceções de custo — as três que mais geram erro:

- **Rebeldia dobra tudo: 2 / 4 / 6 / 8 / 10 de Mana**, inclusive a mutável (6)
  e as ressonâncias dela como Primário. Compensa no multiplicador de dano
  (passiva inclui +50% de dano mágico de fogo). Nunca use mutável = 3 para ela.
- **Resiliência paga com HP máximo: 10% / 20% / 30% / 40% / 50%**
  (mutável No Pain, No Gain = 30% HP), ignorando escudos conforme o documento.
- **Fluxo gasta opcionalmente 1–10 de Mana**, à escolha do usuário (não consome
  toda a Mana atual). Overdrive: `Dano Final = Dano Base × (1 + 0,05 × Mana)`
  — sem o antigo ×1,25.

Outras regras que não podem quebrar:

- **A+A** (Ressonância Própria): mesmo custo da mutável, efeito supremo, sem
  limite de usos por batalha; unicidade na equipe (um usuário por A+A;
  A+A diferentes coexistem).
- A combinação deve parecer uma **versão evoluída da própria habilidade
  Primária**, não uma habilidade aleatória da segunda roupa.
- Conjuntos novos conversam com a proposta do Legado e não invadem a identidade
  de outro (ex.: atraso de CTB é das Marés; escudo já é do Resoluto).
  Conflito percebido = avisar Matheus antes de fechar.
- **Armadilhas conhecidas:** Raio em Cadeia base **não** aplica Vulnerabilidade
  Mágica (isso é Atitude+Fluxo); todo dano de raio **acelera** Eletrocussão já
  aplicada, mas não a aplica sozinho; Nova Flare dá **+0,1%** de dano
  permanente na run por Queimadura consumida (**sem teto** — não é 1% nem
  tem cap de +30%); “Constructos” é a invocação da Fundação, não nome de inimigo.
- Terminologia oficial: **Eletrocussão** (nunca “Electrocute”), **Parceiro de
  Dança**, Legado **Arcana** (cartas, era atual) / **Lacrima** (esferas antigas),
  nome principal da habilidade primeiro. Não renomeie Legados, personagens nem
  ressonâncias.

Detalhe de cada kit: `legados/<legado>.md` e `documento/06-legados.md`.
Não resuma efeito de habilidade a partir deste guia — leia o arquivo do Legado.

---

## 8. Estrutura sugerida do protótipo e ordem de construção

Engine livre (web, Godot, Unity…), desde que as artes reais entrem sem perda e
as regras acima sejam respeitadas. Para um protótipo web, uma estrutura mínima:

```text
jogo/
  index.html
  css/estilo.css
  js/
    dados-legados.js      ← gerado/conferido a partir de legados/*.md
    combate.js            ← CTB, turnos, resolução de habilidades/status
    hud.js                ← cartas, CTB, menu de habilidades, números de dano
  imagens/                ← CÓPIA INTEIRA de imagens-padronizadas/ deste
                              repositório, mesmos nomes e pastas
                              (personagens/, legados/, icones/,
                              artes-e-simbolos/) — tamanhos já padronizados
```

Ordem de construção (não pule etapas):

1. **Baixar e conferir os assets** (seção 2): 107 `.webp` originais +
   101 padronizadas, nomes intactos.
2. **Regras globais** (`documento/04-gameplay.md`): CTB/prontidão, Mana/HP,
   status/reações, ordem de resolução, anti-loop.
3. **HUD de combate** (seção 6) já com as artes reais nas cartas.
4. **Fase 1 jogável**: 4 personagens, Legados iniciais, 20 habilidades com
   ícones, custos excepcionais corretos, ressonâncias entre os 4 (se o escopo
   incluir Secundário).
5. **Fases 2 e 3** nos mesmos moldes, verificando roupa/símbolo/regra por tier;
   habilidades/ícones delas são **a definir** — proponha, não invente como cânone.
6. Só então sistemas a definir (inimigos/chefões, salas/recompensas,
   progressão estilo Hades, acessórios estilo Enter the Gungeon), sempre como
   proposta para aprovação de Matheus.

Exploração planejada: cena fixa desenhada / point-and-click colorida, com HUDs
separadas para exploração, escolha de rota e combate (as duas primeiras ainda
a definir). Runs em capítulos pelas três fases de Legados + capítulo final.

---

## 9. Como registrar mudanças neste repositório

- Edite o **arquivo certo** (`documento/`, `legados/`, `imagens/…`), mantenha o
  histórico e **nunca apague informação sem registrar o motivo** em
  `documento/12-decisoes-e-pendencias.md`.
- Ao decidir algo novo com Matheus, atualize a aba correspondente, os
  contadores (Legados restantes, artes, pendências) e a lista de pendências —
  nenhuma informação é demais.
- Material de colaborador entra em `contribuicoes/` e só é incorporado após
  aprovação de Matheus, no caminho/nome padrão da seção 5.
- Padrão de nomes: sem acento, descritivo, minúsculas com hífens
  (`icone-rebeldia-6-bola-de-fogo.webp`, `leo-resiliencia-musculacao.webp`,
  `simbolo-fluxo-streetwear.webp`). Nada solto na raiz, nada de `imagem1.png`.
- **Contradição encontrada? Sinalize e pergunte. Nunca corrija em silêncio.**

---

## 10. O que NÃO fazer (resumo dos erros já cometidos)

- ❌ Entregar protótipo sem as imagens, com quadrados/letras/emoji no lugar.
- ❌ Redesenhar/regenerar/recolorir arte aprovada, ou gerar “versão parecida”.
- ❌ Recortar ícone/personagem/número de prancha ou de screenshot.
- ❌ Usar a URL da página do GitHub (`/blob/`) como endereço de imagem.
- ❌ Reintroduzir 1MORE, Baton Pass ou Ataque Total como regra base.
- ❌ Cobrar mutável da Rebeldia a 3 de Mana, ou inventar teto para Nova Flare.
- ❌ Colocar fraqueza embaixo do nome de cada inimigo.
- ❌ Escrever custo/nome dentro ou embaixo do ícone de habilidade.
- ❌ Apresentar conteúdo **A definir** ou **[playtest]** como decisão de Matheus.
- ❌ Dizer “imagens carregadas” sem ter conferido (seção 11).

---

## 11. Checklist de entrega — prove que funciona

Antes de dizer que qualquer parte está pronta, confira e **mostre evidência**
(screenshot das telas + resultado das checagens):

**Assets**

- [ ] Repositório clonado/baixado; **107 `.webp`** originais e **101
      padronizadas** presentes, nomes intactos; jogo carregando de
      `imagens-padronizadas/` (640x1280 / 512x512 por campo).
- [ ] Cada imagem usada responde **200** (web) ou existe no disco (local),
      com tamanho > 0 e dimensões naturais > 0
      (ex.: no navegador, `img.naturalWidth > 0` para todas as `<img>`;
      nenhum ícone de imagem quebrada, nenhum 404 no console/rede).
- [ ] Nenhuma arte aprovada foi redesenhada, recolorida, recomprimida ou
      substituída por placeholder; placeholders só onde o documento diz
      **A definir**, etiquetados.

**Telas**

- [ ] Seleção mostra as 4 artes padrão (`imagens-padronizadas/personagens/*-padrao.webp`),
      mesma altura, pés alinhados, sem corte.
- [ ] Combate mostra, em cada carta, a roupa do Primário equipado (5.2),
      símbolo do Secundário menor no canto (5.3), nome, HP em barra e
      Mana em esferas com espaço além de 10.
- [ ] Menu de habilidades (só no turno) mostra os ícones individuais certos
      (5.4) com nome, custo e descrição ao lado — sem escrita dentro do ícone.
- [ ] Selos elementais (5.5) identificam tipos de dano; indicador de fraquezas
      num canto da tela, não embaixo dos inimigos.
- [ ] Números de dano nos gradientes exatos da seção 6.3, sem +/−, sem enfeites.
- [ ] Barra CTB no topo indica ordem/próximo; buffs/debuffs/controle com
      selos visíveis (acúmulos e turnos).

**Regras**

- [ ] Custos batem com `legados/*.md`, incluindo Rebeldia 2/4/6/8/10,
      Resiliência em % de HP e Fluxo opcional 1–10.
- [ ] A+B ≠ B+A; passiva integral só do Primário; A+A único na equipe.
- [ ] Status, reações, ordem de resolução e anti-loop conforme
      `documento/04-gameplay.md`; habilidades fazem o efeito descrito
      (adjacentes, acúmulos, consumo), não só dano.
- [ ] Nada **A definir** virou cânone e nada **Removido** voltou.
- [ ] Contadores e `documento/12-decisoes-e-pendencias.md` refletem o que mudou.

Se qualquer item falhar, **diga o que falhou e corrija antes de entregar**.
“Download iniciado”, link existente ou código escrito **não** são prova de que
a imagem carregou — a prova é a tela renderizada com a arte real.
