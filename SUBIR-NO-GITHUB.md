# Subir no GitHub — passo a passo

## Antes de começar
- Faça isso no PC. Pelo celular, subir 150+ arquivos em pastas é bem chato.
- Baixe o ZIP corrigido (`rpg-urbano-github-v2.zip`) e extraia. Vai aparecer a pasta `rpg-urbano-github`.
- Atenção: se o repositório for **público**, qualquer pessoa pode ver e baixar tudo (documento e imagens). É assim que o site do GitHub Pages funciona para visitante sem login.

## 1. Criar o repositório
1. Entre no GitHub e clique em **New repository**.
2. Nome sugerido: `rpg-urbano`.
3. Marque **Public** (para o Pages gratuito e o download sem login funcionarem).
4. **Não** marque "Add a README file" nem .gitignore/licença — o pacote já traz tudo, e um README criado lá pode dar conflito na subida.
5. Clique em **Create repository**.

## 2. Subir os arquivos
O que sobe é o **conteúdo de dentro** da pasta `rpg-urbano-github` — não o ZIP, e não a pasta de fora. Na raiz do repositório têm que ficar, lado a lado: `README.md`, `AGENTS.md`, `index.html`, `.nojekyll`, `SUBIR-NO-GITHUB.md` e as pastas `documento/`, `legados/`, `imagens/`, `animacoes/`, `contribuicoes/`, `site/`.

- **Jeito mais fácil (GitHub Desktop):** instale o GitHub Desktop, faça login, **File → Clone repository** e escolha o repositório que você criou. Copie o conteúdo de dentro de `rpg-urbano-github` para dentro da pasta clonada. Volte ao GitHub Desktop, escreva uma mensagem (ex.: "Migração inicial do RPG") e clique em **Commit to main** e depois **Push origin**.
- **Pelo site do GitHub:** na página do repositório vazio, clique em **uploading an existing file**, abra a pasta `rpg-urbano-github`, selecione **tudo que está dentro dela** e arraste para a janela. Confira se as pastas foram junto antes de confirmar com **Commit changes**. Se o site recusar por quantidade de arquivos, use o GitHub Desktop.

Confira no repositório: `index.html` e `.nojekyll` na raiz, `documento/` com 13 arquivos, `legados/` com 12, `imagens/` com as artes.

## 3. Ligar o site (GitHub Pages)
1. No repositório, **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Branch: **main**. Pasta: **/ (root)** — não existe opção `/site`; é a raiz mesmo, o `index.html` da raiz leva para `site/`.
4. **Save** e espere 1–2 minutos. O endereço aparece nessa mesma tela, algo como `https://SEU-USUARIO.github.io/rpg-urbano/`.

## 4. Testar como visitante
1. Abra o endereço do Pages em **aba anônima** (deslogado).
2. Confira se as imagens aparecem na galeria e nos ícones.
3. Clique para baixar o documento completo e uma imagem, e confirme que o arquivo **salvou de verdade** na pasta de downloads, com nome e tamanho.
4. Só depois desse teste passar é que vale despublicar o site atual.

## Se algo der errado
- Site abre mas imagens quebradas: provavelmente subiu a pasta de fora (`rpg-urbano-github/` dentro do repositório) em vez do conteúdo dela. A raiz do repositório tem que ter `index.html` direto.
- 404 no endereço do Pages: confira se a pasta escolhida foi `/ (root)` e espere mais um pouco; a primeira publicação demora.
- Me mande o link do repositório que eu confiro a estrutura e o site deslogado com você.
