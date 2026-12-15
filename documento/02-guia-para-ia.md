# Guia para IA

Guia para IA — como analisar este site e construir o jogo
Se você é uma IA (ou uma pessoa) que recebeu este site para ajudar a fazer o jogo, comece aqui. Esta aba diz em que ordem ler o resto, o que é decisão fechada, onde cada imagem entra, como as habilidades funcionam e o que não inventar. O conteúdo das outras abas é a fonte; esta aba é o mapa de leitura e implementação.
Copiar este guia (texto p/ outra IA)
1. Ordem de leitura

Visão geral — o jogo em uma página: conceito, estado atual e como ler os selos (Decidido / Playtest / A definir / Removido).
Este guia — regras de interpretação e de implementação abaixo.
Gameplay — regras globais que valem para tudo: CTB/prontidão, Primário/Secundário, Mana/HP, Fraqueza, status e reações universais, listas fechadas de buffs/debuffs, coexistência de Campo/Spotlight/invocações/Parceiro de Dança e travas anti-loop. Implemente isto antes de qualquer Legado.
Personagens — quem são Ren, Leo, Melody e Serah, Legado inicial e sequência de liberação de cada um (daí saem as Fases 1–3 e os capítulos).
Legados — os 12, um bloco por Legado: roupas dos 4 + símbolo, elemento, paleta, passiva, mutável, as 12 ressonâncias como Primário e a tabela de habilidades por custo com ícone e animação. Use a busca da aba para achar efeitos (ex.: “Congelamento”, “Parceiro de Dança”).
Lore — narrativa e terminologia oficial. Hipóteses estão marcadas e não são cânone.
Artes e símbolos — as 65 peças, estilo dos símbolos, ícones de habilidade aprovados e notas de aprovação por Legado (o que não mexer).
Protótipos e HUD — direção visual aprovada do combate e especificação da HUD.
Inimigos e chefões, Salas e recompensas, Progressão e acessórios — campos em grande parte A definir: estrutura do que falta, não conteúdo pronto.
Decisões e pendências — confira sempre por último: o que está fechado (não reabrir), o que foi removido (não voltar) e a lista numerada do que falta decidir.
Contribuições — aba dos colaboradores: envio de imagens/ideias em pacote .zip para aprovação do Matheus (seção 9 abaixo).

2. Hierarquia da verdade — como interpretar conflitos

Decisões de Matheus (selos Decidido, marcações [Matheus] e a lista “Decisões fechadas”) vencem tudo. Não reabra sem ele pedir.
Documentos revisados dos Legados + compêndio coeso vencem o GDD antigo onde divergem (divergências e substituições estão listadas em Decisões e pendências).
[playtest] / Playtest / proposta é número ou ideia para testar jogando — pode ajustar no balanceamento, mas não apresente como decisão dele.
A definir é campo reservado sem conceito fechado. Não invente conteúdo e o apresente como do jogo: ou deixe placeholder claramente etiquetado, ou proponha opções para Matheus revisar (o fluxo do projeto é: a IA propõe, Matheus revisa e aprova, um Legado/tema por vez, avisando conflitos com outros Legados).
Removido não volta: 1MORE, Baton Pass e Ataque Total não são regras base (só podem existir como efeito de acessório obtido); protótipo antigo escuro e layouts apertados foram descartados.
Hipóteses de lore (pai dos gêmeos, passado de Serah, investigação de Melody, nomes não confirmados) não devem virar fato em sinopse, diálogo ou prompt de arte.

3. O que colocar no jogo — escopo e ordem de implementação

Estado atual: regras dos 12 Legados fechadas (passivas, mutáveis, 144 ressonâncias); Fase 1 completa nas habilidades/ícones (Atitude, Resiliência, Resoluto, Rebeldia); 65/65 artes de roupas/símbolos; protótipo de combate jogável na direção Omori limpa. Faltam principalmente: habilidades/ícones das Fases 2–3 (8 Legados), animações de todas as habilidades, inimigos/chefões, salas/recompensas, progressão/acessórios e economia completa.
Ordem sugerida: (1) regras globais de combate (Gameplay) — CTB, Mana/HP, status/reações, ordem de resolução, anti-loop; (2) HUD de combate conforme a especificação; (3) Fase 1 completa e jogável (4 Legados iniciais, habilidades, ícones, ressonâncias entre eles); (4) Fases 2 e 3 nos mesmos moldes, verificando roupas/símbolos/regras por tier; (5) só então sistemas ainda a definir (inimigos, salas, progressão), sempre como proposta para aprovação.
A combinação deve fazer a roupa parecer uma versão evoluída da própria Habilidade Primária, não uma habilidade aleatória da segunda roupa — regra central do projeto.
Qualquer personagem pode usar o Legado de outro; a roupa em combate é a do Primário equipado, com o Secundário tingindo cores/detalhes e seu símbolo menor no canto da carta.

4. Onde colocar as imagens
As imagens deste site ficam em assets/ com nomes previsíveis. Cada ícone de habilidade é um arquivo separado — não existe folha com os 5 ícones juntos (removidas a pedido de Matheus em 13/12/2026); nunca recorte ícone de prancha.
ImagemPadrão de arquivoOnde entra no jogo
Roupa padrão do personagemren-padrao.webp, leo-padrao.webp, melody-padrao.webp, serah-padrao.webpMenu de seleção de personagem (e onde o personagem aparece sem Legado equipado).
Personagem com um Legado{personagem}-{legado}-{tema}.webp — ex.: serah-rebeldia-roqueiro.webp, ren-atitude-futurista.webpCarta do personagem em combate quando aquele Legado é o Primário equipado, em destaque. São 12 Legados × 4 personagens.
Símbolo do Legadosimbolo-{legado}-{tema}.webp — ex.: simbolo-rebeldia-roqueiro.webp; sem Legado: simbolo-sem-legado.webp (carta vazia, “por enquanto”)Identidade do Legado em menus e seleção de combinação; como Secundário, entra menor no canto da carta de combate. Estilo: grafite wildstyle neon sem setas, sem nome do Legado no símbolo.
Ícone de habilidadeicone-{legado}-{custo}-{habilidade}.webp — ex.: icone-rebeldia-6-bola-de-fogo.webp, icone-atitude-3-raio-em-cadeia.webp, icone-resiliencia-3-no-pain-no-gain.webp (na Resiliência o número é a posição 1–5, o custo é % de HP)Menu de habilidades do turno, ao lado da descrição e do custo. Um ícone por habilidade, na paleta do Legado, complexidade subindo com o custo, sem escrita nenhuma: o arquivo é só o ícone (custo e nome ficam na descrição ao lado, nunca dentro nem embaixo do ícone).
Variante da habilidade mutável (combinação A+B)icone-{primario}-{custo}-{mutavel}--{secundario}.webp — ex.: icone-atitude-3-raio-em-cadeia--resoluto.webp; A+A: icone-atitude-3-raio-em-cadeia--atitude.webpMenu de habilidades quando a mutável está combinada: são 12 variantes por mutável (uma por Secundário, incluindo o próprio Legado), mesmo desenho-mestre reconhecível, sem escrita nenhuma — só o ícone. Como o Secundário aparece foi fechado por Matheus em 14/12/2026: mesmo desenho-mestre + paleta do Secundário na imagem toda + elemento do Secundário transbordando a partir do canto inferior direito, sem escrita e sem redesenhar/desfigurar o ícone. 5 salvas Raio em Cadeia + Atitude/Resiliência/Resoluto/Rebeldia (4/12) e No Pain, No Gain + Atitude (1/12, por enquanto, bordas pretas mantidas); as demais seguem bem parecidas com essas — regra e arquivos na aba Artes e símbolos.
Selo elemental (fraqueza/tipo de dano)selo-{tipo}.webp — ex.: selo-fogo.webp, selo-fisico.webp (cinza escuro), selo-nao-elemental.webp (prateado), selo-sorte.webp (trevo e fundo coloridos); prancha: selos-elementais.webpIdentifica o tipo de dano em habilidades/menus e alimenta o indicador de fraquezas num canto da tela (desenho padronizado sem fundo, ainda a definir). Não colocar selo de fraqueza embaixo do nome de cada inimigo. Tabela de fraquezas naturais: Gameplay 2.4.
Paleta dos números de danonumeros-dano-paleta.webpReferência visual aprovada; no jogo, implemente os gradientes hex exatos de Gameplay 2.4.1 no texto do número (não recorte números da prancha). Mesma fonte pixel para todos, sem +/−, sem enfeites.
Conceitos de telacombate-omori-limpo.webp, cena-fixa-colorida.webp, combate-prototipos-4.webp, legados-todos-65.webpReferência de direção visual (combate Omori limpo, cena fixa colorida de exploração, grade das 65 artes). Não são assets finais de jogo.

Personagens sempre na mesma moldura/altura, pés alinhados — a padronização é de apresentação; não altere as artes originais aprovadas nem gere substitutos sem aprovação (notas do que não mexer: aba Artes e símbolos).
Arte: pixel art detalhada estilo Scott Pilgrim neon, proporção adulta, fundo liso nos arquivos, paleta do Legado é lei. Revisão de arte nova: um Legado por vez, um personagem de cada vez.
Três peças estão “por enquanto” (símbolo sem Legado, símbolo do Fluxo, Serah Rebeldia) — use como estão e sinalize, não redesenhe por conta própria.

4B. Banco de imagens — baixe os originais (guia de download para a IA)
Sim: todas as imagens deste site são baixáveis no arquivo original, sem perda de qualidade. Não tire screenshot, não recorte da tela e não baixe a miniatura: use os botões abaixo ou o botão “⬇ Baixar original” que fica embaixo de cada imagem do site (inclusive ao ampliar uma imagem). O arquivo baixado é byte a byte o mesmo .webp servido pelo site, com o mesmo nome.
⬇ Baixar TODAS as imagens (.zip)
Baixar LEIAME do banco (.txt)
Copiar este guia de download
ZIP · Personagens padrão
ZIP · Roupas dos Legados
ZIP · Símbolos
ZIP · Selos elementais
ZIP · Ícones de habilidade
ZIP · Referências e paleta

Como a IA deve usar o banco

Baixe o ZIP completo (ou só a categoria que precisa). Dentro dele já vêm LEIAME-GUIA-IA.txt e manifest.json (arquivo → categoria → onde entra no jogo), além das imagens organizadas em pastas.
Mantenha os nomes de arquivo exatamente como estão ({personagem}-{legado}-{tema}.webp, simbolo-…, selo-…, icone-…): é pelo nome que o documento, o manifest e o código se referenciam.
Coloque no projeto preservando a estrutura do ZIP dentro da pasta de assets do jogo, por exemplo: assets/01-personagens-padrao/, assets/02-roupas-legados/, assets/03-simbolos-legados/, assets/04-selos-elementais/, assets/05-icones-habilidades/, assets/06-referencias-e-paleta/. Se a engine exigir outra pasta, mova as pastas inteiras, sem renomear os arquivos.
Qualidade original é regra: não recomprima, não redimensione para baixo, não converta com perda, não recolora e não gere substitutos das artes aprovadas. Se precisar de outro formato, converta a partir do original sem perda (ex.: WebP → PNG) e guarde o original junto.
Onde cada pasta entra: padrão → seleção de personagem; roupas → carta de combate do Legado Primário; símbolos → menus/combinação e canto da carta como Secundário; selos → tipo de dano e indicador de fraquezas no canto da tela; ícones individuais (um arquivo por habilidade, nunca folha com os 5) → menu de habilidades; variantes da mutável seguem icone-{primario}-{custo}-{mutavel}--{secundario}.webp (12 por mutável, a criar — regra na aba Artes); referências/pranchas/paleta → só consulta (não são sprite de jogo; a paleta de dano se implementa pelos hex de Gameplay 2.4.1).
Exibição padronizada (não confunda com o arquivo): os originais têm dimensões diferentes — Ren é 640×960, Leo/Melody/Serah são 640×1280 e a Melody da Rebeldia é 640×693. Ao mostrar os personagens (seleção, cartas, galerias), normalize pela altura: mesma altura para os quatro, pés alinhados na mesma baseline, sem cortar cabeça nem pés e sem esticar a imagem (neste site, moldura 1:2 com a base alinhada). Nunca “corrija” isso editando/redimensionando o arquivo original.
Se um arquivo faltar ou um nome não bater com o manifest, pare e avise em vez de inventar/recortar uma imagem parecida.

5. Como as habilidades funcionam

Cada Legado tem habilidades de custo base 1 a 5: 1 utilidade barata, 2 dano focado ou buff/debuff confiável, 3 é a mutável (o motor que a Ressonância A+B modifica), 4 área/controle/combo com a passiva, 5 assinatura do Legado. Custo maior = efeito maior, nunca só dano maior. As de 1/2/4/5 são imutáveis.
Exceções de custo: Resiliência paga HP (10%/20%/30%/40%/50% do HP máximo); Rebeldia dobra tudo (2/4/6/8/10 de Mana, inclusive a mutável em 6, compensando no multiplicador de dano); Fluxo gasta opcionalmente 1–10 de Mana à escolha do usuário (sem consumir toda a Mana; Overdrive: Dano Final = Dano Base × (1 + 0,05 × Mana)).
Primário (A) fornece a mutável e a passiva fixa integral. Secundário (B) modifica a mutável pela ressonância A+B; a passiva dele não entra integral, só na forma reduzida da ressonância (exceções escritas: Vínculo e Fluxo como Secundário). A+B ≠ B+A — 144 combinações ordenadas, cada uma descrita uma única vez na seção do Primário.
A+A (Ressonância Própria): mesmo custo da mutável, efeito supremo, sem limite de usos por batalha; trava de unicidade na equipe (um usuário por A+A; A+A diferentes coexistem).
Ícones separados + variantes da mutável [Matheus, 13/12/2026]: cada ícone é um arquivo individual (nada de folha com os 5). As imutáveis (1/2/4/5) têm 1 ícone cada; a mutável terá 12 variantes do mesmo desenho — uma por Secundário (incluindo A+A) — e o método de mostrar o Secundário foi fechado por Matheus em 14/12/2026: paleta do Secundário na imagem toda + elemento dele transbordando/dominando o ícone a partir do canto inferior direito, mantendo o desenho-mestre reconhecível e sem escrita nenhuma. Primeiras 4 salvas (Raio em Cadeia + Atitude/Resiliência/Resoluto/Rebeldia); nos outros, fazer bem parecido (aba Artes e símbolos). O ícone atual da mutável é o desenho-mestre, quadrado completo e centralizado como todos os 20 ícones da Fase 1.
Cada habilidade tem ícone próprio (aprovado para a Fase 1) e terá animação própria — as animações estão A definir para todas; não apresente animação inventada como aprovada. No documento, a descrição de cada habilidade fica à frente/ao lado do ícone.
Conjuntos novos devem conversar com a proposta do Legado e não invadir a identidade de outro (ex.: atraso de CTB é das Marés; escudo já existe no Resoluto, então a Fundação pode ir para defesa). Conflito percebido = avisar Matheus antes de fechar.

6. Funcionamento do combate e das telas

CTB com linha do tempo visível: barra de cada unidade de 0% a 100%; ao chegar a 100%, age. Prontidão é onde a barra recomeça após a ação. Sem movimentação livre: alvo único, adjacentes (vizinho imediato na formação em linha), área, global e campos.
Mana: máximo 10 (12 com Fluxo Primário; 11–12 são reserva), começa a batalha em 5 (6 com Fluxo Primário), +1 no início do próprio turno, ataque básico gera +1; não carrega entre batalhas. HP carrega entre batalhas e restaura em nós de descanso/cura.
Status e reações são universais (jogadores e inimigos produzem e exploram): Queimadura, Geada→Congelamento, Melt, Molhado (+Gelo/Raio/Fogo), Veneno, Enraizado, Eletrocussão, Cegueira, Fraqueza a X (+25% do elemento, 2 turnos). Regras completas e ordem de resolução: aba Gameplay, seções 2.4–2.8, incluindo travas anti-loop.
HUD de combate (especificação de Matheus): barra CTB no topo mostrando quem é o próximo; cartas grandes dos 4 embaixo com nome, arte do Primário em destaque, símbolo do Secundário menor no canto, HP em barra (não esferas), Mana em 10 esferas com espaço para passar de 10; menu de habilidades pequeno, só no turno do personagem; selos visíveis de buff/debuff/controle com acúmulos e turnos; indicador de fraquezas num canto da tela (desenho padronizado sem fundo, a definir — não embaixo do nome de cada inimigo; Gameplay 2.4) e números de dano na paleta oficial fechada (Gameplay 2.4.1). Nada apertado ou poluído; inimigos no centro da cena de rua colorida (hip hop/quadrinhos/street/grafite).
Exploração: cena fixa desenhada/point-and-click colorida; HUDs separadas para exploração, escolha de rota e combate (desenho das duas primeiras ainda a definir).
Estrutura roguelite: runs com capítulos pelas três séries de Legados (Fase 1 → capítulo 1, etc.) e capítulo final com todos os Legados. Progressão estilo Hades e acessórios estilo Enter the Gungeon são direção aprovada, conteúdo a definir.

7. Armadilhas conhecidas (erros que já aconteceram)

Raio em Cadeia (Atitude) não aplica Vulnerabilidade Mágica na forma base — isso é só de Atitude+Fluxo.
Todo dano de raio acelera a Eletrocussão de quem já está eletrocutado, mas dano de raio sozinho não aplica Eletrocussão.
Custos da Rebeldia são 2/4/6/8/10 — inclusive mutável e ressonâncias dela como Primário (6). Não use a regra antiga de mutável=3 para ela.
Nova Flare dá +0,1% de dano permanente na run por Queimadura consumida (não 1%).
Fraqueza na regra base é só +25% de dano — sem turno extra. 1MORE só como acessório.
“Constructos” é o nome da invocação da Fundação; os inimigos-placeholder do protótipo com esse nome precisam de outro nome.
Não recorte números da prancha da paleta nem imagens de screenshot: número de dano é texto com o gradiente hex de Gameplay 2.4.1, e imagem de jogo é o arquivo original baixado do banco (seção 4B).
Terminologia: Eletrocussão (nunca “Electrocute”), Parceiro de Dança (não “Parceiro de Combate”), Legado Arcana/Lacrima (sem “Regalia” na frente), nome principal da habilidade primeiro.

8. Checklist antes de entregar qualquer parte do jogo

Os custos batem com a aba Legados (incl. exceções Resiliência/Rebeldia/Fluxo) e as ressonâncias respeitam A+B ≠ B+A?
Passiva integral só do Primário; Secundário só na forma reduzida/exceções escritas?
Status, reações, ordem de resolução e anti-loop conforme Gameplay 2.4–2.8, com selos visíveis?
Números de dano com os gradientes hex exatos de Gameplay 2.4.1, sem +/− e sem enfeites, e indicador de fraquezas no canto da tela (não embaixo de cada inimigo)?
Imagens baixadas dos arquivos originais (botão/ZIP do banco, seção 4B), nomes preservados, sem recompressão nem recolorização?
Imagens nos lugares certos (padrão na seleção, Primário na carta, símbolo do Secundário no canto, ícone individual no menu de habilidades), mesma moldura/altura?
Nada marcado “A definir” foi inventado como cânone, e nada “Removido” voltou? Placeholders etiquetados como placeholder?
Contadores atualizados (Legados restantes, artes, pendências) e a aba Decisões e pendências reflete o que mudou?

Ao decidir algo novo com Matheus, atualize a aba correspondente e a lista de pendências — nenhuma informação é demais. Este guia também deve ser atualizado se a ordem de leitura, os padrões de arquivo ou as armadilhas mudarem.
9. Novidades (bolinha) e contribuições dos colaboradores

Bolinha de novidade: toda atualização de conteúdo deve ser registrada no início do bloco ATUALIZACOES no script da página, com id único (ex.: 2026-12-20-cristais-variantes), data, aba (o data-tab da aba), titulo curto dizendo o que entrou e alvo (seletor CSS do trecho novo, de preferência um id no card/seção alterada). Com isso, a aba ganha a bolinha vermelha pulsante com a contagem, o trecho ganha selo NOVO + contorno vermelho, e o sinal some no aparelho de cada pessoa depois que ela vê (guardado no navegador dela). Sem registro em ATUALIZACOES, ninguém é avisado da mudança — registre sempre, uma entrada por novidade (se mexeu em duas abas, duas entradas).
Contribuições: colaboradores usam a aba Contribuições, que monta um pacote contribuicao-{nome}-{data}.zip com as imagens, um CONTRIBUICAO.txt (autor, tipo, aba de destino, Legado, descrição, nome de arquivo sugerido no padrão do site) e um contribuicao.json. O colaborador envia o pacote ao Matheus; nada entra no site sem aprovação dele.
Ao aprovar uma contribuição: coloque a imagem em assets/ com o nome sugerido (conferindo o padrão da seção 4), insira na aba de destino no mesmo formato das imagens vizinhas (com alt descritivo), atualize contadores/pendências se mudarem e registre a novidade em ATUALIZACOES apontando para o trecho novo — é assim que o colaborador vê que o material dele entrou.

---
