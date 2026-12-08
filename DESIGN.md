# Direcao visual do VIGIA-TI

## Referencia e limites
Referencia: https://horizonx.so/explore/trading-dashboard
Consulta com Firecrawl em 2026-12-08. A imagem anexada pelo usuario foi inspecionada diretamente. A pagina apresenta um conceito em Figma, sem demonstracao funcional. Os tokens de branding retornados pertencem a loja HorizonX e nao foram tratados como tokens do dashboard.

Observado na imagem: cards arredondados, numeros com peso alto, icones em controles circulares, navegacao lateral compacta e destaque azul em poucos blocos. Raios e espacamentos abaixo sao escolhas de implementacao, nao medidas extraidas do arquivo Figma.

## Regras aprovadas
- Preservar azul, branco e grafite existentes. Cores novas somente como apoio pontual.
- Tipografia sem serifa. Manrope local, corpo de 1rem com peso 500; titulos 600-750 e numeros principais 750.
- Cards com raios entre 18 e 24px; botoes de acao arredondados e icones Phosphor Regular.
- Sem faixas coloridas nas bordas dos cards ou da navegacao.
- Distinguir titulos, dados, descricoes e rotulos por tamanho, peso e espacamento.
- Preservar funcionalidades, dados, ordem de secoes e distribuicao de conteudo entre abas.

## Navegacao
Desktop: botao ao lado do titulo alterna o menu expandido e o modo de icones. A escolha e salva em localStorage na chave vigia_sidebar_compact. Links mantem title e aria-label, com aria-current na aba ativa. Mobile continua com o menu existente, sem ocultar seus rotulos.

## Validacao
Conferidos no navegador: painel, catalogo, recolher e expandir menu e navegacao com icones. Sintaxe JavaScript e git diff --check aprovados. Layout mobile e preferencia de movimento reduzido definidos em CSS, sem validacao visual em dispositivo movel nesta rodada.
