## 3 FORMAS DE REALIZAR A DECLARAÇÃO:	
1. Entrar com o GOV
2. Criar uma nova declaração através de uma já existente, importando ela para o sistema
3. Iniciando declaração em branco, informando CPF e Nome
 
## O QUE DECLARAR SOBRE AS AÇÕES: 
1. Posição de ações no último dia de 2021
2. Todos os dividendos e JCP recebidos em 2021
3. Lucros ou prejuízos de vendas de ações em 2021
4. Provisões de JCP a receber
 
## ONDE ACESSAR OS DADOS? 
1. Informe de rendimentos da corretora de valores
2. Informe de rendimentos da bolsa de valores B3
 
## COMO ACESSAR PELO SITE DA B3?
Área do investidor > Digitar CPF -> Realizar login -> Menu -> Extratos
 
## PEGANDOS OS DADOS NECESSÁRIOS: 
### POSIÇÃO DE AÇÕES NO ÚLTIMO DIA DE 2021:
Menu -> Extrato -> Negociação-> Selecione as datas Jan-01-XXXX e Dez-31-XXXX -> Baixar como PDF/Excel

Menu -> Extrato -> Movimentações-> Selecione as datas Jan-01-XXXX e Dez-31-XXXX -> Baixar como PDF/Excel
 
Dentro do IRPF:
“Bens e Direitos” -> Novo -> Grupo: 03 - Participações Societárias -> Código: 01 - Ações (inclusive as listadas em bolsa) -> Localização: Brasil
 
No documento de negociação, copiar o código da empresa e pesquisa na tabela da B3. Lá será informado o CNPJ referente a empresa pesquisada.
 
Descrição (Texto padrão): 
XX (Número de Ações do final do ano) AÇÕES DE NOME DA EMPRESA COM PREÇO MÉDIO DE R$ XX. CUSTODIADAS PELA (corretora xxx)
 
Para o preço médio: 
**Caso esteja tudo em um mesmo ano**, o próprio arquivo informa o preço médio (Soma dos valores de compra / Número de ações compradas no ano). 
**Caso esteja em anos diferentes**: ((quantidade de ações do ano anterior * preço médio de compra do ano anterior) + (quantidade de ações do ano atual * preço médio de compra do ano atual)) / Total de ações.
 
E na corretora é colocado os dados referentes à instituição da empresa, escrito no arquivo da planilha B3. 
 
Depois inserir a situação no último dia do ano, que será referente a quantidade de ações * preço médio. 
 
### TODOS OS DIVIDENDOS E JCP recebidos em 2021
Menu -> Extrato -> Movimentação -> Selecionar Data -> Baixar em Excel

- Rendimento Isento e Não Tributável
No IRPF: Informar rendimentos isentos para poder declarar os dividendos. 	
Na planilha de dividendos: filtrar por dividendos -> Selecionar a empresa (produto) -> Somar todos os valores de dividendos recebidos. 

- Rendimento Sujeito à Tributação Exclusiva
No IRPF: Informar rendimentos exclusivos para poder declarar os dividendos. 	
Na planilha de dividendos: filtrar por juros sobre capital próprio -> Selecionar a empresa (produto) -> Somar todos os valores de juros de capital próprio. 
 
### LUCROS OU PREJUÍZOS DE VENDAS DE AÇÕES EM 2021
Negociação -> Selecionar Data -> Ver Resumo -> Baixar em PDF
 
**Temos 3 opções para a declaração de lucros ou prejuízos:** 
 
**Vendas Menores de 20K ao mês (Rendimentos Isentos e Não Tributáveis - Código 20)**
	No IRPF: Rendimentos isentos e não tributáveis.
Clicar em novo -> Código 20.

Saber o valor: 
Relatório de Negociação da receita federal. 
E calcular o lucro de todas as transações (se tiver) do arquivo. Entenda-se por lucro, referente a: A diferença positiva entre a compra de uma ação e uma venda dessa mesma ação. Exemplo: Comprei 2 ações por R$5,00 e vendi 1 por R$6,00, tive um lucro de R$1,00 real.  

Prejuízos:
No IRPF, ir em: Renda Variável -> Operações comuns / Day-Trade:
Mercado a vista - ações: Prejuízo referente ao mês da venda.
Na planilha de dividendos: filtrar a ação referente ao mês e inserir o valor referente ao débito. Que seria o valor de saída. 

(No relatório de movimentações, agrupar Vendas (Débitos) por mês, calcular ((número de ações vendidas * valor de médio de venda no mês) - valor médio compra do ano) reportar por mês) **_(Seria bacana uma planilha para confirmar os valores)_**


**Vendas Maiores de 20K ao mês** 
	No IRPF, ir em: Renda Variável -> Operações comuns / Day-Trade:

Reportar por mês lucro de venda (valor médio de venda maior do que valor médio de compra)

**No relatório de movimentações, agrupar Vendas (Débitos) por mês, calcular ((número de ações vendidas * valor de médio de venda no mês) - valor médio compra do ano) reportar por mês**

**Day-Trade  (Renda Váriavel / Day-Trade)**
Todas a ações de compra e venda no mesmo dia que possuem lucro ou prejuízo por mês.
 
### PROVISÕES DE JCP A RECEBER
Proventos -> Selecionar Data -> Baixar em PDF
	
- Bem e Direitos (Grupo 99 - Código 07)
- Precisa de CNPJ
- Texto padrão - Proventos a receber de <Nome Empresa> com data prevista <Coluna Previsa de Pagamento>
- Reportar valor total á receber (quantidade de ações * valor unitário)

No IRPF: Início -> Bens e Direitos -> Grupo: 99 -> Código 07
Inserir CNPJ

Na discriminação inserir: 
Proventos a receber de <Nome Empresa> com data prevista <Coluna Previsão de Pagamento>
**Reportar valor total a receber** (quantidade de ações * valor unitário)

Dados são pegue da: 
B3 - Posição - Proventos a receber


**ARQUIVOS DE EXEMPLO*
[B3 Movimentações 2021.xlsx](https://github.com/IRPFStonks/irpf_stonks/files/9398090/B3.Movimentacoes.2021.xlsx)
[B3 Negociações 2021.xlsx](https://github.com/IRPFStonks/irpf_stonks/files/9398091/B3.Negociacoes.2021.xlsx)
