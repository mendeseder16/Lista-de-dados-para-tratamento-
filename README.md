Passo 1: Configuração Inicial

1. Instale as bibliotecas necessárias:
   Você precisará das bibliotecas `pandas` e `matplotlib`. Instale-as usando pip:

   ```bash
   pip install pandas matplotlib
   ```

2. Crie um arquivo CSV de exemplo:
   Crie um arquivo chamado `vendas.csv` com o seguinte conteúdo:

   ```csv
   data,produto,categoria,quantidade,preco
   2023-01-01,Produto A,Categoria 1,10,50
   2023-01-02,Produto B,Categoria 2,5,30
   2023-01-03,Produto A,Categoria 1,20,50
   2023-01-04,Produto C,Categoria 3,15,70
   2023-01-05,Produto B,Categoria 2,10,30
   ```

Passo 2: Carregar Dados

```python
import pandas as pd

 Carregar os dados do CSV
def carregar_dados(caminho):
    return pd.read_csv(caminho)

dados = carregar_dados('vendas.csv')
print(dados.head())
```

Passo 3: Informações Básicas

```python
def exibir_informacoes_basicas(dados):
    print("Informações Gerais:")
    print(dados.info())
    print("\nResumo Estatístico:")
    print(dados.describe())

exibir_informacoes_basicas(dados)
```

 Passo 4: Consultas Específicas

```python
def total_vendas_por_categoria(dados):
    total_categoria = dados.groupby('categoria').agg({'quantidade': 'sum', 'preco': 'mean'})
    print("\nTotal de Vendas por Categoria:")
    print(total_categoria)

total_vendas_por_categoria(dados)

def vendas_por_data(dados, data):
    vendas_data = dados[dados['data'] == data]
    print(f"\nVendas em {data}:")
    print(vendas_data)

vendas_por_data(dados, '2023-01-03')
```

Passo 5: Geração de Visualizações

```python
import matplotlib.pyplot as plt

def grafico_vendas_por_categoria(dados):
    vendas_categoria = dados.groupby('categoria').agg({'quantidade': 'sum'}).reset_index()
    plt.bar(vendas_categoria['categoria'], vendas_categoria['quantidade'], color='skyblue')
    plt.xlabel('Categoria')
    plt.ylabel('Quantidade Vendida')
    plt.title('Vendas por Categoria')
    plt.xticks(rotation=45)
    plt.tight_layout()
    plt.show()

grafico_vendas_por_categoria(dados)
```

Passo 6: Geração de Relatórios (opcional)

```python
def salvar_relatorio(dados, nome_arquivo='relatorio_vendas.txt'):
    with open(nome_arquivo, 'w') as f:
        f.write("Relatório de Vendas\n")
        f.write("===================\n")
        f.write(dados.to_string())

salvar_relatorio(dados)
```

 Resumo do Sistema

O sistema é composto por várias funções:

- `carregar_dados`: Carrega os dados de um arquivo CSV.
- `exibir_informacoes_basicas`: Mostra informações básicas sobre os dados.
- `total_vendas_por_categoria`: Faz um resumo das vendas por categoria.
- `vendas_por_data`: Filtra vendas de uma data específica.
- `grafico_vendas_por_categoria`: Gera um gráfico de barras mostrando vendas por categoria.
- `salvar_relatorio`: Salva um relatório em um arquivo de texto.

Execução

Você pode executar cada parte do código em um interpretador Python ou em um Jupyter Notebook para ver os resultados interativos. Lembre-se de ajustar o caminho do arquivo CSV conforme necessário.
