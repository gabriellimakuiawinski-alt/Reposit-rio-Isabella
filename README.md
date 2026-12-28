# Isabella Kuiawinski · site portfólio

Site estático (HTML, CSS e JavaScript puros). Não precisa de instalação nem de build: abra `index.html` no navegador ou publique a pasta em qualquer hospedagem estática (GitHub Pages, Netlify, Vercel).

## Onde editar

| O quê | Arquivo |
| --- | --- |
| WhatsApp, Instagram, e-mail e mensagens automáticas | `assets/js/config.js` |
| Serviços, categorias, trabalhos e marcas | `assets/js/conteudo.js` |
| Textos da abertura, Sobre mim e Contato | `index.html` |
| Cores, fontes e layout | `assets/css/styles.css` (cores no topo, em `:root`) |

Campos de contato vazios não aparecem no site. Sem número de WhatsApp, os botões "Solicitar orçamento" levam até a seção de contato.

## Fotos e vídeos

As fotos ficam em `assets/img/fotos/`. Para trocar uma foto, salve a nova com o mesmo nome:

```
selfie-vermelha                           abertura (horizontal)
selfie-branca                             foto da seção Sobre mim
retrato-cachos, canga-verde, retrato-coque,
retrato-costas, faixa-mirante, sobre-2,
trilha-mata, montanha                     tira de fotos depois do Sobre mim
fora-1                                    foto da seção Fora das telas
fotos dos serviços                        campo "imagem" de cada serviço em conteudo.js
mar-poster.jpg                            quadro mostrado antes do vídeo do mar carregar
```

Capas dos trabalhos: `assets/img/capas/`. Vídeos: `assets/video/mar.mp4` (o vídeo no arco do contato) e `assets/video/mar-fundo.mp4` (textura de mar desfocada no fundo, recortada do mesmo vídeo). Os dois vão e voltam para o loop não ter corte, e só tocam quando estão na tela.

Antes de subir fotos novas, exporte em JPG com até 1800 px no lado maior.

## Adicionar um trabalho

Em `assets/js/conteudo.js`, dentro de `trabalhos: [ ]`:

```js
{
  titulo: "Nome do conteúdo",
  categoria: "beleza",            // beleza, moda, saude, eventos, viagem ou criacoes
  capa: "assets/img/capas/arquivo.jpg",
  url: "https://www.instagram.com/reel/...",
  tipo: "reels",                  // reels, video ou post
  descricao: ""                   // opcional
},
```

Com `url`, o clique abre a publicação original em nova aba. Para abrir um vídeo no próprio site, preencha `video: "assets/video/arquivo.mp4"`.

Com `url`, o clique abre o Reel original. Sem `url`, a foto amplia no próprio site. As capas dos Reels ficam em `assets/img/capas/reel-XX.jpg`.

Para tirar um trabalho do site sem apagar, coloque `oculto: true` nele. Categoria sem trabalho visível não aparece.

## Logotipos

28 das 30 marcas já têm logotipo em `assets/img/logos/`, baixados dos sites oficiais das marcas, da Wikimedia Commons e do Seeklogo. Faltam Elseve e Mushin, que aparecem com o nome em tipografia. Os logos de Saint Germain, Scarlet e Braé foram recortados dos cards da bio da Isa.

Para trocar ou adicionar um logo, salve o arquivo (SVG ou PNG com fundo transparente) em `assets/img/logos/` e preencha o campo `logo` da marca em `conteudo.js`. Os logos aparecem nas cores originais.

## Cupons

Os cupons ficam em `cupons` no `conteudo.js`, com marca, código e logo. No site, tocar no cupom copia o código.

## Compartilhamento em redes sociais

Salve uma imagem 1200×630 em `assets/img/fotos/compartilhamento.jpg` e descomente a linha `og:image` no `<head>` do `index.html`. Ao publicar, troque o caminho pelo endereço completo do site.
