<h1 align="center">🛒 E-Commerce Sales — Análise Estratégica de Dados</h1>

<p align="center">
  <em>Pipeline completo de ETL e análise multidimensional sobre 3.500 transações de e-commerce (2022–2024)</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-2.x-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Seaborn-Matplotlib-4C9BE8?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Concluído-22c55e?style=flat-square"/>
</p>

---

## Visão Geral

Este projeto entrega um **pipeline analítico end-to-end** sobre dados de vendas de e-commerce, cobrindo ingestão, limpeza, feature engineering e quatro eixos estratégicos de análise: tendências temporais, inteligência de produto, desempenho regional e métricas financeiras. O objetivo é transformar dados transacionais em inteligência de negócio acionável para decisões de portfólio, precificação e expansão geográfica.

---

## Dataset

| Atributo | Valor |
|---|---|
| **Registros** | 3.500 pedidos |
| **Período** | Janeiro 2022 – Dezembro 2024 |
| **Colunas originais** | 7 |
| **Colunas após engenharia** | 16 |
| **Regiões** | North, South, East, West |
| **Categorias** | Electronics, Accessories, Office |
| **Produtos** | 10 (Laptop, Tablet, Smartphone, Camera, Monitor, Smartwatch, Headphones, Keyboard, Mouse, Printer) |

---

## Arquitetura do Pipeline

```
ecommerce_sales_data.csv
          │
          ▼
┌─────────────────────────┐
│   Ingestão & Inspeção   │  ── shape, dtypes, nulos, cardinalidade
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Limpeza & Validação    │  ── tipagem, regras de negócio, outliers IQR
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Feature Engineering    │  ── KPIs temporais e financeiros
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│              Análise & Visualização              │
│  ⏱ Temporal · 🛍 Produto · 🌍 Regional · 💰 Fin │
└──────────┬──────────────────────────────────────┘
           │
           ▼
  ecommerce_sales_cleaned.csv
```

---

## Features Criadas

| Feature | Tipo | Descrição |
|---|---|---|
| `Year` / `Month` / `Quarter` | Temporal | Decomposição da data do pedido |
| `YearMonth` | Temporal | Período mensal para séries temporais |
| `Weekday` | Temporal | Dia da semana do pedido |
| `Margin_%` | Financeira | `Profit / Sales × 100` |
| `Revenue_Unit` | Financeira | Receita média por unidade vendida |
| `Profit_Unit` | Financeira | Lucro médio por unidade vendida |
| `Sales_Tier` | Segmentação | Faixa de valor: Baixo / Médio / Alto / Premium |

---

## Análises e Insights

### ⏱ Série Temporal — Receita e Lucro Mensal

<p align="center">
  <img src="images/temporal_serie_mensal.png" alt="Série Temporal Mensal" width="88%"/>
</p>

> A sobreposição de receita e lucro ao longo de 36 meses expõe padrões de sazonalidade e a consistência da margem operacional. Picos de receita não necessariamente acompanham picos de lucro — sinal de variação no mix de produtos vendidos por período.

---

### ⏱ Crescimento Anual Year-over-Year (YoY)

<p align="center">
  <img src="images/temporal_yoy.png" alt="Crescimento YoY" width="80%"/>
</p>

> O painel duplo quantifica a **evolução real da operação**: a barra mostra o volume absoluto de receita por ano, enquanto a linha de variação YoY sinaliza se o crescimento está acelerando ou desacelerando — métrica crítica para projeções e metas.

---

### ⏱ Mapa de Sazonalidade — Ano × Mês

<p align="center">
  <img src="images/temporal_sazonalidade.png" alt="Heatmap de Sazonalidade" width="88%"/>
</p>

> O heatmap revela quais meses concentram maior receita em cada ano. Células mais claras indicam picos sazonais recorrentes — informação essencial para planejamento de estoque, campanhas promocionais e alocação de orçamento de mídia.

---

### 🛍 Desempenho do Portfólio — Receita vs. Lucro por Produto

<p align="center">
  <img src="images/produto_receita_lucro.png" alt="Receita e Lucro por Produto" width="85%"/>
</p>

> A comparação direta entre receita e lucro por produto expõe a **eficiência real de cada SKU**. Produtos com alta receita e lucro proporcionalmente menor indicam compressão de margem — candidatos prioritários para revisão de precificação ou mix de canal.

---

### 🛍 Análise de Margem e Receita por Categoria

<p align="center">
  <img src="images/produto_categoria.png" alt="Análise por Categoria" width="85%"/>
</p>

> O painel combina share de receita (pizza) com margem de lucro (barras) por categoria. A relação entre participação de mercado e rentabilidade orienta decisões de **investimento no portfólio** — categorias com baixo share e alta margem são candidatas à expansão.

---

### 🌍 Inteligência de Receita Geográfica

<p align="center">
  <img src="images/regional_painel.png" alt="Painel Regional" width="88%"/>
</p>

> O painel triplo — receita, lucro e margem por região — revela assimetrias estratégicas: uma região pode liderar em volume mas ficar atrás em margem, sinalizando oportunidades distintas de crescimento rentável versus crescimento de escala.

---

### 🌍 Desempenho por Mercado — Share de Produto por Região

<p align="center">
  <img src="images/regional_produto_heatmap.png" alt="Heatmap Regional × Produto" width="85%"/>
</p>

> O heatmap evidencia **preferências locais de consumo**: cada região possui uma distribuição distinta de receita entre produtos. Este padrão sustenta estratégias de sortimento regionalizado, campanhas segmentadas e gestão de estoque localizado.

---

### 💰 Retorno por Produto — Receita vs. Lucro (Bubble Chart)

<p align="center">
  <img src="images/financeiro_scatter_retorno.png" alt="Scatter Retorno" width="80%"/>
</p>

> O bubble chart posiciona cada produto no eixo receita × lucro, com o tamanho da bolha representando o volume de unidades vendidas. Produtos no quadrante superior direito com bolhas grandes são os **ativos mais estratégicos** do portfólio.

---

### 💰 Distribuição por Faixa de Valor do Pedido

<p align="center">
  <img src="images/financeiro_tier_pedidos.png" alt="Faixa de Valor do Pedido" width="80%"/>
</p>

> A comparação entre % de pedidos e % de receita por faixa de valor revela a **concentração de valor**: pedidos Premium ($5K+) podem representar uma fração pequena em volume, mas uma parcela desproporcionalmente alta da receita total — indicador crítico de risco de concentração.

---

## Sumário de Insights

| # | Tema | Insight |
|---|------|---------|
| 1 | Temporal | Sazonalidade identificada — picos recorrentes orientam campanhas e estoque |
| 2 | Temporal | Crescimento YoY mensurável anualmente com aceleração ou desaceleração visível |
| 3 | Temporal | Volume de pedidos uniforme na semana — ausência de concentração por dia |
| 4 | Produto | Laptop e Tablet lideram receita; Acessórios compensam com volume maior |
| 5 | Produto | Mix de produtos estável entre anos — portfólio maduro com baixa variação de share |
| 6 | Regional | Assimetrias de margem entre regiões revelam oportunidades de crescimento rentável |
| 7 | Regional | Preferências de produto diferem por região — demanda localizada confirmada |
| 8 | Financeiro | Electronics possui margem superior às demais categorias |
| 9 | Financeiro | Pedidos Premium concentram receita desproporcional — risco de concentração relevante |

---

## Tecnologias Utilizadas

| Ferramenta | Finalidade |
|---|---|
| **Pandas** | Manipulação, limpeza e transformação dos dados |
| **NumPy** | Cálculos vetorizados e feature engineering |
| **Matplotlib / Seaborn** | Visualizações estatísticas com paleta `magma` |
| **Jupyter Notebook** | Desenvolvimento interativo e análise reprodutível |

---

## Como Executar

**1. Clone o repositório**
```bash
git clone https://github.com/RuanSantos-Developer/ecommerce-sales-analysis.git
```

**2. Instale as dependências**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Execute o notebook**

Abra `analysis/ecommerce_sales_analysis.ipynb` no Jupyter e execute todas as células em sequência. O dataset limpo será exportado automaticamente como `ecommerce_sales_cleaned.csv`.

> ⚠️ Certifique-se de que o arquivo `ecommerce_sales_data.csv` está dentro da pasta `analysis/` antes de executar.

---

## Estrutura do Repositório

```
ecommerce-sales-analysis/
│
├── analysis/
│   ├── ecommerce_sales_analysis.ipynb    # Notebook completo (ETL + 4 eixos de análise)
│   └── ecommerce_sales_data.csv          # Fonte de dados brutos
│
├── images/
│   ├── temporal_serie_mensal.png
│   ├── temporal_yoy.png
│   ├── temporal_sazonalidade.png
│   ├── temporal_trimestral.png
│   ├── temporal_semanal.png
│   ├── produto_receita_lucro.png
│   ├── produto_categoria.png
│   ├── produto_mix_anual.png
│   ├── produto_demanda.png
│   ├── regional_painel.png
│   ├── regional_serie_temporal.png
│   ├── regional_produto_heatmap.png
│   ├── regional_categoria.png
│   ├── financeiro_distribuicao.png
│   ├── financeiro_margem_produto.png
│   ├── financeiro_scatter_retorno.png
│   ├── financeiro_tier_pedidos.png
│   └── financeiro_correlacao.png
│
├── .gitignore
└── README.md
```

---

<p align="center">
  Desenvolvido por <strong>Ruan</strong> &nbsp;·&nbsp;
  <a href="www.linkedin.com/in/ruan-santos-780442218">LinkedIn</a> &nbsp;·&nbsp;
</p>