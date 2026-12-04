# Despensa

Aplicativo estático para GitHub Pages, instalável como PWA em navegadores compatíveis. Sem servidor, contas, dependências externas ou histórico.

## Publicar

1. Crie um repositório no GitHub (por exemplo, `despensa`).
2. Extraia o ZIP e envie **todos os arquivos** diretamente à raiz do repositório, incluindo `index.html`, `style.css`, `icons.js`, `app.js`, `sw.js`, `manifest.webmanifest` e os ícones. Não envie o ZIP como único arquivo.
3. Faça o commit. Em Settings > Pages, selecione Deploy from a branch, branch `main` e pasta `/(root)`; salve.
4. Abra o endereço informado pelo GitHub Pages. No iPhone, use Safari > Compartilhar > Adicionar à Tela de Início. No Android, use o menu do navegador > Instalar aplicativo (quando disponível).

## Usar

- Os 41 alimentos iniciais começam em Ausentes. Informe o estoque real tocando nos quadrinhos.
- Despensa: disponíveis e acabando. Ausentes: sem estoque. Mercado: somente os itens marcados individualmente para compra, mesmo se disponíveis.
- Toque em um alimento para mudar sua disponibilidade ou sua inclusão no Mercado. O amarelo e o símbolo de alerta indicam que está acabando. O carrinho indica seleção para compra.
- No Mercado, um toque marca como comprado, disponibiliza o alimento e remove sua seleção. A opção Desfazer aparece por alguns segundos.
- Pressione um quadrinho por cerca de meio segundo e arraste para reorganizar. Na Despensa e em Ausentes, o painel também oferece controles Anterior/Próximo.
- O botão + abre o cadastro de alimentos com 59 ícones vetoriais coloridos; o painel de cada alimento permite editá-lo ou excluí-lo.
- O botão de configurações alterna entre Verde botânico, Azul mediterrâneo e Terracota e oliva.

## Armazenamento e funcionamento offline

O estado atual, a ordem, os ícones, a lista de compras e o tema são armazenados no `localStorage`. Não há sincronização entre celulares, usuários ou navegadores. Limpar os dados do site pode apagar o cadastro. O service worker é destinado a funcionamento offline depois de uma primeira abertura online bem-sucedida em HTTPS.

## Validação

Testes em Chromium com viewport móvel e toque emulado: 41 itens, cinco colunas, transferência entre páginas, Mercado, desfazer, cadastro, edição, exclusão, troca de tema e arrastar. As gravações foram verificadas com armazenamento simulado. A política do navegador no ambiente de teste bloqueou navegação local; a instalação PWA e o service worker ainda devem ser confirmados no GitHub Pages. Não foi realizado teste em iPhone físico.
