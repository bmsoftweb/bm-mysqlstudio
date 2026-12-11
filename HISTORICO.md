# Histórico de versões

Mais recente primeiro. PATCH a cada envio ao GitHub; MAJOR/MINOR só quando pedido.

## 0.0.12 — 2026-12-10

- Dados da tabela: os botões Incluir, Clonar, Editar, Gravar, Descartar, Excluir e Recarregar saíram da barra de cima e viraram ícones no rodapé, depois de "Registro x de y" e de um "|" (+ ⧉ ▲ ✓ X − ↻). Clonar cria uma linha nova com os valores da atual, sem os campos chave (chave primária, auto_increment, calculados e únicos); Descartar desfaz o que não foi salvo sem ler a tabela de novo.
- Grades: clicar no título da coluna ordena crescente, decrescente e volta à ordem original. Nos dados da tabela a ordem vem do banco (vale para a tabela inteira, com Primeiro, Último e a rolagem); nos resultados de consulta, na tela.
- Grades: as colunas podem ser arrastadas pelo título para mudar de posição.
- Listas (select): seta no padrão dos apps BMsoft, chevron fino cinza que gira com a lista aberta, no lugar do triângulo preto.

## 0.0.11 — 2026-12-09

- Explorador: digitar o começo do nome localiza o primeiro item da lista que começa com ele (como no Explorer do Windows). As letras digitadas em sequência formam o texto ("sys" vai para a primeira tabela sys...), procurado entre os itens do mesmo nível; com uma pasta aberta e selecionada, dentro dela. O texto aparece no canto do explorador enquanto se digita.

## 0.0.10 — 2026-11-19

- Dicas (tooltips) no padrão BMsoft em todo o app: caixa escura com seta no lugar da dica nativa do navegador.

## 0.0.9 — 2026-11-17

- Dados da tabela: "Primeiro" e "Último" (botões do rodapé e Ctrl+Home/Ctrl+End) vão ao primeiro e ao último registro reais da tabela, não só aos já carregados. O Último abre direto a última página e conta as linhas ("Registro 400.000 de 400.000"); dali, as anteriores vêm ao rolar para cima.
- Campos no padrão do freteMicar: moldura cinza de 1px com cantos arredondados, além da barra âmbar (obrigatório) ou verde (opcional) à esquerda. A lista aberta do select tem a mesma moldura (Chrome/Edge 135+), com o texto centralizado no campo.

## 0.0.8 — 2026-11-16

- Grades: botões de navegação no rodapé (primeiro, anterior, próximo e último registro), como o navegador do cxGrid no app desktop. Nas tabelas lidas aos poucos, "Último" vai até a última linha já carregada, e chegar nela busca as próximas.

## 0.0.7 — 2026-11-15

- "Gerar com IA" (Claude) nas abas de consulta, view e function/procedure: o usuário descreve o que precisa e a IA escreve o SQL, o SELECT da view ou a rotina inteira (nome, parâmetros, opções e corpo). O resultado vai para o editor para revisão; nada é executado nem gravado sozinho. O que a IA assumiu aparece num aviso e na Saída.
- A estrutura do banco (tabelas, views, colunas, chaves, comentários e rotinas) é lida uma vez por conexão + banco e enviada junto com cada pedido. Relê sozinha depois de mudanças de estrutura feitas no app; "Reler estrutura" no diálogo cobre as feitas por fora.
- Nova variável `ANTHROPIC_API_KEY` (ver `.env.example`): sem ela, só o botão da IA avisa que falta configurar.

## 0.0.6 — 2026-11-13

- Explorador: "Truncar tabela..." no menu da tabela e "Truncar tabelas..." com várias selecionadas. Pede o nome (uma) ou a quantidade (várias) para confirmar. Tabela referenciada por chave estrangeira (erro 1701) pede uma segunda confirmação para truncar com a checagem desligada.

## 0.0.5 — 2026-11-12

- Aba de consulta: script com `DELIMITER` (triggers, procedures) roda como no cliente `mysql`. O texto ia inteiro para o servidor, que não conhece esse comando e dava erro 1064; agora, com uma linha `DELIMITER`, vai quebrado em instruções.

## 0.0.4 — 2026-11-11

- Editor de tabela: renomear uma coluna e mudar o tipo dela sai num único `ALTER TABLE` (`CHANGE COLUMN` com a definição inteira). Em dois comandos, a falha do segundo deixava a coluna renomeada no banco e o Aplicar seguinte dava "Unknown column".
- Editor de tabela: Default digitado sem aspas em coluna de texto, enum ou set (e data começando por dígito) vai entre aspas: `user` vira `'user'`.

## 0.0.3 — 2026-11-10

- App instalável (PWA), no modelo do crmWeb: manifesto, ícones (192, 512, adaptável e iPhone) e service worker sem cache; abre em janela própria.

## 0.0.2 — 2026-11-10

- Primeira versão web do MySQL Studio, convertida do desktop em Delphi para o stack do crmWeb (Vite + React + Express + mysql2), para rodar na Vercel com login.
- Login com e-mail e senha (a senha é definida no primeiro acesso) e conexões salvas por usuário, com a senha do MySQL cifrada ou só na memória do navegador.
- Explorador de banco de dados, aba de consulta com editor SQL e autocompletar, grade de dados editável, editores de tabela, view, procedure e function.
- Telas do servidor (sessões, variáveis, status, usuários e privilégios), comparação e sincronização de esquemas e de dados, backup, restauração e importação/exportação de CSV.
- Tabelas do app em `sql/001_criar_tabelas.sql` (reversão em `sql/001_criar_tabelas_reverter.sql`).
