# Relevo em 2 Cores — Gerador HueForge

App web estático (um único `index.html`, sem dependências) que transforma uma foto
em placa de relevo para impressão 3D estilo HueForge, com uma única troca de filamento.

## Como usar

1. Abra o `index.html` no navegador (ou a página publicada no GitHub Pages).
2. Clique ou arraste uma foto (JPG/PNG). A foto não sai do navegador.
3. Escolha as cores dos filamentos: cor escura embaixo, cor clara em cima.
   Use o mesmo material nas duas (PLA+PLA ou PETG+PETG).
4. Ajuste largura, altura de troca, contraste, gamma e nitidez vendo a prévia.
5. Clique em **Baixar STL**.

## Fatiamento

- Camada 0,08 mm, primeira camada 0,16 mm, preenchimento 100%, sem suportes.
- Comece com a cor escura; adicione uma pausa na altura de troca
  (padrão 1,44 mm) na prévia fatiada, troque para a cor clara, purgue e continue.
- Não escale o eixo Z.

## Publicar no GitHub Pages

Crie um repositório, envie o `index.html` e ative Pages na branch principal
(Settings → Pages → Deploy from a branch). Nenhum build é necessário.
