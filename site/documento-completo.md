# RPG Roguelite Urbano — Documento Completo

## Aba: Visão geral

Visão geral — o jogo em uma página
RPG Roguelite Urbano (nome de trabalho): RPG roguelite de combate por turnos CTB (linha do tempo visível), ambientado no mundo contemporâneo, estruturado em torno de Legados — poderes que se manifestam como roupas (dresspheres) — e da combinação entre eles. Referências conceituais registradas no GDD: Final Fantasy, Final Fantasy X-2 e Hades; para a progressão roguelite, Hades; para acessórios/equipamentos, Enter the Gungeon; para a tela de combate, Omori (direção aprovada), com Expedition 33 e Final Fantasy Brave Exvius citados como referências exploradas.
A ideia central

Quatro protagonistas modernos e comuns: Ren, Leo (gêmeos), Melody e Serah.
12 Legados temáticos (roupas): Atitude, Resiliência, Resoluto, Rebeldia, Fundação, Sombras, Renovação, Fortuna, Cultivo, Vínculo, Marés e Fluxo.
Cada personagem equipa um Legado Primário (A), que fornece a habilidade mutável (o motor) e a passiva fixa integral, e um Legado Secundário (B), que modifica a mutável pela Ressonância A+B. A+B ≠ B+A: são 144 combinações ordenadas (12×12, incluindo A+A).
A roupa manifesta o Legado equipado: o Primário define a silhueta/motor; o Secundário tinge cores e detalhes. Em combate, a carta do personagem mostra a arte no Legado Primário em destaque e o símbolo do Secundário menor no canto.
Reações elementais universais (Queimadura, Geada/Congelamento, Melt, Molhado, Veneno, Enraizado, Eletrocussão, Cegueira) que jogadores e inimigos podem produzir e explorar.
Estrutura roguelite de runs com capítulos: a história é planejada em 3 capítulos pelas três séries de Legados (fases/tiers) e um capítulo final com todos os Legados.

Como ler este documento

Decidido decisão de Matheus ou regra canônica do compêndio — não reabrir sem ele pedir.
Playtest / proposta número ou ideia para testar, ainda não é decisão dele.
A definir campo reservado, ainda sem conceito fechado — nada aqui foi inventado como se fosse cânone.
Removido ideia que existiu em protótipo e foi retirada por não ter sido aprovada.

Fontes reunidas: GDD consolidado de 15/10/2026; os 12 documentos revisados dos Legados (01–12, incluindo o Vínculo v2); a revisão do Fluxo de 10/12/2026; o compêndio coeso e o registro de correções de 11/12/2026; o status de artes de 12–13/12/2026; e as decisões de Matheus registradas até 13/12/2026. Onde o GDD antigo e os documentos revisados divergem, valem os revisados e as decisões mais recentes de Matheus (divergências listadas na aba Decisões e pendências).
Copiar documento inteiro (texto p/ outra IA)
Baixar como .md
Ver texto completo (plano B)

“Baixar como .md” é um link direto para o arquivo rpg-urbano-documento-completo.md publicado junto com esta página (abre em nova aba; se o navegador mostrar o texto em vez de baixar, salve pela nova aba). O texto inclui todas as abas e o Guia para IA — é o caminho para repassar o projeto a outra IA (ex.: uma IA de jogo) sem perder informação. Quem for analisar este site para construir o jogo deve começar pela aba Guia para IA.
Novidades recentes
Quando algo novo entra no documento, a aba onde entrou ganha uma bolinha vermelha pulsante com o número de novidades, e o trecho novo fica marcado com o selo NOVO e um contorno vermelho. Depois que você vê a novidade, o sinal some no seu aparelho — assim dá para saber o que você já viu e o que ainda falta ver. A lista abaixo mostra as atualizações mais recentes:

Mostrar as bolinhas de novo
Colaborador com imagem ou ideia para enviar? Use a aba Contribuições: ela monta um pacote com os arquivos e a explicação para enviar ao Matheus; se ele aprovar, o material entra na aba indicada e aparece aqui como novidade.
Estado atual (14/12/2026)

Artes: 65/65 — 4 roupas padrão + símbolo sem Legado + 12 Legados × (4 roupas + 1 símbolo). Três peças estão “por enquanto” (ver aba Artes).
Regras dos 12 Legados fechadas no compêndio: passivas, mutáveis e as 144 ressonâncias.
Protótipo de combate jogável na direção Omori limpa, em 3 fases por tier, aguardando veredito após correções (aba Protótipos e HUD).
Fraquezas naturais e selos elementais registrados (13/12/2026, por enquanto): 11 tipos de dano com selo pequeno e cor própria — Físico cinza escuro, Não Elemental prateado, Sorte com trevo e fundo todo coloridos (aba Gameplay, 2.4).
Paleta dos números de dano fechada (13/12/2026, por enquanto): gradientes exatos por tipo de dano em Gameplay 2.4.1, com a prancha aprovada — é essa paleta que fica no jogo.
Banco de imagens baixável: botão de download original em cada imagem + ZIP completo/categorias com LEIAME e manifest para a IA montar o protótipo sem perder qualidade (Guia para IA, 4B; aba Artes).
Fase 1 completa (13/12/2026): Atitude, Resiliência, Resoluto e Rebeldia com habilidades e ícones definidos/aprovados. Cada ícone é um arquivo separado (20 arquivos individuais; as folhas com os 5 juntos foram removidas), quadrado completo e centralizado (caixa inteira, parte de baixo incluída, sem corte nem esticamento — padrão do Raio em Cadeia aprovado, aplicado aos 20) e é só o ícone, sem escrita nenhuma dentro nem embaixo dele.
Variantes mutáveis — padrão aprovado e 5 salvas (14/12/2026): cada habilidade mutável terá 12 variantes do mesmo desenho, uma por Legado Secundário (incluindo A+A), sem escrita nenhuma — só o ícone. O método fechado por Matheus: mesmo desenho-mestre reconhecível + paleta do Secundário aplicada na imagem toda + elemento do Secundário transbordando/dominando o ícone a partir do canto inferior direito (fogo na Rebeldia, gelo no Resoluto, raios na Atitude). Salvas: Raio em Cadeia (Atitude) + Atitude / Resiliência / Resoluto / Rebeldia — 4/12 e No Pain, No Gain (Resiliência) + Atitude — 1/12, por enquanto, com as bordas pretas como estava; nos outros, fazer bem parecido com essas (aba Artes e símbolos).
Novidades e contribuições (14/12/2026): aba com atualização nova ganha bolinha vermelha pulsante e o trecho novo ganha selo NOVO; o sinal some no aparelho de quem já viu. Nova aba Contribuições para colaboradores enviarem imagens/ideias em pacote .zip para aprovação do Matheus (depois de aprovado, entra na aba indicada).
Falta definir principalmente: habilidades imutáveis 1/2/4/5 dos 8 Legados restantes (animações de todas as habilidades ainda a definir), inimigos e chefões, tipos de sala e recompensas, progressão roguelite e acessórios, moedas/economia completa e vários pontos de lore (aba Decisões e pendências).

---

## Aba: Guia para IA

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

## Aba: Lore

Lore — antes de tudo, durante, onde querem chegar
Base narrativa do GDD (§37–42, adendo de 15/10/2026). Hipóteses não confirmadas estão marcadas como tal e não devem ser tratadas como fato em sinopses ou prompts.
Antes de tudo — a era antiga

O mundo ainda não tem nome definitivo; a possibilidade de ser a própria Terra é a referência de trabalho A definir. A magia já foi mais presente na Antiguidade, mas não faz parte do cotidiano comum na era moderna.
Um Legado é a manifestação sobrenatural da determinação, da identidade e das convicções de uma pessoa. Os deuses podem transformar determinação e convicção em um Legado — e ter determinação não significa ser bondoso: uma pessoa com objetivos moralmente questionáveis também pode receber um Legado Verdadeiro.
Na Antiguidade, os deuses observavam a humanidade e concediam Legados a quem demonstrasse determinação e convicção. Os suportes da era eram esferas luminosas de cores variadas, os Legados Lacrima, associados às características do portador. Naquela era, só um Legado por vez: Lacrima não podiam ser combinados nem fundidos em Ressonância.

O Tirano e o Legadogismo

O Tirano foi capaz de criar Legados sem depender do reconhecimento dos deuses: os Legados Artificiais. Ele oferecia poder a quem acreditasse nele e aceitasse sua filosofia, dando origem ao Legadogismo (religião/doutrina); seus seguidores, os Legadogistas, o chamam reverencialmente de O Fundador.
A promessa de democratizar o poder escondia um preço: servidão e perda parcial de individualidade. Os seguidores ficam sujeitos à influência ideológica do Tirano, comparável em princípio à Corrupção Parcial de um Legado cujo portador original tem convicções muito fortes.
O objetivo do Tirano é destruir o mundo que considera habitado por pessoas fracas e frágeis e substituí-lo por uma sociedade em que todos possuam poder e determinação — mas somente de acordo com a determinação e a filosofia dele. A contradição central do antagonista: oferecer poder enquanto reduz a autonomia de quem o recebe.
Legados Verdadeiros vêm dos deuses; Artificiais, do Tirano. A mecânica é a mesma; a origem muda a narrativa, não os números.

Desaparecimento, esquecimento e retorno

Milhares de anos se passaram sem a presença do Tirano. Quando ele desapareceu, os Legados Artificiais que dependiam do seu poder também desapareceram. Os deuses desviaram o olhar da Terra, e a história do Legadogismo foi reduzida a lendas e livros que pareciam contos de fadas ou relatos de uma seita delirante.
No presente, uma pessoa encontra o Legado do Tirano e não possui força de vontade suficiente para resistir. O resultado é Corrupção Total: a identidade do hospedeiro desaparece e o antigo portador retorna por meio daquele corpo. O hospedeiro original é considerado morto — não é uma possessão temporária.
Com o retorno do Tirano, voltam a existir Legados Artificiais e os seguidores ficam sujeitos a lavagem cerebral ou influência parcial. Quando os deuses percebem que pessoas usam Legados sem reconhecimento divino, voltam a observar a Terra. Mas o mundo mudou: os possíveis escolhidos agora são pessoas modernas e comuns, não apenas figuras de eras de guerreiros lendários.

Durante — a era atual: Legados Arcana e Ressonância

Na era atual, os deuses manifestam os Legados em cartas altamente estilizadas, os Legados Arcana. A direção visual remete ao Tarot: relevos dourados, cores saturadas, detalhes reflexivos e símbolos arquetípicos (ex.: imagens que evocam A Torre ou O Enforcado). As cartas são a forma desta era e deste jogo, não uma regra imutável da franquia — outros jogos/épocas podem usar medalhão, emblema, colar ou outro suporte. Regalia Legado é a categoria geral dos suportes físicos.
A diferença sobrenatural em relação à era antiga: os Arcana modernos permitem manter mais de um Legado e combiná-los por Ressonância, sem que um apague o outro. Essa capacidade é característica da era atual e não deve ser atribuída retroativamente às esferas antigas.
Os quatro protagonistas são pessoas modernas e comuns, escolhidas nesta era. Não são guerreiros lendários nem descendentes obrigatórios de portadores antigos. O motivo exato pelo qual cada um foi escolhido A definir (assim como os limites que impedem os deuses de resolverem diretamente a ameaça).
Os quatro resultados ao tocar em um Legado
ResultadoDefinição canônica
IncompatibilidadeNão há afinidade com o Legado específico ou com Legados em geral; nenhum poder é obtido.
Corrupção ParcialAs convicções do portador original influenciam a pessoa, gerando conflito interno e confusão entre decisões próprias e induzidas. A força de vontade determina a resistência.
Corrupção TotalA identidade do hospedeiro desaparece e o portador original retorna em seu corpo. O hospedeiro é considerado morto.
Controle TotalA pessoa usa os poderes sem dificuldade e sem sofrer corrupção.

Onde querem chegar — capítulos planejados

Plano de Matheus (13/12/2026): a história dividida em 3 ou 4 capítulos — os três primeiros abordando as três séries de Legados (as fases/tiers de liberação) e um possível último capítulo com todos os Legados. A correspondência série↔capítulo segue a sequência de liberação dos Legados de cada protagonista (aba Personagens).
CapítuloLegados em focoConteúdo narrativo
Capítulo 1Atitude (Ren), Resiliência (Leo), Resoluto (Melody), Rebeldia (Serah) — os iniciaisA definir — despertar dos quatro, primeiro contato com o Legadogismo.
Capítulo 2Fundação, Sombras, Renovação, FortunaA definir.
Capítulo 3Cultivo, Vínculo, Marés, FluxoA definir.
Capítulo final (possível 4º)Todos os 12 LegadosA definir — confronto com O Tirano/O Fundador é o destino esperado do arco, sem roteiro fechado.
Cada protagonista começa com sua Arcana natural e pode criar três Legados próprios ao longo de runs completas (GDD §39.6) — feito sem precedentes. Os três não são cartas já disponíveis no início; a criação/conquista está associada à conclusão de uma run completa, e a distribuição exata entre runs A definir. Depois de criados, os Legados de um protagonista podem ser usados pelos demais na gameplay. Os 12 Legados deste documento são as classes temáticas jogáveis, não os Legados próprios futuros.

Hipóteses em aberto (não são cânone)

O pai dos gêmeos: o Tirano pode ser o pai desaparecido de Ren e Leo — o pai teria encontrado o Legado do Tirano e sofrido Corrupção Total. Cria relação pessoal forte, mas pode tornar a ligação previsível. Não apresentar como fato até aprovação.
Serah e o Legadogismo: ela pode ter participado da organização e escapado ao perceber que ela destruía a individualidade dos seguidores — conheceria a seita por dentro. Possibilidade de trama, não fato.
Melody investigando: ela pode investigar o Legadogismo a partir de comportamentos suspeitos, desaparecimentos ou movimentações financeiras. Natureza da investigação e como conhece Serah: A definir.
Nomes de eventos discutidos sem confirmação: Gênese do Legado, Despertar, Retorno do Fundador, Segunda Gênese.
Nomes de funções/sistemas propostos, não canonizados: Sintonizador de Legado (selecionar/alterar o Primário), Catalisador de Ressonância (habilitar combinações), Inversor de Ressonância (inverter predominância) — correspondem aos Alfaiates do GDD mecânico.
Nomes individuais definitivos das 12 Arcanas: as classes temáticas atuais são identidades de gameplay, não necessariamente os nomes finais dos Legados.

Terminologia oficial
TermoSignificado / regra de usoEstado
Regalia LegadoCategoria geral dos suportes físicos de um Legado; a forma muda por era/título.Confirmado
Legado LacrimaEsferas luminosas da Antiguidade; não combinam. (Não usar “Regalia Lacrima”.)Confirmado
Legado ArcanaCarta estilizada tipo Tarot da era atual; permite Ressonância. (Não usar “Regalia Arcana”.)Confirmado
Legado Verdadeiro / ArtificialConcedido pelos deuses / criado pelo Tirano sem reconhecimento divino.Confirmado
Legadogismo / LegadogistasReligião/doutrina do Tirano / seus seguidores.Confirmado
O Tirano / O FundadorTítulo geral do antagonista / tratamento reverencial dos Legadogistas.Confirmado
RessonânciaCombinação entre Legados na era atual; Primário = motor, Secundário modifica.Confirmado
Parceiro de DançaTermo único (não “Parceiro de Combate”).Confirmado
StatusQueimadura (Burn), Geada (Frost), Congelamento (Freeze), Molhado (Wet), Veneno (Poison), Enraizado (Rooted), Cegueira (Blind), Eletrocussão (nunca “Electrocute”), Sagrado (Holy), Trevas. Nome principal da habilidade primeiro, apelido entre parênteses.Confirmado

---

## Aba: Gameplay

Gameplay — regras gerais
Combate por turnos dinâmicos (CTB) sem movimentação livre em arena: seleção de alvo, adjacentes, área, efeitos globais e campos. A combinação deve fazer a roupa parecer uma versão evoluída da própria Habilidade Primária, não uma habilidade aleatória concedida pela segunda roupa — regra central do projeto.
Primário, Secundário e predominância
O jogador escolhe a roupa primária ao formar a combinação; a primeira escolhida determina a predominância e permanece como motor durante a run, salvo efeito especial. (A regra antiga de predominância por quantidade de cópias/peças foi substituída.)
A+B ≠ B+A — duas versões mecanicamente diferentes. Cada combinação ordenada é descrita uma única vez, na seção do Primário A (aba Legados).
O Primário fornece a habilidade mutável e sua passiva fixa integral. O Secundário modifica a mutável pela ressonância; sua passiva não entra integral, só na forma reduzida da ressonância ou em regras especiais (Vínculo como Secundário concede Parceiro de Dança/Passo/Harmonia; Fluxo como Secundário concede o gasto opcional).
Custo da mutável: 3 de Mana para todos, exceto Resiliência (30% do HP máximo), Fluxo (gasto opcional 1–10 de Mana) e Rebeldia (6 de Mana — todos os custos dela dobram, ver abaixo). A+Fluxo: o gasto opcional substitui o custo base, não soma.
A+A (Ressonância Própria): mesmo custo da mutável, efeito supremo, sem limite de usos por batalha. A trava é de unicidade na equipe: cada A+A só pode estar equipado em um usuário por vez (não pode haver dois Rebeldia+Rebeldia; pode haver Rebeldia+Rebeldia e Resoluto+Resoluto ao mesmo tempo).
Habilidades por custo de Mana 1–5: imutáveis em 1, 2, 4 e 5; a de custo 3 é a mutável (decisão de 13/12/2026, substitui o registro 1–10). Estrutura geral aprovada: 1 utilidade barata, 2 dano focado ou buff/debuff confiável, 3 a mutável que muda com o Secundário, 4 área/controle forte/combo com a passiva, 5 assinatura do Legado; custo maior = efeito maior, nunca só dano maior. Cada conjunto deve conversar com a proposta do Legado e não invadir a identidade de outro (conflitos devem ser avisados a Matheus, que revisa as propostas). Exceção Rebeldia [Matheus, 13/12/2026]: todos os custos de Mana dela dobram — a escala base 1/2/3/4/5 vira 2/4/6/8/10 de Mana gastos, inclusive a mutável (6, não 3); a compensação é o multiplicador de dano maior (passiva Alto Rendimento: +50% de Dano Mágico de Fogo; números finos em playtest). É essa exceção que justifica a escala 1–5 existir. Fase 1 completa: Atitude, Resiliência, Resoluto e Rebeldia já definidas (13/12/2026, aba Legados); restam 8 Legados. Conversão de custo em HP (Resiliência): 1 Mana = 10% do HP máximo, teto 99%.
Visual: o Primário altera o visual da roupa conforme o tema do poder; o Secundário altera as cores padrão, não a roupa em si.

Obtenção de Legados e habilidades — Alfaiates (conceito roguelite)
Conceito do GDD (§2.5), nomes provisórios; raridade, frequência e distribuição A definir:

Alfaiate de Primazia (proposta de nome narrativo: Sintonizador de Legado) — escolhe/define o Legado Primário e sua habilidade mutável. No início da run, o jogador escolhe a primária por meio deste recurso (também citado como Matéria-Prima, provisório).
Alfaiate de Combinação (Catalisador de Ressonância) — fornece/define a combinação com um Legado Secundário.
Alfaiate de Inversão (Inversor de Ressonância) — recurso raro que inverte A+B ↔ B+A, trocando primária, habilidade mutável e função da combinação.

A definir: como Legados novos são obtidos durante a run (recompensa de sala? loja? evento?), como as habilidades imutáveis 1/2/4/5 são desbloqueadas, se dá para trocar Primário/Secundário entre batalhas e a que custo, e como os 3 Legados próprios de cada protagonista entram no pool.
Moedas, evolução e progressão (resumo — detalhe nas abas próprias)
Moedas (Fortuna): moeda de combate acumula na batalha até 10; ao fim, converte 1:1 em moeda permanente da run, para compras e melhorias fora das batalhas. Invocações não geram moeda (salvo elite/chefe); anti-farm: mesmo inimigo só gera uma vez.
HP carrega entre batalhas e é restaurado em nós de descanso/cura da run; Mana não carrega (começa em 5, ou 6 com Fluxo Primário). Playtest
Progressão dentro e fora da run, salas/recompensas e acessórios: abas próprias, em grande parte A definir.

2. Regras globais de combate
2.1 CTB, turnos e alvos

Linha do tempo visível (CTB). SPD, peso da ação e efeitos de CTB alteram a ordem. Sem movimentação livre: alvo único, adjacentes, área, global e campos.
Barra CTB e prontidão [Matheus, 13/12/2026]: a barra de cada unidade vai de 0% a 100%; ao chegar a 100%, a unidade age. Prontidão é o ponto (%) onde a barra recomeça após a ação — efeitos de “+X% de prontidão” fazem a próxima subida partir desse ponto, encurtando o caminho até o próximo turno (ex.: Sobrecarga em Rede e Descarga Final, da Atitude).
Adjacente = vizinho imediato na formação em linha do lado alvo. Área = alvo principal + adjacentes. Global = todos de um lado.
Escala única de CTB [playtest]: leve 5%, moderado 10%, forte 15%, supremo 20% do intervalo-base da próxima ação da unidade. Avanço não concede turno extra por si só: a posição trava em 99% salvo efeito que diga explicitamente “turno extra” ou “ataque coordenado imediato”.
SPD: modificadores de SPD de fontes diferentes somam até o teto de +40% / −40% [playtest]. Buffs de SPD duram 2 turnos salvo indicação contrária e renovam sem acumular, exceto Overclock Urbanita (acumula até 3×, ver Atitude).

2.2 Primário, Secundário, passivas e custo da mutável

O Primário (A) fornece a habilidade mutável (o motor) e sua passiva fixa integral. O Secundário (B) modifica a mutável pela ressonância A+B; a passiva do Secundário não entra integral, só na forma reduzida descrita na ressonância ou nas regras especiais abaixo. Isso evita empilhar 2 passivas completas + ressonância.
Custo da mutável [Matheus]: 3 de Mana para todos, com três exceções: Resiliência custa 30% do HP máximo, Fluxo gasta opcionalmente 1–10 de Mana e Rebeldia custa 6 de Mana (todos os custos dela dobram: 2/4/6/8/10 — decisão de 13/12/2026, que substitui a correção anterior de que a mutável dela já estava precificada em 3). Ressonância A+B usa o custo da mutável de A (Rebeldia como Primário: 6), salvo exceções escritas na própria ressonância.
A+Fluxo: o gasto opcional de 1–10 de Mana substitui o custo de 3 (não soma). Faixas padrão: 1–4 efeito base, 5–9 efeito ampliado, 10 efeito máximo/global. Acúmulos por faixa: +2 / +3 / +5 (Queimadura, Geada, Veneno) e debuffs aleatórios 1 / 2 / 3, salvo número próprio escrito na ressonância.
A+Vínculo: o usuário ganha Parceiro de Dança, Passo Sincronizado e Harmonia (regras do Vínculo valem como Primário ou Secundário [Matheus, arquivo 12]), e a ressonância adiciona o ataque coordenado descrito.
A+A (Ressonância Própria) [Matheus, 11/12/2026]: mesmo custo da mutável, efeito supremo, sem limite de usos por batalha — pode ser usado de novo sempre que o custo for pago. A trava é de unicidade na equipe: cada A+A só pode estar equipado em um usuário por vez. Não pode haver dois usuários com Rebeldia+Rebeldia, mas pode haver um com Rebeldia+Rebeldia e outro com Resoluto+Resoluto ao mesmo tempo.
Habilidades imutáveis [Matheus, 13/12/2026]: cada Legado tem habilidades de 1 a 5 de Mana, imutáveis exceto a de custo 3 (mutável) — substitui o registro anterior de 1–10. A Fase 1 está completa (Atitude, Resiliência, Resoluto e Rebeldia fechados em 13/12/2026; na Rebeldia os custos dobram para 2/4/6/8/10); os outros 8 seguem a definir, um Legado por vez, com ícone e animação próprios por habilidade. Custo em HP equivalente segue a conversão da Resiliência (1 Mana = 10% HP, teto 99%).

2.3 Mana, HP, escudos e economia da run [playtest salvo indicação]

Mana máxima padrão 10; com Fluxo como Primário, 12 [Matheus: os 2 extras são reserva, Overdrive gasta no máximo 10]. Fluxo como Secundário não aumenta o teto.
Início de batalha: 5 de Mana (6 com Fluxo Primário). Regeneração: +1 de Mana no início do próprio turno para todos; Fluxo Primário soma +1 extra. Ataque básico gera +1 de Mana. Mana não carrega entre batalhas; HP carrega e é restaurado em nós de descanso/cura da run.
Custo em HP ignora escudos e não pode ser pago se o HP atual for igual ou menor que o custo. Nenhum custo reduz o usuário abaixo de 1 HP por si só; o risco é ficar exposto, não suicídio automático.
Escudos: absorvem dano antes do HP, duram 2 turnos, fontes diferentes somam até 50% do HP máximo; mesma fonte renova sem somar. Escudo não bloqueia custo em HP nem dano contínuo já aplicado (Queimadura/Veneno atravessam escudo) [playtest].
Moedas (Fortuna): Moeda de combate acumula na batalha até 10; ao fim, converte 1:1 em moeda permanente da run. Invocações inimigas e inimigos invocados não geram Moeda, salvo elite/chefe. Anti-farm: mesmo inimigo só gera Moeda uma vez.
Dano de referência [playtest]: ataque básico = 100%. Mutável alvo único ≈ 160%, área ≈ 90% por alvo, ricochete 70% (primeiro) / 50% (seguintes), coordenado de parceiro = básico elemental 100%, A+A ≈ 220% no principal. Cura mutável ≈ 25% do HP máximo do alvo; cura em área ≈ 15% por aliado. Estes valores são régua para os “dano leve/massivo” dos documentos originais.

2.4 Fraqueza, Vulnerabilidade e ordem de resolução

Fraqueza a X [Matheus]: +25% de dano daquele elemento, 2 turnos. Até 2 Fraquezas elementais diferentes coexistem; reaplicar a mesma renova. Fraqueza Física e Fraqueza a Dano Crítico são vulnerabilidades específicas, separadas, e coexistem com as elementais.
Vulnerabilidade Mágica / Física: +25% do dano daquele tipo, 2 turnos, não acumula, renova. Exceção: Fluxo+Fluxo aplica +50%.
Ordem numa ação: (1) custo, (2) Fraqueza/Vulnerabilidade da própria habilidade não amplifica o golpe que a aplicou, mas amplifica golpes seguintes da mesma ação (ex.: coordenado do parceiro, ricochetes posteriores); (3) dano, (4) status, (5) reações, (6) perseguições/coordenados, (7) CTB. Debuffs aplicados pela habilidade não contam para o dano dela mesma (relevante para Sombras).

Fraquezas naturais por tipo de dano [Matheus, 13/12/2026 — vale por enquanto]: além da Fraqueza a X aplicada por habilidade (+25%/2 turnos, acima), cada alvo tem um tipo e é naturalmente fraco aos tipos indicados na tabela — leitura estilo Pokémon/Honkai: Star Rail. “Fogo > Gelo” = alvo de Gelo (ou Botânico) é fraco a dano de Fogo. A magnitude numérica da fraqueza natural ainda não foi fechada (não assumir automaticamente os +25% da Fraqueza aplicada; fechar em playtest), nem resistências naturais além dos neutros abaixo.

Tipo de dano (selo)Legado(s)Forte contra — alvo naturalmente fraco a este tipoCor do selo
FogoRebeldiaGelo, BotânicoVermelho/laranja
GeloResolutoBotânico, ÁguaAzul claro/ciano
ÁguaMarésFogo, TerraAzul
RaioAtitudeÁguaAzul-violeta com raio amarelo
TerraFundaçãoRaio, FogoCobre
BotânicoCultivoTerra, ÁguaVerde
SagradoRenovaçãoTrevasDourado
TrevasSombrasSagradoRoxo escuro
FísicoResiliência, VínculoNeutro — sem fraqueza nem resistência natural; tipo confiávelCinza escuro (grafite, punho claro)
Não Elemental (dano mágico não elemental)Fluxo — Mana não é elemento próprio: o Fluxo pega o elemento dos outros; sem elemento emprestado, o dano é não elementalNeutro — sem fraqueza nem resistência natural; tipo confiávelPrateado
SorteFortunaIgnora fraqueza — não explora fraqueza natural; compensa no dano críticoTrevo de quatro folhas todo colorido, fundo também colorido

Selos elementais: um selo pequeno por tipo, cada um numa cor facilmente identificável e sem repetir cor entre tipos (Físico cinza escuro × Não Elemental prateado × Terra cobre × Sagrado dourado, para não confundir). Em combate, não vai selo de fraqueza embaixo do nome de cada inimigo [Matheus, 13/12/2026]: a indicação de “quem é fraco a quê” fica num desenho padronizado sem fundo, num canto da tela, ocupando pouco espaço (referências dele: ciclos elementais com setas, estilo cheatsheet) — desenho ainda A definir. Arquivos individuais: assets/selo-{tipo}.webp (aba Artes e símbolos).

2.4.1 Números de dano — paleta oficial fechada [Matheus, 13/12/2026]
Decidido — fechado por enquanto Quando um alvo causa ou recebe dano, o número que aparece sobre ele usa exatamente esta paleta, conforme o tipo do dano. É esta a paleta que deve ficar no jogo: quem implementar não deve recolorir, desbotar nem “melhorar” as cores sem Matheus pedir. Prancha de referência aprovada (v8): assets/numeros-dano-paleta.webp — baixe o arquivo original pelo botão abaixo da imagem.
Números de dano — padrão técnico aprovado (Físico, Sagrado, Não Elemental, Gelo, Raio, Fogo, Terra, Trevas, Botânico, Água e Sorte)
Tipo de danoExemploGradiente exato (topo → base; Sorte: esquerda → direita)Físicocinza escuro fosco (mais claro que o grafite do selo, sem brilho — para não confundir com o prateado)1024#D1D5DB → #8A9199 → #4B5158Sagradodourado brilhante1024#FFF3B0 → #FFC400 → #E8890CNão Elementalprateado brilhante, com faixa de brilho (dano mágico não elemental)1024#FFFFFF → #E8EEF5 → #AEB9C6 → #F8FAFCGeloazul claro/ciano descendo para violeta1024#A5F3FC → #38BDF8 → #818CF8Raioamarelo vivo + ciano (o aprovado — não desbotar)1024#FFE600 → #00E5FF → #00E5A0Fogoamarelo → laranja vivo → vermelho1024#FFEA00 → #FF7A00 → #E10600Terracobre avermelhado → vermelho cobre → marrom1024#E8A06A → #B87333 → #8C3B1B → #5C2E14Trevasroxo → vinho escuro1024#C084FC → #7C3AED → #581C3ABotânicoverde vivo (o aprovado)1024#BEF264 → #22C55E → #15803DÁguaazul com roxo na base1024#67E8F9 → #2563EB → #7C3AEDSortearco-íris, todo colorido (o aprovado)1024#FF3B30 → #FF9500 → #FFCC00 → #34C759 → #0A84FF → #BF5AF2

Padrão técnico único para todos: mesma fonte pixel, mesmo tamanho/peso, contorno escuro fino (1px) para ler sobre qualquer cenário, sem sinal de + ou − e sem enfeites ao redor do número (nada de planta, raio, chama etc. decorando — se interferir na leitura da contagem, não entra). Só a cor/gradiente muda por tipo de dano.
Raio, Sorte e Botânico foram os aprovados desde o início e ficam como estão; o Raio é o amarelo vivo/ciano da prancha (não a versão desbotada de um teste intermediário).
Físico × Não Elemental: Físico é cinza escuro fosco; Não Elemental é prateado brilhante com faixa de brilho — os dois não podem parecer a mesma cor. Sagrado é dourado (não bege/areia); Terra leva vermelho cobre + marrom; Trevas leva roxo + vinho escuro; Água leva roxo na base; Fogo leva amarelo + laranja vivo + vermelho.
Mana/Fluxo não é um elemento: o número usa a cor do elemento emprestado; sem elemento, usa o Não Elemental prateado.
Ainda A definir: fonte pixel definitiva, tamanho final, animação de subida/sumiço e tratamento de crítico/cura — a paleta, porém, já está fechada acima e não depende disso.

2.5 Status e reações universais

StatusRegra canônica
Queimadura (Burn)Dano mágico de Fogo no fim do turno do alvo, escala com o Poder Mágico de quem aplicou por último. Acúmulos até 30 [playtest]. Após causar dano, decai 20% (arredonda para baixo; 1 vira 0). Sem reaplicação por 3 turnos, expira.
Geada (Frost)Cada acúmulo −2% SPD (teto −20%). Aos 10, Congelamento. Sem reaplicação por 3 turnos, perde metade.
Congelamento (Freeze)Perde o próximo turno. Ataque Físico, de Terra ou de quebra de gelo contra congelado tem Crítico Garantido e estilhaça (Geada zera). Após descongelar/estilhaçar, imunidade a novo Freeze por 1 turno.
Melt (Derretimento)Gelo em alvo com Queimadura: cada cristal/golpe consome 1 Queimadura, causa dano não-elemental bônus e atrasa CTB em 10%. Fogo em alvo com Geada consome Geada na mesma proporção e causa dano bônus.
Molhado (Wet)Binário, 2 turnos, não acumula. Molhado+Gelo = Freeze instantâneo (consome Molhado). Molhado+Raio = Condutividade (ricochete +2 alvos, Eletrocussão −2 por impacto; consome Molhado ao fim da ação). Molhado+Fogo = Vaporização (dano não-elemental bônus + atraso CTB 10%; consome Molhado).
Veneno (Poison)Dano no início do turno: 0,5% do HP máximo por acúmulo, teto 25 (12,5%/turno). Dura 3 turnos, reaplicação renova; ao expirar, acúmulos zeram.
Enraizado (Rooted)2 turnos. Impede ações físicas corpo a corpo; magias funcionam. Fogo consome Enraizado e aplica +5 Queimadura. Gelo: se o alvo tiver 5+ Geada, congela na hora.
EletrocussãoContador 10 no alvo. Regra geral [Matheus, 13/12/2026]: todo dano de raio acelera a Eletrocussão de quem já está nesse estado — cada acerto elétrico reduz o contador em −1 (Molhado: −2). Dano de raio por si só não aplica Eletrocussão; aplicar é efeito específico da habilidade (ex.: Faísca Condutora, de 1 Mana, só causa dano e acelera um contador existente, sem aplicar um novo). Ao zerar: descarga em área (alvo + adjacentes), remove o contador. Reaplicar mantém o menor contador.
Cegueira (Blind)40% de chance de errar habilidades de alvo único, 2 turnos. Área/global não erra por Cegueira.
ComboCada acúmulo = +1 ataque básico ao executar ataque básico, na mesma ação. Acúmulos de Combo duram 2 turnos e são consumidos ao atacar; teto de básicos extras por ação: 5 [playtest]. Básicos extras aplicam efeitos de “ataques básicos aplicam X”, mas não geram novo Combo nem disparam perseguição outra vez.
Tensão MuscularMáx. 10 cargas; cada uma +3% Dano Físico e +2% Vampirismo Físico. Ganha 1 por evento de perda de HP (custo ou acerto inimigo), no máximo 1 por ação inimiga e 1 por custo pago [playtest]. Decai 1 no fim do turno se não ganhou carga naquele turno.
HarmoniaNão acumula, renova. −1 no custo de Mana da próxima habilidade de Mana, mínimo 1; não reduz custo em HP nem gasto opcional do Fluxo abaixo de 1. Expira no fim do próximo turno do detentor.
MoedasVer 2.3.
Marca BotânicaUma por batalha; Plantas priorizam o alvo marcado. Nova marca substitui a antiga.

2.6 Lista fechada de debuffs aleatórios (Sombras e afins)
Sorteio sem repetição na mesma aplicação; se o alvo já tiver o debuff sorteado, renova a duração (não dobra o efeito). Duração padrão 2 turnos. Fora da lista: Fraqueza, Vulnerabilidade, Molhado, Eletrocussão e Freeze (específicos demais para sorteio).

DEF Down — −20% Defesa Física.
RES Down — −20% Resistência Mágica.
ATK Down — −20% dano físico causado.
MAG Down — −20% dano mágico causado.
SPD Down — −15% SPD.
Cegueira — 40% de errar alvo único.
Veneno — +2 acúmulos (duração do Veneno segue a regra dele).
Enraizado — 2 turnos.
Contagem de debuffs: contam tipos ativos, não acúmulos (GDD §33). Queimadura, Geada, Veneno, Molhado, Eletrocussão, Cegueira, Enraizado, Fraqueza, Vulnerabilidade e os Down contam como 1 tipo cada para Sombras/Aura de Penumbra.
Sombras [Matheus]: +10% de dano de Trevas por tipo de debuff ativo no alvo no impacto, teto +50% [teto é playtest]. A passiva Aura de Penumbra prolonga +1 turno os debuffs que já estavam no alvo antes da ação, uma vez por ação, em cada alvo atingido; o “+25% de chance” vira: efeitos probabilísticos de aplicar debuff do usuário ganham +25 pontos percentuais, e aplicações garantidas têm 25% de chance de +1 debuff extra [playtest].

2.7 Buffs aleatórios (Resiliência e afins)
Sorteio sem repetição na mesma concessão, duração 2 turnos: ATK Up +20% dano físico; MAG Up +20% dano mágico; DEF Up +20% defesa; SPD Up +15%; Crit Up +15% chance crítica; Vampirismo 10% do dano físico vira cura; Regen 5% HP máximo no início do turno. Buff nomeado igual renova, não soma, salvo indicação contrária.
2.8 Campos, zonas, invocações e parceiro — coexistência

Campo de Batalha (Marés e variantes): 1 por vez; novo Campo desfaz o anterior. Duração em turnos do próprio Campo, que tem SPD 100 e tick próprio na CTB. O efeito-base do Campo de Maré (reaplicar Molhado / dano leve + atraso 5% em quem já está Molhado) vale em todos os Campos das Marés, somado ao efeito especial da variante, salvo indicação contrária.
Spotlight (Renovação) é zona localizada, não Campo: coexiste com o Campo. Máximo 1 Spotlight por lado; novo substitui o do mesmo lado. Exceções escritas: Renovação+Sombras (1 por lado) e Alvorada Eterna (global, substitui todos).
Constructos: sem iniciativa; agem na entrada, quando ativados por ataque básico aliado (consome o básico e 1 Hit; usuário da Fundação restaura 1 Hit em vez de gastar) e ao serem destruídos. Máx. 2 (4 com Megalito). Alvo da reação é automático, nunca manual. Constructo não ativa Constructo.
Plantas: HP próprio, iniciativa própria na CTB, máx. 3 (6 com Jardim Selvagem). Substituir planta no limite: a nova age imediatamente e adianta as outras em 10% CTB.
Teto de invocações aliadas: Constructos + Plantas ≤ 5 em batalha normal [playtest]; exceções A+A elevam o teto do seu tipo, mas o total nunca passa de 7.
Parceiro de Dança [Matheus]: definido no início da batalha se o usuário tiver Vínculo Primário ou Secundário. Troca é ação livre custo 0, 1 vez por turno do usuário, sem perder o turno, só de novo no próximo turno dele. Se o parceiro cair, um aliado vivo aleatório vira parceiro temporário até o turno do usuário, quando ele escolhe pela habilidade de custo 0. Um aliado só pode ser parceiro de um usuário por vez; se dois usuários de Vínculo escolherem o mesmo, o segundo escolhe outro. Passo Sincronizado (+15% SPD) vale para usuário e parceiro enquanto o vínculo estiver ativo.
Anti-loop (GDD §32): perseguição, coordenado, contra-ataque e reação de invocação disparam no máximo 1 vez por aliado por ação; coordenado não dispara outro coordenado; ricochete não atinge o mesmo alvo duas vezes na mesma ação salvo indicação contrária; repetições por abate têm teto escrito na habilidade; tick de Campo/Spotlight ocorre 1 vez por turno do Campo/zona.

2.9 Terminologia única
Eletrocussão (nunca “Electrocute”); Queimadura (Burn); Geada (Frost) e Congelamento (Freeze); Molhado (Wet); Veneno (Poison); Enraizado (Rooted); Cegueira (Blind); Sagrado (Holy); Trevas; Parceiro de Dança (não “Parceiro de Combate”); nome principal da habilidade primeiro, apelido entre parênteses.
Elementos do jogo
11 tipos de dano: Fogo, Gelo, Raio, Água, Terra, Botânico, Sagrado, Trevas, Físico, Não Elemental (dano mágico não elemental — Mana/Fluxo não é elemento próprio, pega o elemento dos outros) e Sorte. Cada Legado tem um tipo/identidade (aba Legados) e um selo pequeno de cor própria (Físico cinza escuro, Não Elemental prateado, Terra cobre, Sagrado dourado, Sorte trevo e fundo coloridos). Fraquezas naturais entre tipos: seção 2.4 acima (vale por enquanto). Fraqueza a X = +25% de dano daquele elemento por 2 turnos (decisão de Matheus); até 2 Fraquezas elementais diferentes coexistem, reaplicar a mesma renova. Fraqueza Física e Fraqueza a Dano Crítico são vulnerabilidades específicas separadas. Vulnerabilidade Mágica/Física: +25% do dano daquele tipo por 2 turnos, não acumula (exceção: Fluxo+Fluxo, +50%).
Reações universais completas (Queimadura, Geada→Congelamento, Melt, Molhado+ Gelo/Raio/Fogo, Veneno, Enraizado, Eletrocussão, Cegueira) e as listas fechadas de buffs/debuffs aleatórios estão nas regras globais acima — são parte do ecossistema universal: jogadores e inimigos produzem e exploram as mesmas reações.

---

## Aba: Personagens

Personagens
Quatro protagonistas modernos e comuns. A arte padrão (roupa original de cada um) é usada no menu de seleção; em combate, a carta mostra o personagem representado pelo Legado Primário equipado, com o símbolo do Secundário menor no canto. Os quatro têm a mesma moldura/altura, pés alinhados — padronização exigida por Matheus após notar diferença de dimensão entre Ren e os demais no tracker; as artes originais ficam intactas, a padronização é de apresentação.

Ren — padrão
Leo — padrão
Melody — padrão
Serah — padrão

Ren — observador fascinado pelo futuro
Legado inicial: Atitude (Futurista/Cyberpunk, Raio em Cadeia). Sequência de liberação: Atitude → Renovação → Marés (Matheus registrou dúvida se os do Ren combinam).
Cerca de 30 anos, loiro-claro, sem barba. Trabalha com design de sites; gosta de música, videogames e dança; conhece muitas referências de jogos.
Fascinado pela estética cyberpunk: imagina um futuro com carros voadores, cidades mais sujas e grandes corporações dominantes — e presta atenção a qualquer sinal de que esse futuro esteja se concretizando.
Visual: silhueta ágil, angulosa e marcante; cabelo loiro-claro radical, pontudo e despenteado (tranças como detalhe opcional, sempre sem barba); jaqueta tecnológica preta em camadas, gola alta, recortes vermelhos, fivelas e tiras funcionais. Alguém que acompanha tecnologia e cultura gamer, não necessariamente um hacker profissional.
Referências de energia/silhueta (não copiar designs): Cloud Strife, Hugo Vlad, Kaiser (Blue Lock), Ren (Persona 5).
Não confirmado: olhos azuis, 1,78 m e etiqueta “Hacker/Operador” da prancha visual são propostas, não cânone.
Padrão aprovado: moletom azul oceano (vermelho só no bolso/cordões), camiseta branca de gola vermelha, jeans 3/4 azul escuro, tênis branco/vermelho sem amarelo, mochila pequena.
Leo — força, disciplina e reconstrução
Legado inicial: Resiliência (Musculação, No Pain, No Gain). Sequência: Resiliência → Fundação → Cultivo.
Irmão gêmeo de Ren; loiro-claro, com barba, corpo extremamente musculoso (referência de constituição: fisiculturista como CBum) — mas nas artes, atlético/realista, não fisiculturista exagerado: mistura de Glenn Lodbrok (FFVII) com músculos e barba, sem exageros.
Interessa-se por fitness e por viver de modo saudável e equilibrado. O projeto de academia dele faliu; hoje trabalha ocasionalmente como ajudante em serviços de construção para uma amiga. Gosta de passar tempo na praia.
Visual: silhueta muito ampla e musculosa, ombros grandes, braços volumosos — contraste imediato com Ren. Cabelo loiro-claro curto ou raspado nas laterais; barba como elemento de reconhecimento. Roupa utilitária, tiras/fivelas de trabalho, luvas. Protetor e disciplinado, sem virar militar automaticamente.
Referências: Glenn Lodbrok e Munehisa Iwai, tratamento mais anime/Persona 5.
Não confirmado: olhos azuis, 1,92 m, tatuagens, etiqueta “Lutador/Construtor”.
Padrão aprovado: camisa rosa bebê aberta (bolso/gola rosa mais escuro), camiseta branca com óculos na gola, jeans azul claro, tênis branco, rosto pixelizado do fitness (o correto para Matheus).
Melody — elegância analítica
Legado inicial: Resoluto (Inverno, Cristais de Gelo — Geada/Freeze). Sequência: Resoluto → Fortuna → Vínculo.
Centrada, objetiva, inteligente, prestativa e observadora; percebe conexões, interpreta situações e encontra soluções. Fascinada por moda e pelo mundo corporativo, sem deixar de aproveitar a vida.
Visual: cabelo completamente branco, liso e comprido; olhos azulados; postura controlada; expressão inteligente e atenta. Casaco branco bem estruturado sobre base preta, acessórios discretos, acabamentos frios/prateados. Elegante sem ser distante ou sem emoções.
Nas artes: mesmo traço/proporção dos outros três, altura do grupo, corpo levemente mais fino, cabeça menor, sem casaco maior que ela.
Referências: Weiss Schnee, Tifa Lockhart, Aerith, Nihilux (Honkai: Star Rail) — combinar traços gerais, sem reproduzir rostos/roupas/silhuetas.
Não confirmado: 25 anos, 1,70 m, etiqueta “Suporte/Estratégia”; investigação do Legadogismo é hipótese.
Padrão aprovado: blazer branco curto, top preto, calça preta lisa, botas pretas, óculos.
Serah — determinação que não se cala
Legado inicial: Rebeldia (Roqueiro, Bola de Fogo). Sequência: Rebeldia → Sombras → Fluxo.
Cabeça-quente, irritadiça, impulsiva e facilmente provocável; ao mesmo tempo determinada, corajosa e movida por forte senso de justiça. Age antes de pensar, mas não abandona o que acredita ser certo.
Ficha enviada por Matheus: “A Voz da Justiça”, infiltradora/executora independente, 22 anos, 1,68 m, cabelo ruivo selvagem em rabo de cavalo alto com mechas amarelas, olhos castanho-dourado, pele morena, sardas, roupa tática preta com detalhes amarelos (crop top, calça com bolsos e detalhes amarelos, luvas, botas), gargantilha, tatuagem de chama na barriga, lâmina oculta Kitsune, origem Cidade Baixa — Setor 7. Paleta: vermelho brasa, preto ônix, amarelo relâmpago, cinza grafite, pele sol.
Adulta (22), nunca criança nas artes. Padrão clean aprovado em 11/12/2026; versões dela uma a uma no novo estilo, não em lote/recolor.
Referências: Ann Takamaki e Jean Grey (filmes X-Men).
Não confirmado: passado no Legadogismo (hipótese); etiqueta “Caçadora/Furtiva” da prancha.
Padrão aprovado: cropped preto, jaqueta oversized preta/amarela caída, cargo larga preta com fitas amarelas, botas plataforma, gargantilha.

Sprites e uso das artes
Seleção de personagem: arte padrão (roupa original) de cada um.
Combate: carta grande de cada personagem com a arte do Legado Primário equipado; símbolo do Primário em destaque e do Secundário menor; nome, barra de HP e esferas de Mana (aba Protótipos e HUD).
Qualquer personagem pode usar o Legado de outro — por isso cada Legado tem roupa dos 4. A roupa tem que condizer com o Legado equipado.
Estilo de arte: pixel art detalhada estilo River City Girls/Scott Pilgrim (escolhido: “Estilo 8, Scott Pilgrim neon”), proporção adulta e alto detalhamento tipo Rinotuna como referência de qualidade — nunca “chibi”, nunca quadrados/letras simples.
Rosto sempre no padrão sprite pixel do original, mesmo tom — nada de rosto liso desenhado; na dúvida, comparar com o original ao lado. Fundo liso nos arquivos, sem detalhes.
Clean sem perder personalidade; roupa vestida (não caída nos ombros) quando Matheus pedir; paleta do Legado é lei; detalhe extra “para completar” costuma ser exagero. Referência é inspiração, nunca cópia literal de objetos/personagens.
Animação frame a frame dos avatares: pausada em 09/12/2026 (movimento “elástico” squash & stretch não é o que Matheus quer; frames seriam desenvolvidos depois). Não reabrir sem ele pedir. Animação de combate desejada: frame a frame verdadeira, não vídeo gerado por IA sobre a arte.
A definir: sprites de exploração/point-and-click, retratos de diálogo, animações idle/ataque/dano/morte por Legado, e a arte de combate em tela cheia estilo “carta do Legado + título grande da habilidade” (a arte de combate do Leo — Musculação/Resiliência, No Pain, No Gain — é a favorita/padrão de Matheus como referência: ação em tela cheia, HUD com classe/Legado/HP/buff, carta do Legado, cenário detalhado e título grande da habilidade).

Sequência de liberação (lógica de complexidade e lore)
Personagem1º Legado (inicial)2º Legado3º Legado
RenAtitudeRenovaçãoMarés (com dúvida de Matheus)
LeoResiliênciaFundaçãoCultivo
MelodyResolutoFortunaVínculo
SerahRebeldiaSombrasFluxo
Daí as três fases/tiers: Fase 1 Atitude, Resiliência, Resoluto, Rebeldia · Fase 2 Fundação, Sombras, Renovação, Fortuna · Fase 3 Cultivo, Vínculo, Marés, Fluxo. É também a base dos capítulos 1–3 planejados.

---

## Aba: Legados

Legados — os 12, com roupas, símbolo, passiva, mutável e 144 ressonâncias
Cada Legado abaixo traz: roupas dos 4 personagens + símbolo, elemento, paleta/visual, passiva fixa, habilidade mutável (custo 3; exceções: Resiliência 30% HP, Fluxo opcional, Rebeldia 6) e as 12 ressonâncias ordenadas como Primário (11 pares + A+A) — descrição canônica única do compêndio coeso de 11/12/2026. Números marcados [playtest] são proposta de balanceamento; [Matheus] é decisão dele. Ao fim de cada Legado, a tabela de habilidades por custo de Mana 1–5 (3 = mutável; 1/2/4/5 imutáveis), com campo de ícone e animação de cada habilidade. A Fase 1 está completa — Atitude, Resiliência, Resoluto e Rebeldia fechados em 13/12/2026 (Rebeldia com custos dobrados 2/4/6/8/10); os outros 8 estão a definir. Na tabela de cada Legado, a descrição da habilidade fica à frente/ao lado do ícone.

 AtitudeFase 1 · Futurista/Cyberpunk (inicial de Ren)Roupas 4/4 + símbolo · Habilidades 1–5 e ícones definidos
 
 RenLeoMelodySerahSímbolo
 
Elemento: Raio/Plasma. Identidade [Matheus]: aplicar o debuff de Eletrocussão, dano de raio e aceleração de CTB — as habilidades 1–5 foram desenhadas em volta disso, com prontidão como forma de aceleração (aba Gameplay, 2.1).
Paleta/visual: amarelo neon, azul neon, ciano, preto, azul-marinho, amarelo ovo, azul céu, branco; cyberpunk com LEDs, casaco pesado, gorro, tecnologia.
Passiva — Overclock Urbanita: ao critar com habilidade deste Legado ou zerar um contador de Eletrocussão, +10% SPD por 2 turnos, acumula até 3× (respeita o teto global de SPD).
Mutável — Raio em Cadeia, 3 Mana (era 2): dano elétrico no principal, ricochete de 70% em até 2 adjacentes, usuário +10% CTB, Eletrocussão no principal. Alvo Molhado ativa Condutividade (ricochete até 4, contador −2 por impacto). A forma base NÃO aplica Vulnerabilidade Mágica [confirmado por Matheus em 13/12/2026; o protótipo aplicava errado] — Vulnerabilidade Mágica vem só da combinação Atitude+Fluxo (Overdrive Eletromagnético, abaixo).
Ressonâncias:
+Resoluto — Impulso Supercondutor: Raio+Gelo, Eletrocussão e +2 Geada em todos os atingidos; principal congelado estilhaça com crítico e contador −3.
+Resiliência — Sobrecarga Cinética: Raio+Físico, Eletrocussão, usuário +15% CTB e +1 ataque básico extra revestido de plasma no principal.
+Cultivo — Arco Bioelétrico: Eletrocussão e +2 Veneno nos atingidos; alvo Enraizado sofre crítico de Raio e espalha seu Veneno aos conectados pelo ricochete.
+Fundação — Descarga de Grounding: Raio+Terra; se houver Constructo aliado, um ricochete final conecta nele e força a reação dele sem gastar Hit, 1× por ação [corrigido: original danificava e “adiantava turno” de algo sem iniciativa].
+Sombras — Raio de Plasma Negro: Raio+Trevas, Eletrocussão, 1 debuff aleatório em cada atingido, SPD Down −15%/2 turnos nos atingidos.
+Renovação — Arco Fotovoltaico: Raio+Sagrado e Eletrocussão nos inimigos; o ricochete cura aliados adjacentes ao principal em 40% do dano causado e aliados curados +5% CTB.
+Fortuna — Circuito de Alta Voltagem: +20% chance crítica; cada crítico reduz o contador de Eletrocussão do alvo em −2 adicional.
+Rebeldia — Solo de Plasma: Raio+Fogo, +3 Queimadura no principal e +1 nos ricochetes, Eletrocussão; Queimaduras já no alvo aumentam o dano elétrico em +1% cada (teto +30%).
+Marés — Tempestade Eletroaquarela: Raio+Água; aplica Molhado antes dos ricochetes e ativa Condutividade na hora, 1× por alvo por ação.
+Vínculo — Sincronia Elétrica: ricochete elétrico com Eletrocussão; usuário e parceiro +10% CTB; parceiro ataca sincronizado com Raio no principal.
+Fluxo — Overdrive Eletromagnético: gasto opcional 1–10; Vulnerabilidade Mágica +25%/2 turnos; ricochetes extras +1 a cada 3 Mana e avanço CTB do usuário +5% por faixa (1–4: +5%, 5–9: +10%, 10: todos os inimigos, contador −5 e equipe +15% CTB) [corrigido de +1 ricochete e +5% por ponto, que estourava a escala].
+Atitude (A+A) — Hipercarga: Raio devastador com ricochete em todos os inimigos, zera o contador de Eletrocussão do principal disparando a descarga, usuário +20% CTB e, se eliminar ao menos 1 inimigo, ganha um turno extra imediato.

 Habilidades por custo de Mana (1–5) — definidas e aprovadas em 13/12/2026
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Ícones aprovados: paleta do Legado (amarelo neon/ciano sobre fundo azul-marinho, borda ciano mantida), complexidade/qualidade do ícone subindo com o custo de Mana, sem exagero; sem escrita nenhuma — só o ícone (quantidade de Mana e nome ficam na tabela/descrição, nunca dentro nem embaixo do ícone; correção de Matheus em 13/12/2026, substituindo o rótulo anterior); o de 1 Mana é um símbolo de raio simples. Animação de cada habilidade ainda a definir.
 ManaHabilidadeÍconeAnimação
1Imutável Faísca Condutora — apenas dano de raio num alvo, sem aplicar Eletrocussão (barato demais para isso). Se o alvo já estiver eletrocutado, o dano acelera o contador, pela regra geral de que todo dano de raio acelera a Eletrocussão (aba Gameplay, 2.5).A definir
2Imutável Passo Voltaico — dano de raio num alvo, avanço de CTB do usuário e aplica Eletrocussão no alvo. (Valor exato do avanço: a balancear no playtest, dentro da escala de CTB da aba Gameplay.)A definir
3Mutável Raio em Cadeia — dano elétrico no principal, ricochete de 70% em até 2 adjacentes, usuário +10% CTB, Eletrocussão no principal. Alvo Molhado ativa Condutividade (ricochete até 4, contador −2 por impacto). Não aplica Vulnerabilidade Mágica na forma base — isso é só da combinação Atitude+Fluxo. É esta habilidade que a Ressonância A+B modifica.A definir
4Imutável Sobrecarga em Rede — atinge todos os inimigos eletrocutados ao mesmo tempo, consumindo as Eletrocussões para dano extra, e aumenta a prontidão do usuário em +10% para cada Eletrocussão consumida (prontidão = ponto onde a barra CTB recomeça após a ação; aba Gameplay, 2.1). Recompensa preparar o campo antes; sem preparo, é fraca de propósito.A definir
5Imutável Descarga Final — atinge todos os alvos com Eletrocussão com grande dano, zera a contagem de Eletrocussão de todos aplicando o efeito (a descarga) e então reaplica Eletrocussão nesses alvos, voltando a contagem a 10 — a reaplicação acontece após o fim do turno, para não haver perigo de loop. Aumenta a prontidão do time todo em +3% para cada Eletrocussão consumida dessa forma. É condicional ao preparo (só quem está eletrocutado), diferente do Fluxo, que atinge todos sem condição custando 10 — sem conflito de identidade.A definir
 
 ResiliênciaFase 1 · Musculação / Físico e Sacrifício de HP (inicial de Leo)Roupas 4/4 + símbolo · Habilidades 10–50% HP e ícones definidos
 
 RenLeoMelodySerahSímbolo
 
Elemento: Físico. Identidade: pagar HP em vez de Mana, Tensão Muscular, Combo, vampirismo.
Paleta/visual: branco, azul, vermelho; bodybuilder/gym urbano, regata de treino, faixas de pulso, joelheiras, cinto de levantamento, fones over-ear, roupas fitness.
Passiva — Sobrecarga Muscular & Metabolismo Anabólico: habilidades da Resiliência custam % do HP máximo ignorando escudos; Tensão Muscular conforme 2.5. Conversão: o usuário pode pagar outras habilidades de Mana com HP a 10% HP máximo por Mana (4 Mana = 40%; 10 Mana = 99%); Harmonia não reduz custo pago em HP.
Mutável — No Pain, No Gain, 30% HP máximo [Matheus], alvo único: 2 buffs aleatórios em si, Combo garantido por 2 turnos e ataque básico no alvo. Buffs elementais das ressonâncias duram 2 turnos e valem para básicos e básicos extras de Combo.
Ressonâncias (todas custam 30% HP máximo salvo a de Fluxo; todas somam o buff citado + Combo indicado ao efeito base):
+Atitude — Supino Elétrico: Elemento Raio (básicos +50% do dano base como Raio e Eletrocussão), +1 Combo, usuário +15% CTB [corrigido de “prontidão +30%”].
+Resoluto — Crio-Anabolismo: Elemento Gelo (básicos +50% como Gelo e +1 Geada), +1 Combo.
+Cultivo — Biomecânica Espinhosa: Mãos Venenosas (básicos 50% de +1 Veneno), +1 Combo.
+Fundação — Bastião Inabalável: Elemento Terra, Contra-ataque, Provoke (+50% de ser alvo, 2 turnos), escudo 20% HP máximo, +1 Combo. Contra-ataque 1× por ação inimiga, com básicos conforme Combo.
+Sombras — Culto Obscuro: Elemento Trevas, Curse Touch (básicos 50% de 1 debuff aleatório), +1 Combo.
+Renovação — Sacrifício Radiante: Elemento Sagrado, Blessed Touch (25% do dano dos básicos cura o aliado de menor HP), +1 Combo.
+Rebeldia — Fornalha Muscular: Elemento Fogo (básicos +50% como Fogo e +1 Queimadura garantida), +1 Combo.
+Marés — Impacto Hidráulico: Elemento Água (básicos +50% como Água e Molhado garantido; 20% de atraso CTB 10% no alvo), +1 Combo.
+Vínculo — Treino em Dupla: Vampirismo 15% e +2 Combo; parceiro recebe cópia dos mesmos buffs concedidos e persegue o mesmo alvo 1× por uso.
+Fluxo — Sobrecarga Energética: custo total opcional de 10% a 99% HP máximo (não é adicional); dano Físico massivo escalando com o gasto, Vulnerabilidade Física +25%/2 turnos, +5% chance crítica e +10% Dano Crítico a cada 10% HP gastos [correção da fórmula ambígua], Combo por faixa: 10–20% +1, 30–40% +2, 50–60% +3, 70–80% +4, 90% +5, 99% +5 e turno extra se eliminar [corrigido de +10 Combo].
+Fortuna — Aposta de Sangue: +25% chance crítica na ação, Crit Up +20% e Dano Crítico +50% por 2 turnos, +2 Combo.
+Resiliência (A+A) — Hipertrofia Absoluta: dano massivo no principal e 50% nos demais inimigos (principal não recebe o respingo), Pré Train por 2 turnos (Combo ganho dobra e básicos respingam 50% nos adjacentes), +2 Combo.

 Habilidades por custo de HP máximo (10%–50%)
 Conjunto fechado e aprovado por Matheus em 13/12/2026. A Resiliência paga HP em vez de Mana: os custos 1–5 viram 10%, 20%, 30%, 40% e 50% do HP máximo (conversão 1 Mana = 10% HP máximo), mantendo a mutável nos 30%. Ícones aprovados na paleta branco/azul/vermelho sobre fundo azul escuro (não branco), complexidade subindo com o custo, sem escrita nenhuma — só o ícone (custo e nome na descrição ao lado). Na tabela, a descrição fica à frente/ao lado de cada ícone.
 CustoHabilidade — descriçãoÍconeAnimação
10% HP máximoImutável Aquecimento — dano físico leve num alvo e ganha +1 Tensão Muscular. Barato, prepara o corpo.A definir
20% HP máximoImutável Série Pesada — dano físico num alvo e Combo +1. Começa a encadear ataques básicos.A definir
30% HP máximoMutável No Pain, No Gain — 2 buffs aleatórios em si, Combo garantido por 2 turnos e ataque básico no alvo. É esta habilidade que a Ressonância A+B modifica.A definir
40% HP máximoImutável Falha Muscular — dano físico pesado que cresce com a Tensão acumulada: +5% de dano por acúmulo de Tensão Muscular, sem consumir as cargas. Recompensa apanhar/pagar HP antes.A definir
50% HP máximoImutável Corpo no Limite — consome todos os acúmulos de Tensão Muscular, cada acúmulo consumido aumenta o dano da habilidade em +10%; dano físico massivo num alvo. O HP pago não volta (sacrifício continua sacrifício — nada de recuperar tudo no instante seguinte): em vez disso, ganha escudo igual à metade do HP pago, Contra-ataque por 2 turnos e buff de roubo de vida por 2 turnos.A definir
 
 ResolutoFase 1 · Inverno / Gelo (inicial de Melody)Roupas 4/4 + símbolo · Habilidades 1–5 Mana e ícones definidos
 
 RenLeoMelodySerahSímbolo
 
Elemento: Gelo. Identidade: Geada→Freeze, escudos, Melt.
Paleta/visual: azul, azul claro, ciano, branco, roxo e rosa claro; inverno pesado, parka tecnológica, cachecol, luvas, ushanka/abafadores, botas, óculos de ski coloridos.
Passiva — Frio Persistente: ao aplicar Freeze, ganha escudo de 10% HP máximo/2 turnos (renova).
Mutável — Cristais de Gelo, 3 Mana (era 2): 2 cristais, mesmo alvo ou distintos, cada um dano de Gelo e +2 Geada [subiu de +1 para compensar o custo 3]. Melt por cristal conforme 2.5.
Ressonâncias:
+Atitude — Supercondutor Congelante: Gelo+Raio, +2 Geada e Eletrocussão; o Raio conduz entre inimigos com Geada, aplicando SPD Down −15%/2 turnos nos adjacentes conduzidos.
+Resiliência — Impacto Glacial: Gelo+Físico, cristais com +2 Geada cada e +1 ataque básico no último alvo, Crítico Garantido contra congelado.
+Cultivo — Geada Botânica: além dos cristais, 2 cristais púrpura com +1 Veneno cada; alvo Enraizado com 5+ Geada congela na hora.
+Fundação — Bastião de Permafrost: Gelo+Terra, além dos cristais, 2 disparos de Terra nos mesmos alvos escolhidos.
+Sombras — Geada Negra: Gelo+Trevas, cada cristal +3 Geada no total e 1 debuff aleatório; se congelar, drena 10% do HP atual do alvo e cura o usuário no mesmo valor.
+Renovação — Luz de Aurora: em inimigos, Gelo+Sagrado e +2 Geada por cristal; em aliado, Cristal Purificador remove 1 debuff e aplica Regen 10% HP/2 turnos.
+Fortuna — Cristal de Diamante: +20% chance crítica; cristal crítico aplica +4 Geada em vez de +2; abate de alvo congelado por esta ação gera +1 Moeda.
+Rebeldia — Chama Faminta: Gelo+Fogo, cristais de gelo e 2 cristais flamejantes com +1 Queimadura cada; Melt ativo; congelado estilhaça com Crítico Garantido.
+Marés — Mar Congelante: Gelo+Água, além dos cristais, 2 disparos de Água que aplicam Molhado (Molhado+Gelo pode congelar, consumindo Molhado).
+Vínculo — Dueto Glacial: cristais com +2 Geada cada e o parceiro ataca sincronizado com Gelo aplicando +2 Geada, parceiro +10% CTB.
+Fluxo — Overdrive Congelante: gasto opcional 1–10; Vulnerabilidade Mágica +25%/2 turnos; Geada total +2/+3/+5 por faixa além dos cristais; em 10 Mana, principal congela (respeita imunidade pós-Freeze: se imune, +5 Geada) e todos os inimigos +3 Geada.
+Resoluto (A+A) — Zero Absoluto: +4 cristais extras (total 6), cada cristal +3 Geada; se o principal congelar, explosão congelante atrasa todos os inimigos em 15% CTB.

 Habilidades por custo de Mana (1–5)
 Conjunto fechado e aprovado por Matheus em 13/12/2026. Identidade: Geada rumo ao Congelamento, escudos e Melt. Ícones aprovados na paleta do Legado (azul, azul claro, ciano, branco, roxo e rosa claro) sobre fundo azul-marinho com borda ciano, no mesmo estilo limpo dos ícones da Atitude, complexidade subindo com o custo sem exagero, sem escrita nenhuma — só o ícone. Na tabela, a descrição fica à frente/ao lado de cada ícone. Coerência custo/recompensa registrada: 3 Mana entrega +4 Geada concentrada (2 cristais de +2); 4 Mana entrega +2 Geada em todos — paga-se mais para espalhar, não para concentrar.
 ManaHabilidade — descriçãoÍconeAnimação
1 ManaImutável Lasca de Gelo — dano de Gelo leve num alvo e +1 Geada. Barata, começa a esfriar o alvo.A definir
2 ManaImutável Muralha Fria — escudo de 15% do HP máximo por 2 turnos num aliado; inimigo que atacar o aliado protegido com ataque direto enquanto o escudo durar recebe +2 Geada, uma vez por atacante. Defesa que pune. Nota de Matheus (13/12/2026): ele planejava a Fundação (Construtor) baseada em escudo; como o Resoluto já tem a Muralha Fria, a Fundação pode ser baseada em defesa em vez de escudo — decidir quando chegar a vez dela, para não repetir.A definir
3 ManaMutável Cristais de Gelo — 2 cristais, mesmo alvo ou distintos, cada um com dano de Gelo e +2 Geada (total +4 Geada se concentrarem num alvo). Melt por cristal conforme 2.5. É esta habilidade que a Ressonância A+B modifica.A definir
4 ManaImutável Nevasca Dirigida — dano de Gelo em todos os inimigos e +2 Geada em cada um. Sem atraso de prontidão direto: a Geada já reduz SPD (−2% por acúmulo), então o controle continua pelo frio, sem pisar nas Marés (o Legado do atraso de CTB) nem no Melt.A definir
5 ManaImutável Sentença Glacial — assinatura do Legado (renomeada para não colidir com o A+A Zero Absoluto): congela o alvo principal na hora se ele tiver 5+ Geada (respeitando a imunidade pós-Freeze); se tiver menos de 5 Geada ou estiver imune, aplica +5 Geada em vez de congelar. Espalha metade da Geada do alvo principal para os adjacentes. Você escolhe quem para de jogar — mas precisa preparar o alvo com Geada antes.A definir
 
 RebeldiaFase 1 · Roqueiro / Fogo (inicial de Serah)Roupas 4/4 + símbolo · Habilidades 2–10 Mana e ícones definidos · Fase 1 completa
 
 RenLeoMelodySerahSímbolo
 
Elemento: Fogo. Identidade: acumular Queimadura e explodir em burst.
Paleta/visual: vermelho, vinho, laranja, preto e amarelo; roqueiro urbano, jaqueta de couro, tachas, amplificadores e chamas.
Passiva — Alto Rendimento: +50% de Dano Mágico de Fogo. Todos os custos de Mana da Rebeldia dobram [Matheus, 13/12/2026]: a escala base 1/2/3/4/5 vira 2/4/6/8/10 de Mana gastos, inclusive a mutável (6) — substitui a correção anterior de que a mutável já estava precificada em 3. A compensação pelo custo dobrado é o multiplicador de dano maior (o +50% da passiva; ajuste fino em playtest).
Mutável — Bola de Fogo (Solo de Chama), 6 Mana (base 3, dobrado), alvo único: dano mágico de Fogo e +3 Queimadura. Combustão Espontânea: +1% de dano de Fogo por Queimadura já no alvo no impacto, sem consumir acúmulos.
Ressonâncias (todas custam 6 de Mana, o custo dobrado da mutável, salvo a de Fluxo):
+Resoluto — Chama Faminta: Fogo+Gelo, +3 Queimadura e +3 Geada; se congelado, estilhaça com Crítico Garantido e espalha a Geada restante aos adjacentes.
+Atitude — Solo de Plasma: Fogo+Raio, principal + até 2 adjacentes; +3 Queimadura no principal, +1 nos adjacentes, Eletrocussão em todos os atingidos.
+Resiliência — Impacto Incandescente: Fogo+Físico, +3 Queimadura e +1 ataque básico extra que aplica +1 Queimadura.
+Cultivo — Fogo Púrpura: +3 Queimadura e +2 Veneno; se Enraizado, consome Enraizado e aplica +5 Queimadura adicionais.
+Fundação — Fornalha Sísmica: Fogo+Terra, +3 Queimadura; se houver Constructo aliado, ativa a reação dele sem gastar Hit, no inimigo de menor HP.
+Sombras — Chamas Negras: Trevas+Fogo, +6 Queimadura e 2 debuffs aleatórios; se eliminar, transfere 50% das Queimaduras do alvo aos adjacentes.
+Renovação — Chama Sagrada: em inimigo, Fogo+Sagrado e +3 Queimadura; em aliado, remove 1 debuff, cura pela potência do dano-base e aplica Regen 2 turnos.
+Fortuna — Chama Voraz: +20% chance crítica; +3 Queimadura (+6 se crítico). Se eliminar, repete no próximo inimigo pagando 2 Mana por repetição, máx. 2 repetições [playtest; original repetia até acabar a Mana — a confirmar se a repetição também dobra para 4 após a regra dos custos dobrados].
+Marés — Calor das Marés: todos os inimigos, Fogo+Água; quem já está Molhado sofre Vaporização e atraso CTB 10%; depois aplica +3 Queimadura e Molhado em todos.
+Vínculo — Solo em Dupla: +3 Queimadura e o Parceiro de Dança ataca sincronizado no mesmo alvo aplicando +3 Queimadura adicionais.
+Fluxo — Overdrive Incandescente: gasto opcional 1–10 Mana (substitui o custo); Vulnerabilidade Mágica +25%/2 turnos; Queimadura +2/+3/+5 por faixa, somada aos +3 base só na faixa 10 [playtest para não duplicar a escala antiga de +1/Mana]; em 10 Mana, Burst: consome todas as Queimaduras do alvo causando dano imediato proporcional aos acúmulos. A confirmar após a regra dos custos dobrados: o gasto opcional do Fluxo continua 1–10 substituindo o custo de 6, ou também dobra?
+Rebeldia (A+A) — Supernova: principal + adjacentes, dano massivo e +10 Queimadura no principal; se o principal tiver 20+ Queimaduras após isso, repete o golpe uma vez sem custo.

 Habilidades por custo de Mana dobrado (2–10) — definidas e aprovadas em 13/12/2026 · Fase 1 completa
 Conjunto fechado e aprovado por Matheus em 13/12/2026, fechando a Fase 1 (Atitude, Resiliência, Resoluto e Rebeldia). Identidade: acumular Queimadura e explodir em burst. Todos os custos dobram: base 1/2/3/4/5 = 2/4/6/8/10 de Mana gastos, inclusive a mutável; compensa no multiplicador de dano (passiva +50% de Dano Mágico de Fogo). Ícones aprovados (aprovados na folha v13 e separados em arquivos individuais, sem os textos extras e sem o rodapé): evolução visual de chama — Fagulha simples, parede de chamas do Incêndio, Bola de Fogo grande, Combustão Controlada detalhada, Nova Flare imponente — na paleta vermelho/vinho/laranja/amarelo sobre fundo escuro, borda laranja, sem escrita nenhuma — só o ícone. Nomes corrigidos a pedido de Matheus: o segundo é só Incêndio (sem guitarra/Riff) e o último é Nova Flare (sem guitarra nem coroa). Na tabela, a descrição fica à frente/ao lado de cada ícone.
 Mana gastaHabilidade — descriçãoÍconeAnimação
2 Mana(base 1)Imutável Fagulha Rebelde — dano de Fogo num alvo e +1 Queimadura. Entrada barata (para a Rebeldia) no acúmulo de Queimadura. Ícone é chama de fogo simples, não raio.A definir
4 Mana(base 2)Imutável Incêndio — dano de Fogo no alvo principal e nos adjacentes, +2 Queimadura no principal. Espalha o fogo pela formação. (Renomeada de Riff Incendiário para afastar da visão de guitarra.)A definir
6 Mana(base 3)Mutável Bola de Fogo (Solo de Chama) — dano mágico de Fogo num alvo e +3 Queimadura. Combustão Espontânea: +1% de dano de Fogo por Queimadura já no alvo no impacto, sem consumir acúmulos. É esta habilidade que a Ressonância A+B modifica (ressonâncias da Rebeldia custam 6).A definir
8 Mana(base 4)Imutável Combustão Controlada — consome metade das Queimaduras do alvo para dano imediato proporcional aos acúmulos consumidos. O jogador decide quando explodir o acúmulo em vez de esperar o dano contínuo.A definir
10 Mana(base 5)Imutável Nova Flare — assinatura da Rebeldia: consome todas as Queimaduras de todos os inimigos, causando dano massivo proporcional aos acúmulos consumidos em cada um, e o usuário ganha +0,1% de dano permanente durante toda a run por acúmulo de Queimadura consumido [Matheus, 13/12/2026 — valor fechado em 0,1%, não 1%, porque acumular deve continuar difícil; teto do bônus a balancear em playtest]. Cada Nova Flare deixa o usuário permanentemente mais forte na run.A definir
 
 FundaçãoFase 2 · Construtor / TerraRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: Terra. Identidade: Constructos com Hits, escudos, retaliação sísmica, mitigação.
Paleta/visual: cinza concreto, marrom terra, amarelo de sinalização, laranja, preto industrial, branco e azul; capacete/colete refletivo, botas, luvas, cinturão de ferramentas.
Passiva — Estrutura Inabalável: ao invocar ou ativar um Constructo, ganha escudo de 10% HP máximo/2 turnos (renova, não soma consigo mesma). Ataque básico do usuário da Fundação num Constructo restaura 1 Hit e força a reação.
Mutável — Erguer Constructo, 3 Mana (era 2; ajustado à regra mutável=3): invoca Constructo de Terra com 3 Hits, máx. 2. Entrada: dano de Terra em todos os inimigos. Ativação: Onda de Choque Sísmica no inimigo de menor HP. Destruição: dano de Terra em todos + escudo 10% HP máximo em todos os aliados. Passiva do Constructo base: aliados +20% Defesa e +50% dano de Terra enquanto ele estiver em campo (não soma com outro Constructo base).
Ressonâncias (cada uma invoca a variante citada; entrada/ativação/destruição seguem o padrão acima com o elemento e o efeito listados; alvo automático):
+Atitude — Descarga de Grounding: Constructo Eletrificado; entrada/ativação: Terra no alvo aleatório (prioriza centro) + Raio e Eletrocussão nos adjacentes. Destruição: Raio+Terra em todos, Eletrocussão em todos, aliados +10% CTB. Passiva: dano de Raio recebido restaura 1 Hit e contra-ataca até 2 inimigos com Raio+Eletrocussão, 1 gatilho por ação; aos 6 gatilhos, autodestrói.
+Resoluto — Bastião de Permafrost: Constructo Glacial com 4 Hits; entrada/ativação: Terra+Gelo no inimigo de maior HP atual e +2 Geada. Destruição: Gelo+Terra em todos e +3 Geada. Passiva: imune a dano de Gelo; golpe de Gelo recebido ativa a reação sem perder Hit; Geada acumulada nele aumenta seu dano e, aos 10, explode em área, perde 1 Hit e aplica +4 Geada em todos.
+Resiliência — Bunker Cinético: Constructo Blindado; entrada: Físico+Terra em alvo aleatório, escudo 15% HP máximo e Contra-ataque 2 turnos no usuário. Ativação: ataca o último inimigo que agiu, escudo 15% e Contra-ataque 2 turnos no aliado de menor HP. Destruição: ATK Up, Contra-ataque e Vampirismo 10% por 2 turnos em todos os aliados. Passiva: perseguição aliada faz o Constructo atacar o mesmo alvo 1×/rodada; aliados sofrem −20% de dano enquanto ele estiver ativo (não soma com outra redução igual).
+Cultivo — Flora Rizo-Estrutural: Constructo Enraizado; entrada/ativação: Terra+Não-elemental no inimigo de maior HP máximo, +1 Veneno, 35% Enraizado; na entrada, Plantas aliadas perseguem esse alvo uma vez. Se quem ativou for do Cultivo, Plantas priorizam esse alvo (sem ataque extra). Destruição: Terra+Não-elemental em todos, +2 Veneno, Plantas +20% CTB [corrigido de “100%”]. Passiva: no turno de cada Planta aliada, ela ganha ATK/SPD/DEF Up por 1 turno.
+Sombras — Monólito Abissal: Constructo Sombrio; entrada: remove 1 debuff de cada aliado e guarda nele. Ativação: transfere os debuffs guardados ao inimigo de maior HP atual, sem duplicar duração/acúmulos. Destruição: remove até 2 debuffs de cada aliado, aplica-os em todos os inimigos e causa Trevas+Terra em todos. Passiva: no início do turno de cada aliado, absorve 1 debuff dele se puder.
+Renovação — Santuário Radiante: Constructo de Luz; entrada: Sagrado+Terra no inimigo de menor HP e cura 25% HP máximo em todos os aliados. Ativação: idem no menor HP inimigo, cura e remove 1 debuff do aliado de menor HP. Destruição: Sagrado+Terra em todos, cura 40% e remove 2 debuffs de cada aliado. Passiva: cura recebida compartilha 35% com a equipe e restaura 1 Hit, máx. 1 Hit por evento de cura, sem recursão.
+Fortuna — Cofre de Diamante: Constructo Cofre; entrada/ativação: Terra em todos os inimigos com +20% chance crítica. Passiva: aliados +20% chance crítica enquanto ativo; crítico aliado gera 1 Moeda de combate (respeita o teto de 10/batalha) e +20% Dano Crítico por 2 turnos em quem critou (renova). Destruição: dano de Terra +1% por Moeda gerada por ele nesta batalha.
+Rebeldia — Fornalha Sísmica: Constructo Vulcânico; entrada/ativação: Terra+Fogo e +3 Queimadura no inimigo de menor HP. Passiva: armazena Queimaduras recebidas; +1% dano por acúmulo armazenado; a cada 25 armazenadas, golpe de Fogo em todos com +3 Queimadura. Destruição: dano pesado Terra+Fogo no inimigo de maior HP atual e transfere as Queimaduras armazenadas para ele.
+Marés — Barreira Hidráulica: Constructo Aquático; entrada/ativação: Terra+Água em todos e Molhado; quem já estava Molhado sofre atraso CTB 10%. Destruição: idem com atraso 20% em quem já estava Molhado. Passiva: efeitos de avanço/atraso de CTB da equipe aliada são +25% mais fortes [corrigido de 75%, playtest], sem passar do teto supremo de 20% por efeito.
+Vínculo — Constructo Simbiótico: entrada: Terra em todos e usuário+parceiro +15% CTB [corrigido de 100%]. Ativação: Terra em todos e parceiro +10% CTB; se quem ativou foi o Parceiro de Dança, impacto duplo e usuário+parceiro +10% CTB, 1× por ação do parceiro. Destruição: Terra em todos, usuário+parceiro +15% CTB e ATK/SPD/DEF Up 2 turnos. Passiva: perseguição/retaliação do parceiro faz o Constructo atacar o mesmo alvo 1×/rodada, usuário+parceiro +5% CTB.
+Fluxo — Overdrive Sísmico: gasto opcional 1–10 Mana na invocação; Constructo de Sobrecarga com Hits = 3 + 1 a cada 3 Mana gastos (máx. 6) [corrigido de 10 Hits], dano de reação +10% por Mana, Vulnerabilidade Mágica +25%/2 turnos em quem ele atingir. Ativação devolve +2 Mana a quem ativou. Destruição: Terra escalado e +3 Mana a todos os aliados [corrigido de +5]. Em 10 Mana: escudo 25% HP máximo na equipe e inimigos −25% resistência elemental enquanto ele estiver em campo.
+Fundação (A+A) — Megalito Sísmico: limite de Constructos sobe para 4 enquanto o Megalito (5 Hits) estiver em campo; Constructos existentes +2 Hits máximos. Entrada: Terra pesado em todos e −20% Defesa Física/Mágica por 2 turnos. Ativação: reação sísmica em todos + DEF Up 2 turnos nos aliados. Destruição: Terra pesado em todos, DEF Up e escudo 20% HP máximo. Passiva: aliados +25% Defesa, +50% dano de Terra [corrigido de 100%] e inimigos −25% resistência a Terra.

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Erguer Constructo, 3 Mana** (era 2; ajustado à regra mutável=3): invoca Constructo de Terra com **3 Hits**, máx. 2. Entrada: dano de Terra em todos os inimigos. Ativação: Onda de Choque Sísmica no inimigo de menor HP. Destruição: dano de Terra em todos + escudo 10% HP máximo em todos os aliados. Passiva do Constructo base: aliados +20% Defesa e +50% dano de Terra enquanto ele estiver em campo (não soma com outro Constructo base). É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 SombrasFase 2 · Gótico / TrevasRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: Trevas. Identidade: debuffs em massa e dano que escala com debuffs.
Paleta/visual: preto, roxo escuro, vinho, cinza chumbo, vermelho/neon sombrio; gótico urbano/cyber-goth, sobretudo de couro, correntes, capuz, maquiagem/lentes escuras, símbolos ocultos/tecnológicos.
Regra elemental [Matheus]: +10% de dano de Trevas por tipo de debuff ativo no alvo no impacto, teto +50%.
Passiva — Aura de Penumbra: conforme 2.6 (prolonga debuffs pré-existentes +1 turno, 1× por ação por alvo; +25 pontos percentuais em chances de debuff e 25% de debuff extra nas aplicações garantidas).
Mutável — Orbe Sombrio (Lâmina de Penumbra), 3 Mana (era 2): dano de Trevas e 2 debuffs aleatórios da lista fechada (2.6). Os debuffs desta ação não amplificam o dano dela.
Ressonâncias:
+Atitude — Raio de Plasma Negro: Trevas+Raio, 2 debuffs e Eletrocussão no principal, ricochete em até 2 adjacentes com 1 debuff cada.
+Resoluto — Geada Negra: Trevas+Gelo, 2 debuffs e +3 Geada; alvo com 5+ tipos de debuff congela na hora (respeita imunidade pós-Freeze).
+Resiliência — Golpe Umbrático: Trevas+Físico, 2 debuffs e +1 ataque básico no mesmo alvo; o básico aplica Marca de Vampirismo por 2 turnos (20% do dano físico causado nesse alvo cura quem bateu; nome separado do buff Vampirismo).
+Cultivo — Flora Necrótica: 2 debuffs e +2 Veneno; Plantas aliadas aplicam +1 debuff aleatório nos ataques por 1 turno.
+Fundação — Monólito Abissal: Trevas+Terra, 2 debuffs aleatórios + DEF Down garantido.
+Renovação — Eclipse Solar: Trevas+Sagrado, 2 debuffs; remove 1 debuff do aliado mais ferido e aplica o mesmo debuff, com a duração restante, no inimigo atingido.
+Fortuna — Sombra Próspera: +20% chance crítica, 2 debuffs; se crítico, +2 debuffs adicionais.
+Rebeldia — Chamas Negras: Trevas+Fogo, 2 debuffs e +3 Queimadura; Queimadura sofrida pelo alvo causa +10% por tipo de debuff nele, teto +50%.
+Marés — Aquarela Sombria: Trevas+Água, 2 debuffs e Molhado; se o alvo já estava Molhado, atraso CTB 15% [escala forte; original 20% sem condição de custo].
+Vínculo — Sombra Simbiótica: 2 debuffs e o parceiro ataca sincronizado aplicando +2 debuffs e recuperando 1 de Mana para si.
+Fluxo — Overdrive Sombrio: gasto opcional 1–10; Vulnerabilidade Mágica +25%/2 turnos; debuffs aleatórios no principal: 2 + 1 a cada 2 Mana (10 Mana = 7) e, em 10 Mana, atinge todos os inimigos com 2 debuffs e Vulnerabilidade Mágica.
+Sombras (A+A) — Penumbra Absoluta: Trevas massivo no principal e respingo em todos; 4 debuffs aleatórios em todos os inimigos; estende +2 turnos os debuffs dos inimigos [corrigido: não os da batalha inteira].

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Orbe Sombrio (Lâmina de Penumbra), 3 Mana** (era 2): dano de Trevas e **2 debuffs aleatórios** da lista fechada (2.6). Os debuffs desta ação não amplificam o dano dela. É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 RenovaçãoFase 2 · Ano Novo / SagradoRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: Sagrado/Luz. Identidade: cura, purificação, zona Spotlight dual.
Paleta/visual: dourado, branco brilhante, amarelo solar, azul claro, verde esperança, tons radiantes; festivo elegante, vestes radiantes, fitas reflexivas, contagem regressiva, padrão branco.
Passiva — Ciclo Próspero: ao curar aliado ou purificar debuff, +1 Bênção da Aurora (+3% Poder Mágico e Resistência Mágica, 2 turnos, máx. 10; cada concessão renova a duração de todas).
Mutável — Spotlight, 3 Mana: zona de 2 turnos (tick SPD 100) num alvo. Aliado: cura imediata, remove 1 debuff e Regen 15% HP máximo no início do turno dele enquanto na zona. Inimigo: dano Sagrado, 40% Cegueira/2 turnos, dano Sagrado contínuo e RES Down −20% enquanto na zona. Cura crítica cura adjacentes em 50%.
Ressonâncias:
+Atitude — Aurora Neon: Sagrado+Raio; Spotlight cobre principal + adjacente; inimigos ganham Eletrocussão, aliados curados +10% CTB ao fim do turno deles.
+Resoluto — Aurora Boreal: Sagrado+Gelo; inimigos na zona +1 Geada por tick; aliado na zona é imune a lentidão de Geada, cura recebida +5% por Geada nele e, aos 10, não congela: cura a equipe em 20% HP máximo e zera a Geada dele, 1× por Spotlight.
+Resiliência — Bênção de Ferro: Sagrado+Físico; aliado ganha escudo 15% HP máximo e remove 1 debuff extra; tick do Spotlight no alvo faz o usuário perseguir com ataque básico 1× por tick; básico em aliado sob Spotlight cura em vez de ferir.
+Cultivo — Jardim Radiante: inimigos na zona recebem Veneno dobrado das aplicações; aliado remove +1 debuff extra; Plantas na zona +20% dano e SPD.
+Fundação — Santuário Luminoso: Sagrado+Terra; tick restaura 1 Hit de Constructos aliados na zona; inimigos na zona −20% Defesa, aliados +20% Defesa.
+Sombras — Crepúsculo Sagrado: Sagrado+Trevas; gera 1 Spotlight em cada lado (o segundo no aliado de menor HP ou inimigo de maior HP, conforme o alvo); tick inimigo aplica 1 debuff aleatório, tick aliado concede 1 buff aleatório.
+Fortuna — Bênção Dourada: +20% chance crítica; cura crítica vale +50% e respinga 50% nos adjacentes; dano crítico respinga 50% nos adjacentes.
+Rebeldia — Chama Purificadora: Sagrado+Fogo; inimigo na zona +2 Queimadura por tick; aliado na zona converte dano de Queimadura sofrido em cura de mesmo valor.
+Marés — Águas de Batismo: Sagrado+Água; alvo Molhado espalha o efeito: dano ou cura em todos do lado, 100% no principal e 50% nos demais, consome o Molhado do principal.
+Vínculo — Dueto Celestial: após o Spotlight, segunda conjuração gratuita no Parceiro de Dança (se o alvo já era o parceiro, a segunda vai no aliado de menor HP); parceiro faz suporte sincronizado na zona.
+Fluxo — Overdrive Sagrado: gasto opcional 1–10; dano +5%/Mana e cura +10%/Mana, Vulnerabilidade Mágica +25%/2 turnos em inimigos; em 10 Mana, Spotlight em todos do lado alvo e duração 3 turnos.
+Renovação (A+A) — Alvorada Eterna: Sagrado supremo em área, purifica todos os debuffs da equipe, cura 50% HP máximo de todos os aliados, Spotlight global 2 turnos; curas +50% enquanto durar; tick inimigo 60% Cegueira, tick aliado imunidade a debuffs por 2 turnos.

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Spotlight, 3 Mana:** zona de 2 turnos (tick SPD 100) num alvo. Aliado: cura imediata, remove 1 debuff e Regen 15% HP máximo no início do turno dele enquanto na zona. Inimigo: dano Sagrado, 40% Cegueira/2 turnos, dano Sagrado contínuo e RES Down −20% enquanto na zona. Cura crítica cura adjacentes em 50%. É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 FortunaFase 2 · Terno / Sorte e CríticoRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: Físico. Identidade: crítico, ricochete de moeda, Moedas para a run.
Paleta/visual: dourado, amarelo-ouro, verde-dólar, preto, diamante reluzente, verde e azul pavão; executivo/apostador urbano, terno, gravata, relógio luxuoso, cartas, fichas, moedas.
Passiva — Sorte Próspera: +15% chance crítica; eliminar inimigo gera +1 Moeda de combate (teto e conversão em 2.3).
Mutável — Disparo Dourado (Dado da Fortuna), 3 Mana: dano Físico com +20% chance crítica. Regra clara do ricochete: se critar, ricocheteia 1× para um adjacente com 50% do dano. Se o disparo ou o ricochete eliminar, restaura +1 Mana e a moeda salta para o inimigo vivo de menor HP que ainda não foi atingido por esta ação, repetindo o processo; para quando não eliminar, não houver alvo novo ou atingir 4 saltos [playtest]. Nenhum inimigo é atingido duas vezes na mesma ação.
Ressonâncias:
+Atitude — Ricochete Eletrificado: Físico+Raio, Eletrocussão, +2 ricochetes adicionais; crítico em ricochete dá usuário +10% CTB, 1× por ação.
+Resoluto — Cristal de Diamante: Físico+Gelo, +2 Geada (+4 se crítico); inimigo com 4+ Geada atrai o próximo salto; atingir congelado estilhaça com dano nos adjacentes e encerra a cadeia.
+Resiliência — Impacto Milionário: Físico pesado, ignora 20% da Defesa; se crítico, perseguição com ataque básico.
+Cultivo — Trevo de Ouro: +2 Veneno (+2 extras se crítico); Plantas aliadas +15% chance crítica por 1 turno.
+Fundação — Cofre de Diamante: Físico+Terra; crítico concede escudo de 5% HP máximo ao usuário, somando até 25% por esta fonte.
+Sombras — Azar Obscuro: Físico+Trevas, 2 debuffs aleatórios; se crítico, +2 debuffs e +2 Moedas.
+Renovação — Bênção Dourada: Físico+Sagrado; crítico cura o aliado de menor HP em 25% do dano; mirando aliado, cura 25% HP máximo, 50% se crítico.
+Rebeldia — Chama Voraz: Físico+Fogo, +3 Queimadura (+6 se crítico); ao eliminar e saltar, transfere as Queimaduras do eliminado ao próximo alvo.
+Marés — Tsunami de Ouro: Físico+Água e Molhado; alvo já Molhado garante o salto mesmo sem crítico; crítico atrasa o alvo em 10% CTB, 1× por alvo por ação.
+Vínculo — Dueto de Ouro: +20% chance crítica; parceiro ataca sincronizado e, se o usuário critou, o coordenado tem Crítico Garantido.
+Fluxo — Overdrive da Fortuna: gasto opcional 1–10; Vulnerabilidade Física e Mágica +25%/2 turnos [unificado]; +5% chance crítica e +5% Dano Crítico por Mana [corrigido: original só dizia “escalam”]; em 10 Mana, Crítico Garantido em todos os inimigos e abates geram +1 Moeda extra.
+Fortuna (A+A) — Jackpot Absoluto: ricocheteia por todos os inimigos uma vez, +40% chance crítica; cada crítico concede +5% Dano Crítico por 2 turnos, teto +25% (5 acúmulos) [correção do acúmulo infinito].

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Disparo Dourado (Dado da Fortuna), 3 Mana:** dano Físico com +20% chance crítica. **Regra clara do ricochete:** se critar, ricocheteia 1× para um adjacente com 50% do dano. Se o disparo ou o ricochete eliminar, restaura +1 Mana e a moeda salta para o inimigo vivo de menor HP que **ainda não foi atingido por esta ação**, repetindo o processo; para quando não eliminar, não houver alvo novo ou atingir **4 saltos** [playtest]. Nenhum inimigo é atingido duas vezes na mesma ação. É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 CultivoFase 3 · Fazendeiro/BotânicoRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: mágico não-elemental. Identidade: Plantas com HP e CTB próprios, Veneno, Enraizado.
Paleta/visual: verde, marrom, laranja, amarelo terra, bege, vermelho, vinho, roxo; fazendeiro/botânico urbano, jardineira, xadrez/jeans, luvas de couro, botas, esporos e sementes.
Passiva — Fotossíntese Urbanita: no início do turno do usuário, cura 3% HP máximo por Planta aliada viva [corrigido de 5%, que com 3–6 plantas virava cura maior que a da Renovação]; ataque de Planta aplica +1 Veneno; habilidade de dano do usuário aplica Marca Botânica.
Mutável — Germinação (Broto Selvagem), 3 Mana (era 2): invoca Planta (máx. 3) com HP/ATK/DEF/SPD próprios [playtest: HP 40% do usuário, dano básico 60%]; no turno dela, dano não-elemental em alvo aleatório (prioriza Marca), +1 Veneno, 20% Enraizado. Substituir no limite: nova age já e outras Plantas +10% CTB.
Ressonâncias (invoca a variante; ataque da Planta ganha o elemento/efeito citado):
+Atitude — Planta Bioelétrica: Raio, Eletrocussão no alvo da Planta, ataque ricocheteia para +1 adjacente com 50%.
+Resoluto — Flora Glacial: Gelo, Planta ataca 2× com +1 Veneno e +1 Geada por golpe; Enraizado com 5+ Geada congela.
+Resiliência — Flora Carnívora Brutal: Físico; Planta absorve 20% do dano que causa como cura para si e para o usuário; Contra-ataque permanente, 1× por ação inimiga.
+Fundação — Flora Rizo-Estrutural: Terra, chance de Enraizado sobe para 40%, DEF Up permanente na Planta.
+Sombras — Flora Necrótica: Trevas, +2 Veneno e 1 debuff aleatório por ataque; ao ser destruída/substituída, explode com +3 Veneno em todos os inimigos. A “abóbora” do original vira: inimigo que morre com Veneno deixa esporo que explode no próximo golpe recebido causando Trevas nos adjacentes, 1× por batalha por Planta [playtest].
+Renovação — Flor da Vida: Sagrado; ao atingir inimigo, cura o aliado de menor HP em 10% do dano e remove 1 debuff dele, 1× por turno da Planta.
+Fortuna — Trevo de Ouro: +20% chance crítica da Planta; crítico aplica +3 Veneno; abate por Planta gera +1 Moeda (teto da batalha).
+Rebeldia — Flora Incandescente: Fogo, +1 Veneno e +2 Queimadura; Enraizado é consumido com +5 Queimadura.
+Marés — Flora Aquática: Água, +1 Veneno e Molhado; Planta começa Molhada e, no início do turno dela Molhada, regenera 15% do HP máximo [corrigido de 25%].
+Vínculo — Flora Simbiótica: quando usuário ou parceiro age, a Planta faz ataque de suporte no mesmo alvo com +1 Veneno, máx. 1× por rodada [trava anti-loop].
+Fluxo — Overdrive Tóxico: gasto opcional 1–10; Planta de Overdrive com +10% ATK/DEF/SPD/HP por Mana; Vulnerabilidade Mágica +25%/2 turnos no alvo marcado; em 10 Mana, Planta Gigante ocupa todos os espaços de Planta, herda os efeitos das substituídas e ataca todos os inimigos.
+Cultivo (A+A) — Jardim Selvagem: limite de Plantas sobe para 6 enquanto durar a batalha, invoca 2 Plantas Selvagens já, Plantas +30% SPD, ataques com +2 Veneno e 40% Enraizado.

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Germinação (Broto Selvagem), 3 Mana** (era 2): invoca Planta (máx. 3) com HP/ATK/DEF/SPD próprios [playtest: HP 40% do usuário, dano básico 60%]; no turno dela, dano não-elemental em alvo aleatório (prioriza Marca), +1 Veneno, 20% Enraizado. Substituir no limite: nova age já e outras Plantas +10% CTB. É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 VínculoFase 3 · Festa / SincroniaRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: Físico / elemento do Primário do parceiro. Identidade: dupla sincronizada, Fraqueza ao elemento do parceiro, economia de Mana.
Paleta/visual: roxo vibrante, rosa choque, branco, amarelo, brilho festivo/neon; festa noturna/pop-dance urbano, jaqueta estilizada, fones e acessórios luminosos, anos 80/90.
Regras do parceiro [Matheus]: ver 2.8 (definição no início, troca livre 1×/turno do usuário sem perder o turno, parceiro caído vira aleatório até o usuário escolher).
Passiva — Passo Sincronizado: usuário e parceiro +15% SPD enquanto vinculados. Quando um dos dois usa habilidade que aplica buff ou debuff, o outro ganha Harmonia (não acumula, ver 2.5), no máximo 1 concessão por turno de cada um [trava].
Mutável — Convite de Dança (Passo em Dupla), 3 Mana, 1 inimigo: golpe mágico não-elemental que aplica Fraqueza ao elemento do Primário do parceiro (+25%/2 turnos; se o parceiro for Fluxo, aplica Vulnerabilidade Mágica), depois o parceiro faz ataque básico coordenado elemental do Primário dele — já amplificado pela Fraqueza recém-aplicada. O elemento do Secundário do usuário tinge o golpe inicial conforme a ressonância.
Ressonâncias (golpe inicial + coordenado, salvo indicação):
+Rebeldia — Coreografia Incandescente: inicial Fogo, +3 Queimadura; coordenado +3 Queimadura; dupla +20% Poder Mágico/2 turnos.
+Resoluto — Valsa Glacial: inicial Gelo, +3 Geada; coordenado +3 Geada; escudo 15% HP máximo na dupla.
+Atitude — Batida Elétrica: inicial Raio com ricochete em até 2 adjacentes e Eletrocussão; coordenado ricocheteia nos mesmos alvos; dupla +15% CTB.
+Resiliência — Guarda Sincronizada: custa 30% HP máximo em vez de Mana [Matheus]; inicial Físico pesado, 2 buffs aleatórios e Combo/2 turnos para ambos; coordenado ativa Combo; se um dos dois for atacado nos próximos 2 turnos, ambos contra-atacam 1× por ação inimiga.
+Cultivo — Dança das Esporas: inicial aplica +2 Veneno e Enraizado; após o coordenado, invoca Planta de suporte que ataca quando o parceiro age, máx. 1× por rodada, respeitando o teto de Plantas.
+Fundação — Aliança Sísmica: inicial Terra e ergue Constructo de Terra (3 Hits, respeita o teto); coordenado ativa a reação do Constructo sem gastar Hit.
+Sombras — Dança das Sombras: inicial Trevas e 2 debuffs; coordenado +2 debuffs; transfere 1 debuff de cada um da dupla para o alvo, com duração restante.
+Renovação — Harmonia Celestial: inicial Sagrado e Cegueira garantida; coordenado cura ambos em 20% HP máximo e remove 1 debuff de cada um.
+Fortuna — Parceria de Ouro: inicial Físico, dupla +25% chance crítica por 2 turnos; se um dos golpes critar, +2 Moedas e o parceiro golpeia extra o inimigo de menor HP, 1× por uso.
+Marés — Onda Sincronizada: inicial Água em área, Molhado em todos, Fraqueza no principal, instaura Campo de Maré 2 turnos; coordenado atrasa em 10% CTB os inimigos Molhados.
+Fluxo — Overdrive Sincronizado: gasto opcional 1–10 Mana (substitui o custo); Fraqueza + Vulnerabilidade Mágica +25%/2 turnos; coordenado +10% de dano por Mana [corrigido de +15%, que somava 150% + vulnerabilidade]; transfere ao parceiro metade da Mana gasta, arredondada para baixo, respeitando o teto dele.
+Vínculo (A+A) — Grande Baile: até 2 parceiros simultâneos pelo resto da batalha, Harmonia Total na equipe por 2 turnos (−1 de custo, mínimo 1, não acumula com Harmonia comum); aplica Fraqueza dos dois parceiros no principal (se iguais, uma só, renovada) e todos os aliados fazem ataque básico coordenado elemental no principal, em ordem de CTB, sem disparar perseguições.

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Convite de Dança (Passo em Dupla), 3 Mana, 1 inimigo:** golpe mágico não-elemental que aplica Fraqueza ao elemento do Primário do parceiro (+25%/2 turnos; se o parceiro for Fluxo, aplica Vulnerabilidade Mágica), depois o parceiro faz ataque básico coordenado elemental do Primário dele — já amplificado pela Fraqueza recém-aplicada. O elemento do Secundário do usuário tinge o golpe inicial conforme a ressonância. É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 MarésFase 3 · Praia / Água e CamposRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: Água. Identidade: dano leve em área, Molhado, Campo que prepara sinergias.
Paleta/visual: azul oceano, azul-turquesa, branco espuma, azul-marinho, prata/pérola, verde-água e areia; veraneio urbano/surfista, camisa aloha, tecidos impermeáveis, óculos esportivos, conchas/corais tecnológicos.
Passiva — Correnteza Facilitadora: com um Campo ativo, equipe aliada +20 pontos percentuais em chances de aplicar status/reação; inimigo que inicia o turno sob Campo das Marés tem −10% SPD naquele turno.
Mutável — Maré Cheia (Campo Oceânico), 3 Mana: dano leve de Água em todos os inimigos, Molhado/2 turnos e Campo de Maré por 2 turnos do Campo (efeito-base em 2.8). Cenário vira praia.
Ressonâncias (todas: Água leve em todos + Molhado + Campo variante de 2 turnos com efeito-base somado, salvo indicação):
+Atitude — Tempestade Elétrica: Campo de Maré Condutora; dano de Raio no Campo aplica Eletrocussão com 20% e o contador cai −1 extra por acerto [corrigido de “aplica duas vezes”]; aliados +20% SPD.
+Resoluto — Maré Glacial: +1 Geada em todos; Campo Congelante: inimigos +1 Geada no início do turno deles e +1 extra ao sofrer Gelo; Freeze causa dano de Gelo no congelado e adjacentes.
+Resiliência — Ressaca Pesada: Campo de Pressão; perseguições +20% dano, dano físico +25%; aliado no início do turno ganha 1 Combo temporário que expira se não usado até o fim do turno dele e some com o Campo.
+Cultivo — Manguezal Tóxico: +1 Veneno em todos; Campo de Mangue: Plantas +20% SPD/ATK/DEF e +15 pontos percentuais de Enraizado; tick do Campo +2 Veneno em todos os inimigos.
+Fundação — Terreno Pantanoso: Campo de Lamaçal; Constructos +1 Hit máximo enquanto o Campo durar (ao acabar, Hits atuais acima do novo máximo são cortados) e aliados +30% Defesa [corrigido de +50%].
+Sombras — Maré Negra: 1 debuff aleatório em todos; Campo de Águas Turvas: inimigos −15% precisão, dano sofrido tem 25% de aplicar debuff aleatório [corrigido de 50%], e no início do turno inimigo cada debuff dele tem 25% de +1 turno.
+Renovação — Águas Purificadoras: Campo Purificador: início do turno aliado remove 1 debuff, cura recebida +20%; dano Sagrado respinga 20% em todos os inimigos.
+Rebeldia — Corrente Térmica: +2 Queimadura em todos; Campo de Ebulição: Vaporização respinga 50% do dano não-elemental em todos, aplicações de Queimadura dobram, tick do Campo +2 Queimadura em todos [corrigido de +4].
+Vínculo — Maré em Dueto: Campo de Sintonia: quando usuário ou parceiro acerta um inimigo, o outro faz golpe leve em área do elemento do seu Primário, 1× por rodada para a dupla [trava anti-loop; nome diferenciado de Vínculo+Marés].
+Fluxo — Maré de Mana: gasto opcional 1–10; Campo Arcano dura 2 turnos (1–4 Mana), 3 (5–9), 4 (10); aliados regeneram +2 Mana no início do turno deles (+4 em 10 Mana, sem aumentar Mana máxima); habilidades conjuradas no Campo +5% dano por Mana gasto nesta conjuração, teto +50%.
+Fortuna — Maré Dourada: Campo Tesouro Submerso: inimigos sofrem +15% chance crítica e +25% Dano Crítico recebidos; crítico em inimigo Molhado gera +1 Moeda, aplica Molhado nos adjacentes e dano leve de Água neles, 1× por alvo por rodada.
+Marés (A+A) — Dilúvio Absoluto: Água moderada em todos, Molhado irremovível enquanto o Campo durar, atraso CTB 20% em todos os inimigos, Campo Oceânico Profundo por 3 turnos: reações de Água/Molhado +40% dano; tick do Campo causa dano de Água em todos e reaplica Molhado; aliados também ficam Molhados e, Molhados, ganham +25% dano e resistência a Água [sem o dano massivo por turno de cada inimigo do original, que multiplicava sem teto].

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Maré Cheia (Campo Oceânico), 3 Mana:** dano leve de Água em todos os inimigos, Molhado/2 turnos e Campo de Maré por 2 turnos do Campo (efeito-base em 2.8). Cenário vira praia. É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir
 
 FluxoFase 3 · Streetwear/ManaWearRoupas 4/4 + símbolo
 
 RenLeoMelodySerahSímbolo
 
Elemento: mágico não-elemental puro. Identidade: bateria de Mana, amplificador, risco/recompensa.
Paleta/visual: preto, neon, roxo, azul, vermelho e amarelo neon, azul-marinho, branco, colorido; roupa de rua moderna, jeans, blusão, roupa na cintura, boné, hip hop.
Passiva — Reservatório Urbano: +2 Mana máxima (10→12), +1 regeneração de Mana no início do turno, ataques básicos geram +1 Mana extra. Os pontos 11–12 são reserva [Matheus]; Overdrive gasta no máximo 10.
Mutável — Overdrive (Fluxo Urbano), gasto opcional 1–10 Mana: Dano Final = Dano Base × (1 + 0,05 × Mana) [Matheus, sem ×1,25]. 1–4: alvo único. 5–9: principal + adjacentes. 10: todos os inimigos + atraso CTB 10%. Sempre aplica Vulnerabilidade Mágica +25%/2 turnos nos atingidos.
Ressonâncias (gasto opcional 1–10, faixas e acúmulos +2/+3/+5 conforme 2.2; sempre Fraqueza ao elemento indicado +25%/2 turnos e Vulnerabilidade Mágica, salvo indicação contrária):
+Resoluto — Overdrive Congelante: Gelo, Fraqueza a Gelo, Geada +2/+3/+5.
+Atitude — Overdrive Eletromagnético: Raio, Fraqueza a Raio, Eletrocussão; em 10 Mana, aliados +5% CTB.
+Resiliência — Overdrive Brutal: Físico, Fraqueza Física; em 10 Mana, Vampirismo de 30% do dano causado nesta ação.
+Cultivo — Overdrive Tóxico: não-elemental, Suscetibilidade a Debuffs (+25 pontos percentuais para aplicar debuff no alvo, 2 turnos), Veneno +3/+4/+5; em 10 Mana, Burst Necrótico consome o Veneno do alvo para dano imediato com +20%.
+Fundação — Overdrive Sísmico: Terra, Fraqueza a Terra; em 10 Mana, restaura 1 Hit de Constructos aliados e escudo 20% HP máximo nos aliados.
+Renovação — Overdrive Radiante: Sagrado, Fraqueza a Sagrado, 40% Cegueira; pode mirar aliados convertendo em cura; em 10 Mana, cura todos os aliados, +2 Mana ao usuário e Regen 10% HP/2 turnos na equipe.
+Fortuna — Overdrive Lucrativo: Fraqueza a Dano Crítico; abates geram +1 Moeda extra; em 10 Mana, equipe +20% chance crítica e +30% Dano Crítico por 2 turnos.
+Rebeldia — Overdrive Incandescente: Fogo, Fraqueza a Fogo, Queimadura +2/+3/+5; em 10 Mana, Burst proporcional às Queimaduras ativas no alvo, sem consumi-las [difere de Rebeldia+Fluxo, que consome].
+Sombras — Overdrive Sombrio: Trevas, Fraqueza a Trevas, debuffs aleatórios 1/2/3 por faixa; em 10 Mana, consome 1 debuff de cada alvo atingido para dano de Trevas adicional.
+Marés — Overdrive Aquático: Água, Fraqueza a Água, Molhado; em 10 Mana, instaura Campo de Maré por 2 turnos.
+Vínculo — Overdrive de Dupla: parceiro executa ação sincronizada imediata: 1–4 Mana ataque básico elemental; 5–9 Mana ataque básico elemental com +50% de dano; 10 Mana cópia da mutável do parceiro a 50% de eficácia, sem custo para ele. Não dispara outro coordenado.
+Fluxo (A+A) — Overdrive Puro: Vulnerabilidade Mágica sobe para +50%; em 10 Mana, recupera 5 de Mana e o atraso de CTB dobra para 20%.

 Habilidades por custo de Mana (1–5)
 Estrutura decidida por Matheus em 13/12/2026: custos de 1 a 5, todas imutáveis exceto a de custo 3, que é a mutável (motor da Ressonância). Isto substitui o registro anterior de imutáveis 1–10. Cada habilidade terá ícone próprio e animação própria no jogo — campos reservados abaixo.
 ManaHabilidadeÍconeAnimação no jogo1Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir2Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir3Mutável Overdrive (Fluxo Urbano), gasto opcional 1–10 Mana:** **Dano Final = Dano Base × (1 + 0,05 × Mana)** **[Matheus, sem ×1,25]**. 1–4: alvo único. 5–9: principal + adjacentes. 10: todos os inimigos + atraso CTB 10%. Sempre aplica Vulnerabilidade Mágica +25%/2 turnos nos atingidos. Gasto opcional de 1–10 de Mana (exceção decidida). É esta habilidade que a Ressonância A+B modifica.Ícone: a definirAnimação: a definir4Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir5Imutável A definir — nome, alvo, dano/efeito e interação com a passiva ainda não criados.Ícone: a definirAnimação: a definir

---

## Aba: Artes e símbolos

Artes e símbolos — 65/65
Banco de imagens — downloads originais
Cada imagem desta página tem um botão “⬇ Baixar original” logo abaixo dela (arquivo .webp original, sem perda). Para levar tudo de uma vez para o protótipo:
⬇ Baixar TODAS as imagens (.zip)
Baixar LEIAME do banco (.txt)

O ZIP já vem organizado em pastas (personagens padrão, roupas, símbolos, selos, ícones, referências/paleta) com LEIAME-GUIA-IA.txt e manifest.json dizendo onde cada arquivo entra no jogo. Guia completo: aba Guia para IA, seção 4B.
Inventário completo: 4 roupas padrão + 1 símbolo sem Legado + 12 Legados × (4 roupas + 1 símbolo) = 65 peças, todas aprovadas/salvas até 13/12/2026 (meio-dia). Toque numa imagem para ampliar.
Prancha geral — todas as 65 peças
Ícones de habilidade
Fora da contagem das 65 peças (roupas/símbolos): ícones das habilidades de Mana 1–5, um por habilidade, na paleta do Legado, com complexidade subindo conforme o custo, sem exagero, e sem escrita nenhuma — o arquivo é só o ícone (correção de Matheus em 13/12/2026: nada de custo/nome dentro nem legenda embaixo; custo e nome ficam na descrição/tabela ao lado). Atitude: 5/5 aprovados em 13/12/2026 (fundo azul-marinho, borda ciano; 1 Mana = raio simples), Resiliência: 5/5 aprovados em 13/12/2026 (branco/azul/vermelho sobre fundo azul escuro — corrigido do fundo branco a pedido de Matheus; sem escrita nenhuma, só o ícone) Resoluto: 5/5 aprovados em 13/12/2026 (paleta azul/ciano/branco sobre fundo azul-marinho, borda ciano, estilo limpo da Atitude; sem escrita nenhuma, só o ícone) e Rebeldia: 5/5 aprovados em 13/12/2026 (custos dobrados 2/4/6/8/10; evolução de chama Fagulha Rebelde → Incêndio → Bola de Fogo → Combustão Controlada → Nova Flare, sem guitarra nem coroa; sem escrita nenhuma, só o ícone) — Fase 1 completa. Restam os ícones dos outros 8 Legados. No documento, a descrição de cada habilidade fica à frente/ao lado do ícone. Cada ícone é um arquivo separado (icone-{legado}-{custo}-{habilidade}.webp, com a setinha ⬇ de download embaixo, sem legenda) — as folhas com os 5 ícones numa imagem só foram removidas a pedido de Matheus (13/12/2026); não recrie folha nem recorte ícone de prancha. Padrão de arquivo (13/12/2026): quadrado completo e centralizado — a caixa inteira do ícone dentro do arquivo, parte de baixo incluída, sem cortar, sem esticar e sem legenda; é o padrão do Raio em Cadeia aprovado por Matheus, aplicado aos 20 ícones da Fase 1 (e vale para os ícones e variantes que vierem).
Atitude — 5 arquivos separadosResiliência — 5 arquivos separadosResoluto — 5 arquivos separadosRebeldia (custos dobrados) — 5 arquivos separados
Variantes das habilidades mutáveis (12 por mutável) — padrão aprovado, 5 salvas
Decidido — padrão aprovado em 14/12/2026 12 variantes, mesmo desenho reconhecível, sem escrita. Pedido de Matheus em 13/12/2026: cada habilidade mutável terá 12 variantes do mesmo desenho, uma para cada Legado Secundário da combinação A+B (incluindo A+A). O método foi fechado na revisão das primeiras: o desenho-mestre continua o mesmo (silhueta e composição reconhecíveis, sem redesenhar nem desfigurar), a paleta do Secundário entra na imagem toda — não só em partes — e o elemento do Secundário transborda/domina o ícone a partir do canto inferior direito, como o fogo na variante da Rebeldia. Sem escrita nenhuma dentro do ícone. Vale só para a mutável (custo 3; Resiliência 30% HP, Rebeldia 6, Fluxo gasto opcional) — as imutáveis 1/2/4/5 têm um ícone só. No total serão 12 mutáveis × 12 variantes = 144 arquivos de variante, criados por fase, um Legado por vez, com revisão de Matheus.
Primeiras 4 salvas — Raio em Cadeia (Atitude) + Secundário da Fase 1
Aprovadas por Matheus em 14/12/2026 e salvas no banco de imagens (download original embaixo de cada uma; entram no ZIP na pasta de ícones). Nos outros, fazer algo bem parecido com essas — elas são a referência visual do padrão.

Atitude + Atitude · raios no canto inferior direito
Atitude + Resiliência · branco/azul/vermelho
Atitude + Resoluto · gelo no canto
Atitude + Rebeldia · fogo transbordando

Arquivos: icone-atitude-3-raio-em-cadeia--atitude.webp, --resiliencia, --resoluto e --rebeldia (4/12 do Raio em Cadeia). Faltam os Secundários Fundação, Sombras, Renovação, Fortuna, Cultivo, Vínculo, Marés e Fluxo — mesmo padrão: paleta do Secundário na imagem toda + elemento dele transbordando do canto inferior direito, desenho-mestre intacto, sem escrita.
No Pain, No Gain (Resiliência) — primeira salva: + Atitude
Salva em 14/12/2026 do jeito que estava, com as bordas pretas (a versão sem bordas foi descartada a pedido de Matheus) — fica por enquanto, como referência para as próximas variantes da Resiliência: mesmo desenho-mestre enquadrado, paleta amarelo/ciano da Atitude na imagem toda e raios (não luzes) transbordando do canto inferior direito, sem escrita.

Resiliência + Atitude · raios no canto inferior direito (por enquanto)

Arquivo: icone-resiliencia-3-no-pain-no-gain--atitude.webp (1/12 do No Pain, No Gain). Faltam os Secundários Resiliência, Resoluto, Rebeldia, Fundação, Sombras, Renovação, Fortuna, Cultivo, Vínculo, Marés e Fluxo — bem parecidos com esta e com as 4 do Raio em Cadeia.
Registro das ideias avaliadas (a escolhida foi a C, com o transbordamento no canto)
Exemplo com o Raio em Cadeia (Atitude) + Cultivo como Secundário (verde/broto). Simulação ilustrativa feita sobre o ícone atual (filtro de cor e selo sobreposto só para visualizar) — não são arquivos finais nem entram no banco de imagens; as legendas são texto da página, nunca parte do ícone.

Base — desenho-mestre
A · Só a paleta
B · Só um detalhe
C · Paleta + detalhe ★
D · Redesenho

IdeiaComo funcionaA favorContra
A · Só paletaMesmo desenho, cores trocadas para a paleta do Secundário (ou da combinação).Reconhecimento total da habilidade; produção mais barata e padronizada das 144 variantes.Paletas parecidas confundem: Atitude × Resoluto (ciano), Rebeldia × Resiliência (vermelho), Renovação × Fortuna (dourado). Sozinha, a cor pode não dizer qual é o Secundário — e some para quem não distingue bem as cores.
B · Só detalheDesenho e paleta do Primário intactos; entra um elemento do Secundário (chama na ponta do raio, cristal no elo, broto no curativo…).Identidade do Primário preservada ao máximo; o detalhe pode contar o efeito da ressonância.Detalhe pequeno some no tamanho do menu; se for grande, vira redesenho. Sem cor nova, a combinação passa despercebida de relance.
C · Paleta + detalhe ★ ESCOLHIDA (refinada)Silhueta idêntica ao desenho-mestre; paleta do Secundário na imagem toda e elemento do Secundário transbordando a partir do canto inferior direito (refino fechado nas 4 primeiras aprovadas — ver galeria acima). Não é adesivo/selo colado: o elemento invade o desenho.Dois sinais redundantes (cor + forma): lê-se a combinação de relance mesmo com paletas parecidas, e a habilidade continua inconfundível. É a regra detalhada abaixo.Produção mais trabalhosa: 144 variantes desenhadas uma a uma, com revisão por Legado.
D · RedesenhoDesenho novo para cada combinação.Liberdade total para mostrar o efeito combinado.Menos indicada (avaliação do próprio Matheus): o jogador precisa saber qual habilidade está usando — 144 desenhos diferentes quebram o reconhecimento e multiplicam o trabalho.
E · Moldura/borda do Secundário (variação barata)Desenho e paleta intactos; só a borda da caixa (e talvez um canto) assume a cor/assinatura do Secundário.Baratíssima e 100% padronizada; funciona como “código de cor” rápido.Sinal fraco sozinho; pode parecer só um estado da interface (selecionado/destacado), não uma combinação. Boa como reforço da ideia C, não como solução única.
F · Selo pequeno no canto (variação sistemática)Ícone intacto + miniatura do símbolo/selo do Secundário num canto fixo da caixa.Leitura instantânea e produção trivial; posição fixa vira gramática visual.Parece adesivo colado, rouba área do desenho e duplica o símbolo que já aparece na carta do personagem. Também serve melhor como reforço do que como solução única.
Escolha de Matheus (14/12/2026): a ideia C (paleta + detalhe), refinada na prática das 4 primeiras — paleta do Secundário na imagem toda (não só ~30% nem só em partes) e o detalhe virou o elemento do Secundário transbordando/dominando o ícone a partir do canto inferior direito, sempre nessa posição para padronizar. O desenho-mestre não muda de forma: nada de redesenhar, desfigurar ou trocar o elemento (raio continua raio, nunca fogo fora da Rebeldia). Teste de aprovação segue valendo: as 12 lado a lado precisam parecer a mesma habilidade e ser distinguíveis entre si no tamanho pequeno do menu.
Como desenhar cada variante (padrão aprovado — repetir bem parecido nas outras)

Mesmo desenho, sempre: silhueta, composição, enquadramento e borda idênticos ao desenho-mestre (o ícone atual da mutável). Quem conhece a habilidade reconhece a variante de relance; quem não conhece percebe que é “a mesma habilidade, combinada”. Nada de redesenhar a cena nem trocar o objeto central.
Paleta do Secundário na imagem toda: o desenho inteiro assume a paleta do Legado Secundário (ex.: Resiliência = branco/azul/vermelho; Resoluto = azul claro/ciano/branco/roxo/rosa claro; Rebeldia = vermelho/vinho/laranja/amarelo), sobre o fundo escuro do ícone. Não aplicar a paleta só em partes do desenho.
Elemento do Secundário transbordando no canto inferior direito: o elemento/assinatura do Secundário entra dominando/transbordando o ícone a partir do canto inferior direito — posição fixa para padronizar (fogo na Rebeldia, gelo no Resoluto, raios na Atitude, impacto/estilhaços na Resiliência). Não é selo/símbolo colado nem adesivo: é o elemento invadindo o desenho. Assinaturas de referência: Atitude = raios/faíscas; Resiliência = impacto branco/vermelho; Resoluto = gelo/cristal/geada; Rebeldia = chama; Fundação = pedra/concreto/engrenagem; Sombras = trevas roxas/lua; Renovação = luz solar dourada; Fortuna = moedas/brilho dourado-verde; Cultivo = broto/folhas; Vínculo = fita/coração; Marés = onda/espuma; Fluxo = espiral de Mana neon.
A+A segue o mesmo padrão: paleta do próprio Legado na imagem toda + elemento dele transbordando do canto inferior direito (ex.: Atitude+Atitude = raios amarelo/ciano no canto), sem escrita. O desenho-mestre atual continua sendo a referência de forma.
Sem escrita: a variante é só o ícone, como os ícones atuais — nada de custo, nome da ressonância A+B ou qualquer texto dentro nem embaixo do desenho (correção de Matheus em 13/12/2026). Custo e nome aparecem só na interface/descrição ao lado do ícone. As exceções de custo seguem o Legado Primário (Rebeldia 6, Resiliência 30% HP; Fluxo gasto opcional 1–10), mas isso é regra de jogo, não texto no arquivo.
Legibilidade: a variante precisa funcionar no tamanho pequeno do menu de habilidades — detalhe-assinatura simples e contraste alto; se as 12 lado a lado não forem distinguíveis entre si (ou não parecerem a mesma habilidade), refaz.
Arquivo separado, sempre: um arquivo por variante, nome icone-{primario}-{custo}-{mutavel}--{secundario}.webp (ex.: icone-atitude-3-raio-em-cadeia--resoluto.webp, icone-rebeldia-6-bola-de-fogo--resoluto.webp, icone-resiliencia-3-no-pain-no-gain--atitude.webp — na Resiliência o número é a posição 1–5). Nada de folha com as 12 juntas como arquivo de jogo; prancha de revisão, se houver, é só para aprovação e não entra no banco.
Fluxo de criação: um Legado Primário por vez (12 variantes), Matheus revisa o conjunto lado a lado antes de salvar; paleta do Legado é lei e os desenhos-mestre aprovados não se alteram no processo.

Ponto de partida — começar pelo que já temos (Fase 1)
Os 4 mutáveis da Fase 1 já têm desenho-mestre aprovado. 5 salvas Raio em Cadeia com os 4 Secundários da Fase 1 e No Pain, No Gain + Atitude (1/12, por enquanto) — galerias acima; restam 8 Secundários do Raio em Cadeia, 11 do No Pain, No Gain e as 12 variantes de cada outro mutável, sempre bem parecidas com o padrão aprovado.
PrimárioMutável (desenho-mestre aprovado)VariantesExemplo de leitura da combinação
AtitudeRaio em Cadeia (3 Mana) — icone-atitude-3-raio-em-cadeia.webp4/12 salvas+Atitude, +Resiliência, +Resoluto e +Rebeldia aprovadas (galeria acima). Faltam Fundação, Sombras, Renovação, Fortuna, Cultivo, Vínculo, Marés e Fluxo, no mesmo padrão.
ResiliênciaNo Pain, No Gain (30% HP) — icone-resiliencia-3-no-pain-no-gain.webp1/12 salva+Atitude salva por enquanto (galeria acima, bordas pretas como estava). Faltam os outros 11 Secundários; ex.: +Cultivo: broto/folhas verdes no curativo.
ResolutoCristais de Gelo (3 Mana) — icone-resoluto-3-cristais-de-gelo.webp0/12+Rebeldia: um dos cristais flamejante; +Sombras: geada roxo/vinho com lua pequena.
RebeldiaBola de Fogo (6 Mana) — icone-rebeldia-6-bola-de-fogo.webp0/12+Resoluto: núcleo de gelo azul no centro da chama; +Marés: espuma/gotas verde-água na base.
Paletas de referência dos 12 Legados (para a cor do Secundário): Atitude amarelo neon/ciano · Resiliência branco/azul/vermelho · Resoluto azul claro/ciano/branco/roxo/rosa claro · Rebeldia vermelho/vinho/laranja/amarelo · Fundação cinza concreto/marrom/amarelo de sinalização/laranja · Sombras preto/roxo escuro/vinho · Renovação dourado/branco/amarelo solar/azul claro · Fortuna dourado/verde-dólar/preto/diamante · Cultivo verde/marrom/laranja · Vínculo roxo vibrante/rosa choque/branco/amarelo · Marés azul oceano/turquesa/verde-água/espuma · Fluxo preto/neon roxo/azul/vermelho/amarelo. Detalhe completo de cada paleta: seção do Legado na aba Legados.
Selos elementais (tipos de dano / fraqueza)
Fora da contagem das 65 peças: 11 selos pequenos, um por tipo de dano, cada um numa cor facilmente identificável (aprovados em 13/12/2026). Em combate, não repetir a fraqueza embaixo do nome de cada inimigo: o indicador de fraquezas será um desenho padronizado sem fundo num canto da tela (a definir — ver Gameplay 2.4). Decisões de cor de Matheus: Físico em cinza escuro (grafite, punho claro — não rosa, não areia, sem confundir com Terra cobre nem com o Sagrado dourado) e Não Elemental prateado; Sorte é o trevo de quatro folhas (não dado), todo colorido, incluindo o fundo. Arquivos individuais recortados da prancha: assets/selo-{tipo}.webp. Tabela de fraquezas: aba Gameplay, 2.4.
Físico · cinza escuroRaioGeloFogoTerra · cobreTrevasSagrado · douradoBotânicoÁguaNão Elemental · prateadoSorte · colorido
Prancha dos selos elementais — Físico, Raio, Gelo, Fogo, Terra, Trevas, Sagrado, Botânico, Água, Não Elemental e Sorte
Números de dano — paleta oficial
Prancha aprovada em 13/12/2026 (fechada por enquanto): o número de dano sobre o alvo usa o gradiente do tipo de dano, mesma fonte pixel para todos, sem +/− e sem enfeites. Gradientes hex exatos e regras: Gameplay 2.4.1 — é essa paleta que deve ficar no jogo.
Paleta dos números de dano — referência aprovada (implementar pelos hex, não recortar da prancha)
Padrão (seleção de personagem) + símbolo sem Legado

Ren · padrão
Leo · padrão
Melody · padrão
Serah · padrão
Sem Legado (carta vazia)

Símbolo sem Legado: carta vazia com círculo vazio no centro, aprovado/salvo por enquanto.
Atitude (Fase 1)Ren · AtitudeLeo · AtitudeMelody · AtitudeSerah · AtitudeSímbolo · AtitudeResiliência (Fase 1)Ren · ResiliênciaLeo · ResiliênciaMelody · ResiliênciaSerah · ResiliênciaSímbolo · ResiliênciaResoluto (Fase 1)Ren · ResolutoLeo · ResolutoMelody · ResolutoSerah · ResolutoSímbolo · ResolutoRebeldia (Fase 1)Ren · RebeldiaLeo · RebeldiaMelody · RebeldiaSerah · RebeldiaSímbolo · RebeldiaFundação (Fase 2)Ren · FundaçãoLeo · FundaçãoMelody · FundaçãoSerah · FundaçãoSímbolo · FundaçãoSombras (Fase 2)Ren · SombrasLeo · SombrasMelody · SombrasSerah · SombrasSímbolo · SombrasRenovação (Fase 2)Ren · RenovaçãoLeo · RenovaçãoMelody · RenovaçãoSerah · RenovaçãoSímbolo · RenovaçãoFortuna (Fase 2)Ren · FortunaLeo · FortunaMelody · FortunaSerah · FortunaSímbolo · FortunaCultivo (Fase 3)Ren · CultivoLeo · CultivoMelody · CultivoSerah · CultivoSímbolo · CultivoVínculo (Fase 3)Ren · VínculoLeo · VínculoMelody · VínculoSerah · VínculoSímbolo · VínculoMarés (Fase 3)Ren · MarésLeo · MarésMelody · MarésSerah · MarésSímbolo · MarésFluxo (Fase 3)Ren · FluxoLeo · FluxoMelody · FluxoSerah · FluxoSímbolo · Fluxo
Estilo dos símbolos
Grafite wildstyle neon em parede clara, bloco 3D com profundidade, contorno grosso, highlight e respingo de spray, sem as setas típicas do wildstyle (comparação de Matheus: boons de Hades). Sem nome do Legado no símbolo. Nem exagerado nem simples demais.

Atitude: raio em circuito, amarelo neon/ciano. Resiliência: haltere com coração, branco/azul/vermelho. Resoluto: cristal de gelo hexagonal, azul claro/ciano/branco/roxo/rosa claro. Rebeldia: chama geométrica de pedaços angulares de metal colorido, sem círculo nem detalhes cinzas, vermelho/vinho/laranja/amarelo.
Fundação: engrenagem/pedra, sem martelo (martelo atrás não ficou discreto; simples na frente também rejeitado). Sombras: abóbora de Halloween (no lugar da caveira), sepultura e lua sobrepostos num símbolo só. Renovação: sol/broto azul/dourado + louros dourados e toque de luz, sem muita planta (não confundir com Cultivo). Fortuna: moeda dourada, trevo verde, dado e diamante sobrepostos, sem louro no fundo.
Cultivo: broto com pás cruzadas. Vínculo: coração (modelo A escolhido em 13/12; direção: mãos de dança, sem flor, sem globo de discoteca). Marés: modelo B com mais verde-água. Fluxo: símbolo redondo (1º modelo) guardado por enquanto, não definitivo.

Notas de aprovação por Legado (o que não mexer)
Atitude: Serah refeita no padrão clean — jaqueta vestida aberta, toda amarela, gola não abaixo do ombro, sem perder personalidade.
Resiliência (paleta branco/vermelho/azul): Ren jaqueta de treino aberta sobre regata azul, calça 3/4, sem joelheira/cinto, roupa limpa; Leo original mantido (legging preta) com toalha branca de listra vermelha e azul e tênis branco com detalhes vermelho/azul — “tá perfeito”; Melody fones brancos no pescoço, jaqueta branca de listras vermelha/azul caída nos ombros sobre regata; Serah top vermelho, legging azul, jaqueta branca vestida de manga justa e fones.
Resoluto: Ren sem casaco enorme, cachecol azul-marinho oceano cobrindo queixo/ombros, sem luvas, calça/botas azul-escuras, sem detalhe tipo bolso nas mangas; Leo casaco branco-gelo aberto com pelo azul-claro no capuz, blusa roxa, cachecol rosa-claro sólido, óculos de ski na testa, calça de neve azul-escura lisa; Serah poncho azul-gelo com pelo branco cobrindo o umbigo, calça invernal sem rasgo, botas felpudas.
Rebeldia: Ren jaqueta vinho com faixa horizontal laranja/amarela nas mangas, camiseta preta com chama, calça preta rasgada com chamas na barra; Leo camisa xadrez vermelha/preta aberta, camiseta preta com chama média, jeans azul escuro com corrente/cinto/rasgo leve, tênis com chama, brinco argola; Melody sobretudo preto longo forro vermelho, cropped preto com chama, sem botões metálicos exagerados; Serah colete longo preto forro vermelho e saia xadrez — salva por enquanto.
Fundação: Serah jardineira marrom, cropped laranja, tênis cinza; Ren jaqueta laranja de obra com faixa refletiva, camiseta cinza, cargo marrom 3/4, luva amarela; Leo colete amarelo, xadrez por cima da regata branca e por baixo do colete, óculos pendurados na regata, perna lisa; Melody capa de chuva amarela, capuz tipo capa, listras laranja/branca, cabelo dentro da capa com uma mexa pra frente.
Sombras (preto + roxo escuro, sem vermelho): Ren casaco longo preto, xadrez azul-escuro/preto, aboborinha discreta, sem cintos/morcego; Leo sobretudo preto de couro (uma camada), camiseta roxo escuro com caveira, botas roxo escuro, brinco; Serah gótico com mais roxo, regata roxa clean, jaqueta vestida; Melody sobretudo roxo escuro, bolsa de abóbora de cintura, camiseta caveira + calça preta.
Renovação: Ren jaqueta branca com detalhes dourados (perfeito no lote); Leo dourado sagrado/branco, camiseta branca, calça branca 3/4, sem sol no bolso; Melody jornalista moderna — blazer branco, cropped branco, calça azul 3/4, rosto da skin padrão; Serah streetwear, moletom amarelo cobrindo o umbigo, braços brancos, listra branca no meio, cargo branca ajustada.
Fortuna: Ren terno com poucos detalhes verdes, gravata verde lisa sem cifrões, tênis preto com detalhes amarelos; Leo terno, camisa branca abotoada, gravata borboleta verde, detalhes amarelos bem visíveis; Melody terno longo elegante de cintura marcada; Serah cintura pra cima vestido/blazer com lenço verde, calça preta com detalhes amarelos.
Cultivo: Leo sem óculos, shorts, pernas naturais, luvas de couro marrom, camisa verde; Ren chapéu nas costas atrás da cabeça junto ao pescoço, sem contorno colorido nem risco nos pés; Serah shorts (2ª opção); Melody xadrez/shorts (2ª opção refeita), lenço laranja no pescoço, bota laranja.
Vínculo (baile; versões clean, pop idol e Until Then rejeitadas): Ren terno roxo, sapato com detalhes roxos; Leo sem óculos/chapéu, suspensórios, calça rosa bebê, flor pequena; Melody vestido longo elegante delicado/fino, fenda lateral, roxo brilho; Serah vestido moderno, cintura pra cima rosa, salto alto rosa elegante, luvas longas roxas acima do cotovelo deixando quase toda a mão à mostra.
Marés: Leo camisa azul aberta com estampa inspirada na Noite Estrelada (amarelo bem pequeno), sem óculos pendurados/camiseta por baixo/toalha, shorts curto de elástico; Ren original mantido; Melody versão B; Serah sobretudo até os pés, top C, shorts original curto, sapatos D.
Fluxo (paleta longe de Sombras): Ren capuz roxo, regata azul simples sem “mana”, calça 3/4, sapatos C; Serah cabelo dentro do capuz, cintos/bota roxos, top azul com listra amarela, luvas azuis; Leo camiseta justa e faixa pretas, blusa amarrada na cintura, shorts da 2ª versão, fone no pescoço; Melody saia curta da versão B.

Processo de arte definido por Matheus: gerar os 4 para avaliar um Legado novo, depois revisar/salvar um de cada vez; 3 estilos quando ele está escolhendo rumo para um personagem; fundo liso nos arquivos; consistência de estilo, qualidade e proporção entre os 4.

---

## Aba: Inimigos e chefões

Inimigos e chefões
A definir — esta aba existe porque Matheus pediu o campo (13/12/2026); o conteúdo ainda não foi criado. Decisão dele: deixar inimigos para depois, priorizando as habilidades imutáveis. Nada abaixo é cânone; é a estrutura do que precisa ser definido, com o que já existe de regra aplicável.
O que já vale para inimigos
Fraqueza natural: o tipo do inimigo define a que ele é fraco pela tabela da aba Gameplay (2.4, vale por enquanto), e a indicação de fraquezas em combate será um desenho padronizado sem fundo num canto da tela (a definir), não um selo embaixo do nome de cada inimigo. Físico e Não Elemental são neutros; Sorte ignora fraqueza e compensa no crítico.
Reações elementais e status são universais: inimigos produzem e exploram Queimadura, Geada/Freeze, Melt, Molhado, Veneno, Enraizado, Eletrocussão e Cegueira, e podem aplicar Fraqueza/Vulnerabilidade.
Formação em linha com adjacência (vizinho imediato) — o posicionamento importa para ricochetes, área e adjacentes.
Invocações inimigas e inimigos invocados não geram Moeda, salvo elite/chefe; anti-farm de Moeda por inimigo.
No protótipo atual, os inimigos são Constructos genéricos coloridos (Azul, Rosa, Roxo, Verde) com fraquezas de teste (Raio, Gelo, Fogo, Físico) — placeholder, não famílias oficiais. Atenção: “Constructo” já é o nome da invocação da Fundação; o nome dos inimigos do protótipo provavelmente precisa mudar para não confundir.

Estrutura a preencher por família de inimigo
CampoEstado
Nome, conceito e ligação com a cidade/Legadogismo (ex.: seguidores com Legados Artificiais, corrupção parcial/total)A definir
Elemento/tipo de cada família (a tabela de fraquezas naturais e os selos já estão registrados — Gameplay 2.4); resistências naturais e interação com Fraqueza aplicadaTipo por família e resistências: a definir
Comportamento/IA: padrão de ataques, alvo preferido, uso de status/reações, CTB/SPDA definir
HP, dano e escala por capítulo/andar da runA definir (balanceamento)
Arte/sprite, animação, ícone na CTB, selos de statusA definir
Recompensas ao derrotar (moedas, acessórios, Legados)A definir
Variantes elite e invocaçõesA definir
Chefões por capítulo
CapítuloChefeMecânica própria
1 (série inicial)A definirA definir
2A definirA definir
3A definirA definir
Final (todos os Legados)A definir — O Tirano/O Fundador é o antagonista central; forma do confronto em abertoA definir
Opinião registrada na conversa (não decisão): sem famílias de inimigos com fraquezas e comportamento, testar regra não diz se o combate é divertido — mas Matheus optou por priorizar as imutáveis antes.

---

## Aba: Salas e recompensas

Salas e recompensas
A definir — campo pedido por Matheus em 13/12/2026. O que existe de definido: a exploração é pensada como cena fixa desenhada / point-and-click (o protótipo antigo de rua escura com personagens de tamanhos diferentes foi descartado), colorida, hip hop, quadrinhos, street, grafite; e haverá HUDs diferentes para exploração, escolha de rota e combate — ideias variadas ainda a decidir.
Conceito de cena fixa colorida (pré-combate) — direção aprovada: colorido, hip hop, quadrinhos, street, grafite
Tipos de sala — estrutura a definir
Tipo de sala (candidato)Função esperadaEstado
Combate comumLuta CTB; recompensa ao vencerA definir (recompensa, frequência)
EliteLuta mais difícil, recompensa maior; pode gerar Moeda mesmo invocandoA definir
Chefe (fim de capítulo/andar)Fecha o capítulo; libera série de LegadosA definir
Descanso/curaRestaura HP que carrega entre batalhas (nós de descanso/cura já previstos nas regras)A definir (quanto cura, custo, escolha vs. recompensa)
LojaGastar moedas da run (Fortuna converte moeda de combate 1:1)A definir (estoque, preços)
AlfaiatePrimazia / Combinação / Inversão de LegadosA definir (raridade e distribuição — GDD §2.5)
Evento/narrativaEscolhas de lore, Legadogismo, corrupçãoA definir
Recompensa de Legado/habilidadeObter Legado novo ou habilidade imutávelA definir
Acessório/equipamentoItem que muda o combate geral (aba Progressão)A definir
A definir também: mapa/rota (nós ramificados? rua point-and-click com pontos clicáveis?), duração da run, quantas batalhas por capítulo, HP que carrega e troca de Legado entre batalhas, tela de derrota/vitória e o que se mantém entre runs.

---

## Aba: Progressão e acessórios

Progressão roguelite e acessórios/equipamentos
Direção de Matheus (13/12/2026): progressão realmente satisfatória como a de Hades — o que o jogador melhora para facilitar a run — e um campo extenso de acessórios/equipamentos que melhoram o sistema de combate geral, como Enter the Gungeon, com combinações entre itens. Conteúdo ainda A definir; esta aba registra a direção, os exemplos dados por ele e a estrutura.
Regra importante: 1MORE só como item
1MORE, Baton Pass e Ataque Total NÃO são regras base do jogo — foram invenção de protótipo (puxados de Persona), removidos a pedido de Matheus. Fraqueza na regra base é só +25% de dano. Mas um acessório/equipamento obtido na run pode conceder algo como “1MORE ao acertar fraqueza” ou “executar uma magia uma segunda vez” — como item, não como regra.
Progressão da run (estilo Hades) — a definir
EixoPerguntas em aberto
Melhorias temporárias da runO que se escolhe após batalhas/salas? Bênçãos por Legado? Aumento de HP/Mana máxima (a HUD já reserva espaço para passar de 10 esferas)?
Progressão permanente entre runsMoeda permanente compra o quê? Desbloqueio dos 3 Legados próprios por protagonista ao concluir runs (GDD §39.6) — distribuição a fechar.
EconomiaMoedas da Fortuna são a moeda da run; existe moeda permanente separada? Preços, fontes e ralos.
DificuldadeEscala por capítulo/andar, modificadores opcionais, recompensa por risco.
Acessórios/equipamentos (estilo Gungeon) — a definir
Exemplos dados por Matheus (direção, não itens fechados): acessório que dá turno extra (tipo 1MORE) ao acertar fraqueza; acessório que executa uma magia uma segunda vez. Campo extenso, com combinações/sinergias entre acessórios.
Campo por acessórioEstado
Nome, ícone/arte, raridade, fonte (sala/loja/chefe)A definir
Efeito no combate geral e gatilho exato (com travas anti-loop do GDD §32)A definir
Sinergias/combinações com outros acessórios e com LegadosA definir
Limite de acessórios equipados, troca/descarte, custo em moedasA definir

---

## Aba: Protótipos e HUD

Protótipos e HUD
Protótipo de combate jogável (atual)
Abrir protótipo de combate

Feito do zero em 13/12/2026, sem reaproveitar o protótipo antigo (Rua Central escura, personagens de tamanhos diferentes — descartado por Matheus).
Direção visual aprovada: tipo Omori, limpa — rua colorida de dia, hip hop/quadrinhos/street/grafite, inimigos no centro da cena, cartas grandes dos 4 embaixo com arte no Legado equipado. (Expedition 33 e Brave Exvius foram referências exploradas; o primeiro conceito, Omori, foi o escolhido.)
3 fases por tier para verificar roupas, símbolos e regras: Fase 1 Atitude/Resiliência/Resoluto/Rebeldia · Fase 2 Fundação/Sombras/Renovação/Fortuna · Fase 3 Cultivo/Vínculo/Marés/Fluxo. Na Fase 3, o Vínculo pede selecionar o Parceiro de Dança no início da batalha.
Magias aplicando os efeitos do compêndio (Raio ricocheteando nos adjacentes, Queimadura, Geada rumo a Congelamento, No Pain, No Gain com buffs/Combo), reações elementais, escudos e selos de status visíveis com acúmulos/turnos em quem foi afetado; 4 inimigos para a adjacência aparecer.
Veredito de Matheus: “bem melhor para um protótipo, ainda cru; só funciona bem até”. Simplificações do protótipo estão listadas na tela “? Regras” do próprio jogo.

Conceito aprovado de combate (direção Omori limpa)
Os 4 conceitos de combate explorados antes da escolha

HUD de combate — especificação de Matheus
Barra CTB no topo, mostrando a ordem e quem é o próximo.
Cartas dos 4 embaixo, cada uma com: nome do personagem; arte do Legado Primário em destaque; espaço menor para o Secundário (símbolo no canto); HP em barra (não esferas); Mana em 10 esferas, com espaço reservado para aumento do máximo (ex.: 10 + 2 espaços — Fluxo Primário já leva o teto a 12).
Menu de habilidades pequeno, só aparece no turno do personagem — nada de menu ocupando espaço o tempo todo, nada apertado/poluído.
Indicadores visíveis de controle/buff/debuff em aliados e inimigos (selos com acúmulos e turnos restantes).
Indicador de fraquezas num canto da tela: desenho padronizado sem fundo, pequeno, mostrando quem é fraco a quê (11 tipos, cor própria por tipo — Físico cinza escuro, Não Elemental prateado, Sorte colorido; tabela em Gameplay 2.4). Não colocar a fraqueza embaixo do nome de cada inimigo [Matheus]. Desenho final ainda a definir a partir das referências de ciclo elemental que ele enviou.
Números de dano sobre o alvo, na paleta oficial fechada por tipo de dano (Gameplay 2.4.1): mesma fonte pixel, sem +/−, sem enfeites, só o gradiente muda.
Personagens todos do mesmo tamanho (mesma moldura/altura, pés alinhados).

A definir: HUD de exploração (point-and-click/cena fixa) e HUD de escolha de rota — Matheus pediu ideias variadas para decidir; feedback visual de golpe (animação e reação ao status) ainda cru no protótipo — a paleta dos números de dano já está fechada (Gameplay 2.4.1), faltam fonte/animação do número e o desenho do indicador de fraquezas no canto da tela.
Tracker dos Legados
Artefato de acompanhamento das artes (65/65, com 3 peças “por enquanto”), no mesmo espírito visual deste documento: grade dos 4 personagens por Legado, símbolos, progresso. Foi nele que Matheus notou a diferença de dimensão do Ren, corrigida com moldura/altura padronizadas e pés alinhados, artes originais intactas.
Histórico de protótipos descartados: rua point-and-click escura com personagens de tamanhos diferentes; combate antigo com 1MORE/Baton Pass/Ataque Total como regra (removidos — não eram do jogo); versões “apertadas/poludídas” do layout Omori antes dos ajustes de HUD.

---

## Aba: Decisões e pendências

Decisões e pendências
Pendências (tracker)
#PendênciaEstado / próximo passo
1Habilidades imutáveis de Mana 1, 2, 4 e 5 dos 8 Legados restantes (Fases 2 e 3) + ícone de cada habilidade; animação de todas as habilidades (incl. as da Atitude, da Resiliência, do Resoluto e as mutáveis de custo 3)Fase 1 completa Habilidades e ícones da Atitude (1–5 Mana), da Resiliência (10–50% HP máximo, fundo azul escuro), do Resoluto (1–5 Mana) e da Rebeldia (custos dobrados 2/4/6/8/10 Mana) definidos/aprovados em 13/12/2026 (aba Legados, descrição à frente/ao lado dos ícones). Restam 8 Legados; prioridade atual dele, antes de inimigos. Um Legado por vez, avisando conflitos com outros Legados.
2Inimigos: famílias da cidade, fraquezas, comportamento; chefões por capítuloA definir Adiado por decisão dele.
3Tipos de sala, rota/mapa, recompensas; HUD de exploração e de rota (ideias variadas a decidir)A definir
4Progressão roguelite (estilo Hades) e acessórios/equipamentos com combinações (estilo Gungeon)A definir
5Moedas/economia completa: fontes, preços, moeda permanente vs. da runA definir Base: moeda de combate até 10/batalha, converte 1:1.
6Obtenção de Legados/habilidades na run; Alfaiates (raridade, frequência, distribuição); troca de Primário/Secundário entre batalhasA definir
7Lore: nome do mundo; por que os deuses escolheram os quatro e seus limites; nomes definitivos das 12 Arcanas; pai dos gêmeos; passado de Serah; investigação de Melody; nomes de eventos/funções; roteiro dos capítulos 1–3 + finalA definir
8Distribuição dos 3 Legados próprios de cada protagonista entre runs e disponibilidade aos demaisA definir
9Balanceamento: dano, HP, SPD, tetos (Queimadura 30, Veneno 25, Geada 10 p/ Freeze etc.) — valores atuais são régua de playtestPlaytest Ajustar jogando várias lutas seguidas.
10Feedback visual: animação de golpe, reação a status, fonte/tamanho/animação do número de dano e desenho do indicador de fraquezas no canto da tela (sem fundo, pouco espaço); animações frame a frame (pausadas em 09/12, não reabrir sem pedir)Paleta de dano fechada Gradientes exatos por tipo em Gameplay 2.4.1 (13/12/2026, por enquanto). Restam fonte definitiva, animação do número, crítico/cura e o desenho do indicador de fraquezas.
11Peças de arte “por enquanto”: símbolo sem Legado, símbolo do Fluxo (redondo, não definitivo), Serah RebeldiaPor enquanto Revisar quando ele pedir.
12Sequência do Ren (Atitude → Renovação → Marés): Matheus em dúvida se combinaA confirmar
13Alturas, idades exatas, cor de olhos de Ren/Leo e classe inicial narrativa (prancha visual não é cânone)A definir
15Rebeldia após custos dobrados: gasto opcional em Rebeldia+Fluxo (continua 1–10 substituindo o 6, ou dobra?), custo de repetição de Rebeldia+Fortuna (2 ou 4?) e teto do bônus permanente da Nova Flare (+0,1%/acúmulo)A confirmar Não inventar; perguntar a Matheus / balancear em playtest.
16Variantes dos ícones mutáveis: criar as 12 variantes de cada mutável no padrão aprovado em 14/12/2026 (mesmo desenho-mestre + paleta do Secundário na imagem toda + elemento do Secundário transbordando do canto inferior direito, sem escrita), começando pelos 4 da Fase 1; depois Fases 2–3 quando os ícones-base existirem5 salvas Raio em Cadeia + Atitude/Resiliência/Resoluto/Rebeldia (4/12) e No Pain, No Gain + Atitude (1/12, por enquanto) na aba Artes. Restam 8 Secundários do Raio em Cadeia, 11 do No Pain, No Gain e as variantes dos outros mutáveis — bem parecidas com as salvas, um Legado por vez, revisão de Matheus.
14Nome dos inimigos-placeholder do protótipo (“Constructos”) colide com a invocação da FundaçãoA definir

Decisões fechadas (não reabrir sem Matheus pedir)

Novidades e contribuições (14/12/2026): atualização nova = bolinha vermelha pulsante na aba + selo NOVO no trecho alterado; o sinal some no aparelho de quem já viu. Toda edição de conteúdo registra a novidade em ATUALIZACOES (Guia para IA, seção 9). Colaboradores enviam imagens/ideias pela aba Contribuições em pacote .zip para aprovação do Matheus; aprovado, entra na aba de destino e vira novidade registrada.
Fraquezas naturais e selos elementais (13/12/2026, vale por enquanto): Fogo > Gelo/Botânico · Gelo > Botânico/Água · Água > Fogo/Terra · Raio > Água · Terra > Raio/Fogo · Botânico > Terra/Água · Sagrado <> Trevas · Físico e Não Elemental neutros (sem fraqueza/resistência natural) · Sorte ignora fraqueza e compensa no crítico. 11 selos pequenos de cor própria; em combate, o indicador de fraquezas vai num canto da tela (desenho sem fundo, a definir), não embaixo do nome de cada inimigo: Físico cinza escuro, Não Elemental prateado, Terra cobre, Sagrado dourado, Sorte trevo todo colorido com fundo colorido. Magnitude da fraqueza natural ainda a fechar em playtest.
Paleta dos números de dano fechada (13/12/2026, por enquanto): número sobre o alvo na cor/gradiente do tipo de dano, padrão técnico único (mesma fonte pixel, contorno fino, sem +/−, sem enfeites). Raio amarelo vivo/ciano, Sorte arco-íris e Botânico verde aprovados; Sagrado dourado brilhante, Não Elemental prateado brilhante, Físico cinza escuro fosco, Terra vermelho cobre/marrom, Trevas roxo/vinho escuro, Água azul com roxo, Fogo amarelo/laranja vivo/vermelho, Gelo azul claro/violeta. Hex exatos e prancha: Gameplay 2.4.1. Não recolorir sem Matheus pedir.
Ícones separados + variantes da mutável (padrão fechado em 14/12/2026): cada ícone de habilidade é um arquivo individual — folhas com os 5 ícones juntas removidas, não recriar. Cada mutável terá 12 variantes do mesmo desenho (uma por Secundário, incluindo A+A). Método aprovado por Matheus nas primeiras 4: desenho-mestre intacto e reconhecível (sem redesenhar/desfigurar), paleta do Secundário aplicada na imagem toda (não só em partes) e elemento do Secundário transbordando/dominando o ícone a partir do canto inferior direito (posição fixa: fogo na Rebeldia, gelo no Resoluto, raios na Atitude); sem escrita nenhuma, só o ícone (custo/nome só na descrição ao lado); arquivo icone-{primario}-{custo}-{mutavel}--{secundario}.webp. Salvas: Raio em Cadeia + Atitude/Resiliência/Resoluto/Rebeldia (4/12) — nos outros, fazer bem parecido com essas, um Legado por vez (regra completa e galeria: aba Artes e símbolos).
Banco de imagens: toda imagem do site é baixável no arquivo original (botão em cada imagem) e em ZIP completo/por categoria, organizado em pastas com LEIAME e manifest para a IA usar no protótipo sem perder qualidade (Guia para IA, 4B).
Fraqueza a X = +25% de dano do elemento, 2 turnos. Sombras: +10% de dano de Trevas por tipo de debuff ativo no alvo (teto +50% é playtest).
Mutável custa 3 de Mana (exceto Resiliência 30% do HP máximo, Fluxo gasto opcional 1–10 escolhido pelo usuário sem consumir toda a Mana, e Rebeldia 6 de Mana porque todos os custos dela dobram). Overdrive: Dano Final = Dano Base × (1 + 0,05 × Mana), sem ×1,25. Teto de Mana 12 com Fluxo Primário; pontos 11–12 são reserva.
Habilidades por custo 1–5, imutáveis exceto a de custo 3 (mutável) — decisão de 13/12/2026 que substitui o registro anterior de 1–10. Estrutura: 1 utilidade barata, 2 dano focado/buff-debuff confiável, 3 mutável, 4 área/controle/combo com a passiva, 5 assinatura; custo maior = efeito maior, nunca só dano maior; cada conjunto conversa com a proposta do Legado, sem invadir outro.
Atitude fechada em 13/12/2026 (identidade: Eletrocussão, dano de raio, aceleração de CTB): 1 Faísca Condutora só dano de raio, sem aplicar Eletrocussão (acelera contador existente); 2 Passo Voltaico dano + avanço de CTB + Eletrocussão; 3 Raio em Cadeia (mutável) sem Vulnerabilidade Mágica na base — Vuln. Mágica só em Atitude+Fluxo; 4 Sobrecarga em Rede consome as Eletrocussões, +10% de prontidão do usuário por consumida; 5 Descarga Final grande dano em todos os eletrocutados, zera os contadores aplicando a descarga, reaplica Eletrocussão em 10 após o fim do turno (anti-loop) e +3% de prontidão do time todo por consumida. Ícones aprovados: paleta do Legado, fundo azul-marinho, borda ciano, complexidade subindo com o custo sem exagero, sem escrita nenhuma (só o ícone), 1 Mana = raio simples.
Resiliência fechada em 13/12/2026 (identidade: pagar HP em vez de Mana, Tensão Muscular, Combo, vampirismo; custos em % do HP máximo): 10% Aquecimento dano físico leve +1 Tensão; 20% Série Pesada dano físico + Combo +1; 30% No Pain, No Gain (mutável) 2 buffs aleatórios, Combo garantido e ataque básico; 40% Falha Muscular dano físico pesado com +5% de dano por acúmulo de Tensão, sem consumir as cargas; 50% Corpo no Limite consome toda a Tensão (+10% de dano por acúmulo consumido), dano físico massivo, HP pago não volta, escudo igual à metade do HP pago, Contra-ataque por 2 turnos e buff de roubo de vida por 2 turnos. Ícones aprovados: branco/azul/vermelho sobre fundo azul escuro (Matheus pediu manter o azul escuro, não fundo branco), complexidade subindo com o custo, sem escrita nenhuma (só o ícone); no documento, descrição à frente/ao lado dos ícones.
Resoluto fechado em 13/12/2026 (identidade: Geada→Congelamento, escudos, Melt): 1 Lasca de Gelo dano de Gelo leve +1 Geada; 2 Muralha Fria escudo de 15% do HP máximo por 2 turnos num aliado, atacante direto recebe +2 Geada uma vez por atacante enquanto o escudo durar; 3 Cristais de Gelo (mutável) 2 cristais, +2 Geada cada; 4 Nevasca Dirigida dano de Gelo em todos +2 Geada em cada, sem atraso de prontidão direto (a Geada já reduz SPD; atraso de CTB é das Marés); 5 Sentença Glacial (renomeada de “Zero Absoluto Menor” para não colidir com o A+A Zero Absoluto) congela o alvo principal se ele tiver 5+ Geada, senão — ou se imune — +5 Geada, e espalha metade da Geada dele para os adjacentes. Ícones aprovados: paleta azul/ciano/branco sobre fundo azul-marinho, borda ciano, estilo limpo da Atitude, complexidade subindo com o custo, sem escrita nenhuma (só o ícone); descrição à frente/ao lado dos ícones. Nota para a Fundação: Matheus planejava o Construtor baseado em escudo, mas com a Muralha Fria no Resoluto a Fundação pode ser baseada em defesa — decidir na vez dela.
Rebeldia fechada em 13/12/2026 — Fase 1 completa (identidade: acumular Queimadura e explodir em burst; todos os custos de Mana dobram, base 1/2/3/4/5 = 2/4/6/8/10 gastos, inclusive a mutável, compensando no multiplicador de dano/passiva +50% de Dano Mágico de Fogo): 2 Fagulha Rebelde dano de Fogo +1 Queimadura; 4 Incêndio (ex-Riff Incendiário, sem guitarra) dano de Fogo no principal e adjacentes, +2 Queimadura no principal; 6 Bola de Fogo (mutável) +3 Queimadura e Combustão Espontânea (+1% de dano por Queimadura já no alvo, sem consumir); 8 Combustão Controlada consome metade das Queimaduras do alvo para dano imediato proporcional; 10 Nova Flare (sem guitarra nem coroa) consome todas as Queimaduras de todos os inimigos com dano massivo proporcional em cada um e +0,1% de dano permanente na run por acúmulo consumido (não 1%). Ícones aprovados: evolução de chama na paleta da Rebeldia sobre fundo escuro, borda laranja, sem escrita nenhuma (só o ícone), arquivos individuais separados; descrição à frente/ao lado dos ícones.
Prontidão [13/12/2026]: barra CTB de 0% a 100%; prontidão é onde ela recomeça após a ação. Todo dano de raio acelera a Eletrocussão de quem já está eletrocutado, sem aplicar o estado por si só.
A+B ≠ B+A; 144 combinações ordenadas. A+A sem limite de usos por batalha, com unicidade na equipe (um usuário por A+A; A+A diferentes coexistem).
Vínculo: Parceiro de Dança definido no início da batalha (Primário ou Secundário); troca é ação livre custo 0, 1× por turno do usuário, sem perder o turno; parceiro caído vira substituto aleatório até o usuário escolher. Passo Sincronizado +15% SPD para a dupla; Harmonia −1 de custo na próxima habilidade. Vínculo+Resiliência = 30% HP.
Combate: direção Omori limpa, rua colorida hip hop/quadrinhos/street/grafite; CTB no topo com próximo; cartas com nome, Primário em destaque, Secundário menor; HP em barra; Mana em 10 esferas com espaço para passar de 10; menu de habilidades pequeno só no turno; personagens do mesmo tamanho.
Exploração: cena fixa desenhada/point-and-click colorida; HUDs separadas para exploração, rota e combate (a desenhar).
Arte: pixel art detalhada estilo Scott Pilgrim neon, proporção adulta; rosto sprite pixel original; fundo liso; paleta do Legado é lei; um Legado por vez, revisar um personagem de cada vez; símbolos grafite wildstyle neon sem setas.
Seleção usa arte padrão; combate usa arte do Legado Primário equipado. Qualquer personagem pode usar o Legado de outro.
Propostas de playtest do compêndio aceitas em 11/12/2026 (economia de Mana/HP, régua de dano/cura, tetos de invocação/escudo/SPD, tetos de status), exceto o limite de A+A 1×/batalha, vetado e substituído pela unicidade na equipe.

Removido / substituído (não voltar)

Removido 1MORE, Baton Pass e Ataque Total como regra base — invenção de protótipo via Persona, nunca aprovada por Matheus. Só podem existir como efeito de acessório/equipamento obtido.
Descartado Protótipo antigo: Rua Central escura point-and-click, personagens de tamanhos diferentes, layouts apertados/poludídos.
Substituído Predominância por cópias/peças → escolha direta do Primário. Plantas com Hits → HP próprio. Molhado acumulável → binário. 11 classes → 12 com Streetwear/Fluxo. GDD §20 (Fluxo Secundário consome toda a Mana) → gasto opcional. Cegueira 50% (GDD) → 40% (revisado). Custos de mutável 2/3/4 → 3 (exceto Resiliência/Fluxo). Imutáveis 1–10 → 1–5.
Correções numéricas do compêndio (escala CTB 5/10/15/20%, tetos, anti-loop, lista fechada de debuffs/buffs, coexistência Campo/Spotlight/invocações/parceiro) estão registradas no registro de correções de 11/12/2026 e aplicadas nas regras da aba Gameplay.

Fontes deste documento

GDD consolidado de 15/10/2026 (mecânica §1–36; lore/terminologia/personagens §37–42).
12 documentos revisados dos Legados (01 Rebeldia … 12 Vínculo v2) e revisão do Fluxo de 10/12/2026.
Compêndio dos Legados — Versão Coesa (11/12/2026) e Registro de Correções (11/12/2026).
Status de roupas/símbolos (12–13/12/2026): 65/65 artes; status do padrão e sequência de liberação (11/12/2026).
Decisões de Matheus registradas em conversa até 13/12/2026 (HUD, 3 fases, remoção de 1MORE/Baton Pass/Ataque Total, habilidades 1–5, capítulos, inimigos/salas/progressão/acessórios como campos; em 13/12/2026 à tarde: conjuntos completos da Fase 1 — Atitude, Resiliência, Resoluto e Rebeldia — com ícones (Resiliência em fundo azul escuro, descrição à frente dos ícones; Resoluto com Sentença Glacial condicionada a 5+ Geada e nota Fundação escudo vs. defesa; Rebeldia com custos dobrados 2/4/6/8/10, Incêndio e Nova Flare, +0,1% permanente na run por Queimadura consumida), prontidão/CTB 0–100%, dano de raio acelerando Eletrocussão, correção da Vulnerabilidade Mágica do Raio em Cadeia e a aba Guia para IA).

Atualizado em 14/12/2026. Ao decidir algo novo, atualizar a aba correspondente e esta lista de pendências — nenhuma informação é demais.

---

