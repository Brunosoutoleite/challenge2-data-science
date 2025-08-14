# Análise de Churn de Clientes - TelecomX

Este repositório contém um projeto de análise exploratória de dados (EDA) para identificar os principais fatores que levam à evasão de clientes (Churn) em uma empresa de telecomunicações fictícia, a TelecomX.

O objetivo é fornecer insights que possam ajudar a empresa a tomar decisões estratégicas para reduzir a taxa de cancelamento de serviços.

## 📋 Descrição do Projeto

O projeto utiliza um conjunto de dados em formato JSON para realizar uma análise detalhada do comportamento dos clientes. As principais etapas incluem:
- **Extração e Tratamento**: Carregamento dos dados e aplanamento da estrutura JSON aninhada.
- **Limpeza e Transformação**: Tratamento de valores ausentes, conversão de tipos de dados e renomeação de colunas.
- **Análise Exploratória**: Visualização dos dados através de gráficos para identificar padrões e correlações entre as variáveis.

## 🛠️ Tecnologias Utilizadas

- **Python**: Linguagem principal para a análise de dados.
- **Pandas**: Biblioteca para manipulação e análise de dados.
- **Matplotlib/Seaborn**: Bibliotecas para visualização de dados e criação dos gráficos.
- **Jupyter Notebook**: Ambiente interativo para o desenvolvimento do projeto.

## 📁 Estrutura do Repositório

- `TelecomX_BR.ipynb`: O caderno Jupyter que contém todo o código do projeto, desde o carregamento dos dados até a análise e o relatório final.

## 📊 Análise e Principais Resultados

A análise exploratória revelou insights importantes sobre os fatores de Churn:

- **Proporção de Evasão (Churn)**: O dataset apresenta uma taxa de churn de aproximadamente **26.5%**.
- **Tipo de Contrato**: Clientes com **contratos mensais** são significativamente mais propensos ao churn do que aqueles com contratos anuais ou bianuais.
- **Gastos Mensais**: Clientes com **gastos mensais mais altos** tendem a ter uma taxa de evasão maior.
- **Método de Pagamento**: O **Cheque Eletrônico** está associado à maior taxa de churn entre os métodos de pagamento.

## 💡 Conclusões e Recomendações

O churn na TelecomX está intimamente ligado ao tipo de contrato, ao custo mensal e ao método de pagamento. As recomendações para mitigar o problema incluem:
- Incentivar a migração de contratos mensais para planos de longo prazo com ofertas especiais.
- Investigar a experiência dos clientes que utilizam Cheque Eletrônico para identificar e resolver pontos de insatisfação.
- Criar programas de fidelidade ou ofertas personalizadas para clientes de alto gasto.

## 🚀 Como Executar o Projeto

Para executar este projeto, você precisará ter o Python e as bibliotecas necessárias instaladas.

1.  Clone este repositório:
    ```bash
    git clone [https://github.com/SeuNomeDeUsuario/analise-churn-telecom-br.git](https://github.com/SeuNomeDeUsuario/analise-churn-telecom-br.git)
    ```
2.  Instale as dependências (caso não as tenha):
    ```bash
    pip install pandas matplotlib seaborn
    ```
3.  Abra o arquivo `TelecomX_BR.ipynb` em seu ambiente de desenvolvimento (Jupyter, VSCode, etc.) e execute as células.
