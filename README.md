# Despensa 1.1

Aplicativo estático para GitHub Pages, instalável como PWA em navegadores compatíveis. Sem servidor, contas, dependências externas ou histórico.

## Publicar

1. Crie um repositório no GitHub (por exemplo, `despensa`).
2. Extraia o ZIP e envie **todos os arquivos** diretamente à raiz do repositório, incluindo `index.html`, `style.css`, `icons.js`, `app.js`, `sw.js`, `manifest.webmanifest` e os ícones. Não envie o ZIP como único arquivo.
3. Faça o commit. Em Settings > Pages, selecione Deploy from a branch, branch `main` e pasta `/(root)`; salve.
4. Abra o endereço informado pelo GitHub Pages. No iPhone, use Safari > Compartilhar > Adicionar à Tela de Início. No Android, use o menu do navegador > Instalar aplicativo (quando disponível).

## Atualizar da versão 1.0

Extraia o pacote e substitua os arquivos existentes no mesmo repositório GitHub. Não apague os dados do site nem reinstale o aplicativo. O identificador de armazenamento local permanece `despensa.v1`, preservando os dados no mesmo endereço e navegador. Abra o aplicativo online e recarregue se a versão anterior ainda estiver aparecendo.

## Usar

- Os 41 alimentos iniciais começam em Ausentes. Informe o estoque real tocando nos quadrinhos.
- Despensa: disponíveis e acabando. Ausentes: sem estoque. Mercado: somente os itens marcados individualmente para compra, mesmo se disponíveis.
- Toque em um alimento para mudar sua disponibilidade ou sua inclusão no Mercado. O amarelo e o símbolo de alerta indicam que está acabando. O carrinho indica seleção para compra.
- No Mercado, um toque marca como comprado, disponibiliza o alimento e remove sua seleção. A opção Desfazer aparece por alguns segundos.
- Pressione um quadrinho por cerca de meio segundo e arraste para reorganizar. Na Despensa e em Ausentes, o painel também oferece controles Anterior/Próximo.
- O botão + abre o cadastro de alimentos com 59 ícones vetoriais coloridos; o painel de cada alimento permite editá-lo ou excluí-lo.
- O botão de configurações alterna entre Verde botânico, Azul mediterrâneo e Terracota e oliva.
- Toque no alimento e em Cor do quadro para escolher uma das oito cores do tema ou uma cor personalizada. O alerta de acabando permanece; cores personalizadas mantêm seu fundo, com borda amarela e símbolo de alerta. As cores da paleta acompanham o tema e os estados.
- Excluir alimento agora também está diretamente no painel do alimento, com confirmação e opção temporária de desfazer.

## Exportar e importar

Em Configurações > Dados e ChatGPT > Exportar despensa e compras, copie o texto com os três grupos (em casa, ausentes e lista de compras), baixe um TXT ou baixe um JSON completo. O JSON inclui IDs, nomes, ícones, estados, seleção de mercado, cores, ordem e tema. Não há registro histórico.

Em Importar arquivo JSON, selecione um backup ou um arquivo criado pelo ChatGPT. Mesclar / atualizar mantém os alimentos não presentes no arquivo e os campos não informados, identifica os existentes pelo ID ou nome (sem distinção de acento e caixa) e acrescenta novos. Substituir tudo restaura apenas os alimentos do arquivo, na ordem fornecida, e o tema se informado. Revise a prévia e confirme. Um arquivo inválido não altera os dados. Recomenda-se exportar um backup antes de substituir tudo.

Exemplo de JSON parcial para mesclar:

```json
{"foods":[{"name":"Tomate","status":"available","market":false},{"name":"Bacon frito","status":"missing","market":true}]}
```

Os estados são `available` (disponível), `low` (acabando) e `missing` (ausente). `market` indica se foi selecionado para compra. Para novos alimentos, campos não informados usam os padrões do aplicativo; para editar ícones, use identificadores existentes no backup. Cores aceitam índice 0 a 7 (paleta do tema) ou hexadecimal #RRGGBB. O painel de importação também oferece instruções copiáveis para o ChatGPT.

## Armazenamento e funcionamento offline

O estado atual, a ordem, os ícones, a lista de compras e o tema são armazenados no `localStorage`. Não há sincronização entre celulares, usuários ou navegadores. Limpar os dados do site pode apagar o cadastro. O service worker é destinado a funcionamento offline depois de uma primeira abertura online bem-sucedida em HTTPS.

## Validação

Versão 1.1: testes de interação em Chromium com viewport móvel e armazenamento simulado passaram para cores de paleta e personalizadas, destaque de estoque baixo, conteúdo de exportação TXT e JSON, cópia simulada, importação por mesclagem e substituição, validação de arquivo inválido, exclusão/desfazer, persistência simulada, cadastro, edição e Mercado. Navegação local bloqueada pela política do ambiente; o download real, a área de transferência nativa, o armazenamento real e o service worker precisam ser confirmados após publicação. Não foi realizado teste em iPhone físico.
