# Gameplay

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
