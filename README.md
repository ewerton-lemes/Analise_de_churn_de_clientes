# Análise de Churn de Clientes – ToComFome

## Problema analisado

Identificar quais características dos clientes estão associadas ao churn em um aplicativo de delivery, buscando compreender os fatores de risco e identificar oportunidades para ações de retenção de clientes.

## Fonte de dados

Base de dados fictícia de clientes de um aplicativo de delivery chamado ToComFome, contendo uma amostra de 10 mil clientes.

- Período de referência: 30/06/2019 a 30/10/2019.
- Dados disponíveis no repositório: [dados](https://github.com/ewerton-lemes/Analise_de_churn_de_clientes/tree/main/dados).

Essa base de dados foi disponibilizada no curso Data Analytics da Preditiva.ia. No link acima estão as tabelas dim_clientes.csv e fato_churn.csv que originalmente estão no banco de dados PostgreSQL utilizado com o DBeaver e o arquivo dados.cv que é o resultado da consulta em SQL do banco de dados.

## Ferramentas utilizadas

- PostgreSQL.
- DBeaver.
- Python (Pandas, Matplotlib, Seaborn, Statsmodels e woe_iv_bin).
- Jupyter Notebook.
- Power BI

*Obs:* Testado com Python 3.11.

## Metodologia

- Consulta e integração das tabelas utilizando SQL.
- Análise exploratória e estatística descritiva.
- Tratamento e transformação dos dados.
- Criação de variáveis.
- Análise de associação por meio do Information Value (IV).
- Cruzamento das variáveis.

## Principais resultados

- A taxa de churn observada na amostra foi de 20,13%.
- Clientes que realizaram pedidos em apenas uma categoria apresentaram taxa de churn de 27,44%, enquanto aqueles que utilizaram duas categorias apresentaram 7,47%.
- Clientes entre 45 e 55 anos apresentaram taxa de churn de 47,19%.
- Minas Gerais apresentou taxa de churn de 32,04%, superior às observadas em São Paulo e Rio de Janeiro.
- Clientes participantes do programa de fidelidade apresentaram menor taxa de churn (14,11%) em comparação aos não participantes (26,52%).
- O limite de crédito de mercado não apresentou um padrão suficientemente consistente de associação com o churn.

## Análise completa

A análise detalhada, com tabelas, cálculos, insights e recomendações de negócio, está disponível no artigo publicado no Medium.

Artigo: [Leia a análise completa](https://medium.com/@ewerton_lemes/an%C3%A1lise-de-churn-de-clientes-no-aplicativo-de-delivery-tocomfome-431d672ed99f)

## Dashboard

Foram feitos dois dashboards no Power BI, um com o resumo das visualizações feitas na análise exploratória e outro com os resuldados da análise. A análise exploratória foi feita com todas as variáveis e separada em Perfil do Cliente, Perfil Financeiro do Cliente e Perfil no App. Veja o dashboard completo da análise exploratória clicando na imagem

[![Dashboard de churn no Power BI](imagens/perfil_do_cliente.png)](https://app.powerbi.com/view?r=eyJrIjoiNWQ4MjQ4OGQtNGEwZS00ZDkzLTlmYzEtNmE3YzFlYTlhMDc5IiwidCI6IjhiNTM5ZjFkLTEwZjYtNDY1NC1hOGRjLWE5ZWY5MTg5MjgwNyJ9)

O dashboard completo com os resultados da análise pode ser acessado clicando imagem

[![Dashboard de churn no Power BI_resuldatos](imagens/dash_resultados.png)](https://app.powerbi.com/view?r=eyJrIjoiNjNlMzMzMGMtZWU3OC00MDFhLWJmOWItMDZmY2U5YzM1MjU3IiwidCI6IjhiNTM5ZjFkLTEwZjYtNDY1NC1hOGRjLWE5ZWY5MTg5MjgwNyJ9)

Os arquivos do Power BI com os dasboards também estão disponível para download. Para abrir, é preciso o Power BI Desktop (gratuito, apenas para Windows).
O painel abre normalmente. Para atualizar os dados, aponte a fonte para `dados/dados_v2.csv`.

[Baixar os arquivos do Power BI](https://github.com/ewerton-lemes/Analise_de_churn_de_clientes/blob/main/dashboards)

## Documentação

A documentação do projeto, elaborada seguindo a metodologia CRISP-DM, também está disponível em [documentacao](https://github.com/ewerton-lemes/Analise_de_churn_de_clientes/tree/main/documentacao).

## Como reproduzir

1. Baixe ou clone este repositório.
2. Instale as dependências: `pip install -r requirements.txt`
3. Abra `notebooks/Análises.ipynb` e execute as células em ordem.

Testado com Python 3.11. Os dados usados no notebook estão em `dados/dados.csv`
(resultado da consulta `sql/consulta_churn.sql`).
