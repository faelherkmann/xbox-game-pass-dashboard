# 🎮 Dashboard de Vendas Xbox — Excel

Projeto desenvolvido como desafio do bootcamp **TOTVS - Fundamentos de Engenharia de Dados e Machine Learning** na [DIO](https://dio.me). O objetivo é transformar dados brutos de vendas em informações visuais claras, permitindo a análise do desempenho comercial e a tomada de decisão baseada em dados.

## 📋 Sobre o Projeto

Um dashboard interativo construído inteiramente em Excel que consolida e visualiza as vendas de produtos Xbox (consoles, acessórios, jogos e assinaturas) ao longo de 2024.

## 📊 Estrutura do Arquivo

O arquivo `dashboard_xbox.xlsx` possui três abas:

| Aba | Descrição |
|-----|-----------|
| **Dashboard** | Painel visual com KPIs e gráficos |
| **Dados** | Base de dados bruta com 500 registros de vendas |
| **Auxiliar** | Cálculos de apoio (agregações com `SUMIF`/`SUMPRODUCT`) que alimentam os gráficos |

### Colunas da base de dados

`ID Venda` · `Data` · `Produto` · `Categoria` · `Região` · `Canal` · `Vendedor` · `Quantidade` · `Preço Unitário` · `Receita Total`

## 📈 Indicadores (KPIs)

- **Receita Total**
- **Unidades Vendidas**
- **Ticket Médio**
- **Número de Vendas**

## 📉 Visualizações

- Receita por **Categoria** (colunas)
- Receita por **Canal** de venda (pizza)
- Receita por **Região** (barras)
- **Evolução mensal** da receita (linha)
- **Top Produtos** por receita (barras)

## 🛠️ Como Reproduzir

1. Abra o arquivo `dashboard_xbox.xlsx` no Microsoft Excel ou LibreOffice Calc.
2. Para usar seus próprios dados, substitua o conteúdo da aba **Dados** mantendo o mesmo cabeçalho.
3. Os cálculos da aba **Auxiliar** e todos os gráficos do **Dashboard** se atualizam automaticamente, pois usam fórmulas dinâmicas (`SUM`, `SUMIF`, `SUMPRODUCT`, `COUNTA`).
4. Pressione `F9` para forçar o recálculo, se necessário.

## 🧮 Técnicas Utilizadas

- Fórmulas de agregação condicional: `SUMIF`, `SUMPRODUCT`
- Funções de data: `MONTH`
- KPIs com `SUM`, `COUNTA` e cálculo de ticket médio
- Formatação condicional de moeda (`R$`)
- Gráficos de coluna, barra, pizza e linha
- Layout temático (tema escuro estilo Xbox)

## 📁 Arquivos do Repositório

```
.
├── dashboard_xbox.xlsx   # Dashboard concluído
└── README.md             # Este arquivo
```

---

> 💡 **Observação:** a base de dados deste repositório foi gerada para fins de estudo, seguindo o formato proposto pelo desafio. Para reproduzir com a base oficial, basta colar os dados na aba **Dados**.
