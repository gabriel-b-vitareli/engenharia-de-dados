# Análise Exploratória dos Pedidos da NovaMart

**Nome:** [Seu nome aqui]
**Turma:** [Sua turma aqui]
**Data:** 26/11/2026

## Objetivo

Analisar a base fictícia `pedidos_novamart.csv` (20.000 pedidos concluídos e entregues da loja virtual NovaMart, de janeiro a junho de 2026) para explicar, em linguagem simples, ao gestor Ricardo:

- as **compras** (valor do pedido, quantidade de itens, idade dos compradores);
- as **entregas** (prazo efetivo e valor do frete);
- a **satisfação** dos clientes (nota de 1 a 5).

O notebook também identifica valores ausentes e possíveis valores atípicos, diferenciando o que foi **observado nos dados** do que é apenas **hipótese**.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `analise_novamart.ipynb` | Notebook com código, saídas, gráficos e explicações em Markdown (12 questões + conclusão) |
| `pedidos_novamart.csv` | Base de dados utilizada |
| `README.md` | Este arquivo |

## Bibliotecas utilizadas

- Python 3
- pandas (`read_csv`, `info`, `describe`)
- seaborn (`histplot`, `boxplot`)
- matplotlib
- jupyter / notebook (para abrir e executar o `.ipynb`)

## Como executar

1. Clone ou baixe este repositório, mantendo o notebook e o CSV **na mesma pasta**.
2. Instale as dependências:

   ```bash
   pip install pandas seaborn matplotlib notebook
   ```

3. Abra o notebook:

   ```bash
   jupyter notebook analise_novamart.ipynb
   ```

4. No menu, escolha **Kernel → Restart & Run All** (ou **Reiniciar e executar tudo**).

O arquivo é lido com o caminho relativo `pd.read_csv("pedidos_novamart.csv")`.
