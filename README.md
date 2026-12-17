# Predicao de Pouso do Falcon 9 (IBM Capstone)

[English](README.en.md)

Autor: **Leonardo Henrique Ramos Ferreira**  
Curso: **IBM Applied Data Science Capstone**

## Visao Geral

Este projeto analisa se o **primeiro estagio do Falcon 9** pousa com sucesso.  
O fluxo cobre coleta de dados por API, web scraping, tratamento de dados, EDA com SQL e visualizacoes, mapas com Folium, dashboard com Dash e modelos de classificacao.

## Contexto de Negocio

A reutilizacao do primeiro estagio reduz custo de lancamento.  
Ao prever o sucesso de pouso com base em variaveis da missao (site de lancamento, orbita, carga util e versao do booster), e possivel estimar risco operacional com mais consistencia.

## Fontes de Dados

- API publica da SpaceX
- Tabelas da Wikipedia (web scraping)
- Arquivos locais processados para analise e dashboard

## Fluxo do Projeto (por notebook)

| Etapa | Notebook | Objetivo |
|---|---|---|
| 1 | `1. jupyter-labs-spacex-data-collection-api.ipynb` | Coletar dados de lancamentos via API |
| 2 | `2. jupyter-labs-webscraping.ipynb` | Extrair registros complementares via web scraping |
| 3 | `3. labs-jupyter-spacex-data-wrangling.ipynb` | Tratar dados e preparar base analitica |
| 4 | `4. jupyter-labs-eda-sql-coursera_sqllite.ipynb` | Realizar EDA com consultas SQL |
| 5 | `5. jupyter-labs-eda-dataviz.ipynb` | Realizar EDA visual (padroes por site, carga e orbita) |
| 6 | `6. lab_jupyter_launch_site_location.ipynb` | Analise geoespacial com Folium e proximidade |
| 7 | `7. SpaceX_Machine_Learning_Prediction_Part_5.jupyterlite.ipynb` | Treinar e avaliar modelos de classificacao |

## Principais Resultados

- SQL e EDA visual mostraram padroes diferentes entre os sites de lancamento.
- Site, orbita e massa de payload influenciam o resultado de pouso.
- Mapas Folium confirmam concentracao costeira dos lancamentos.
- Dashboard Dash (pizza e dispersao) facilita comparacao entre sites e cargas.
- Os modelos ficaram **empatados na validacao cruzada** (cerca de 0.81 a 0.85). O **KNN** teve a melhor media (0.848); a Decision Tree, que parece melhor no teste, foi a pior na validacao cruzada (0.806). Veja a nota abaixo.

### Comparacao de Acuracia dos Modelos

| Modelo | Acuracia no teste (18 amostras) | Validacao cruzada (media +/- desvio) |
|---|---|---|
| Regressao Logistica | 0.8333 | 0.8324 +/- 0.0727 |
| SVM | 0.8333 | 0.8333 +/- 0.0722 |
| Decision Tree | 0.9444 | 0.8057 +/- 0.0692 |
| KNN | 0.8333 | 0.8476 +/- 0.0512 |

> **Como ler:** o conjunto de teste tem so **18 amostras**, entao 0.9444 equivale a 17 acertos e
> uma amostra a mais ou a menos muda o resultado em mais de 5 pontos percentuais. A validacao
> cruzada usa mais dados e e a comparacao mais confiavel: os quatro modelos ficam dentro da
> margem de erro um do outro, sem um vencedor claro. Valores obtidos nos notebooks; o
> `random_state` esta fixo no `train_test_split`.

## Arquivos do Repositorio

- `spacex_dash_app.py` - Aplicacao interativa em Plotly Dash
- `spacex_launch_dash.csv` - Base usada no dashboard
- `spacex_launch_geo.csv` - Base geoespacial usada no Folium
- `my_data1.db` - Banco SQLite criado pelo notebook 4 (nao fica versionado)
- `spacex_dash_app_screenshot.png` - Captura de tela do dashboard
- `ds-capstone-ibm-pt-br.pdf` - Apresentacao final em PDF (portugues)

## Preview do Dashboard

![Preview do Dashboard](spacex_dash_app_screenshot.png)

## Como Executar Localmente

1. Instale as dependencias:

```bash
pip install -r requirements.txt
```

2. Abra os notebooks com `jupyter notebook`. Eles precisam de internet: o 1 usa a API da SpaceX,
   o 2 usa a Wikipedia e os de 3 a 7 baixam os dados de uma cópia do curso hospedada pela IBM.
   Cada notebook lê essa cópia, não o resultado do anterior, então dá para rodar qualquer um
   sozinho; se o endereço da IBM sair do ar, esses notebooks deixam de funcionar.
3. Inicie o dashboard:

```bash
python spacex_dash_app.py
```

4. Abra no navegador:

```text
http://127.0.0.1:8060
```

## Entregaveis

- Apresentacao final (PDF, em portugues): `ds-capstone-ibm-pt-br.pdf`
- O arquivo editavel da apresentacao (`.pptx`) nao esta neste repositorio.

