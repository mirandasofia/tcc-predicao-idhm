# Predicao do IDHM em Minas Gerais

Este repositorio contem os arquivos do Trabalho de Conclusao de Curso sobre predicao do Indice de Desenvolvimento Humano Municipal (IDHM) em municipios de Minas Gerais.

O projeto utiliza dados do Atlas Brasil 2013 para treinar modelos de regressao baseados em Extreme Learning Machine (ELM), avaliar o desempenho por validacao cruzada e interpretar os resultados com graficos de correlacao, SHAP e simulacoes de variaveis socioeconomicas.

## Arquivos

- `predição_idhm_mg.py`: script exportado do Google Colab com o fluxo de leitura dos dados, preparacao, treinamento, avaliacao e geracao de graficos.
- `atlas2013_dadosbrutos_pt com lat long e altura.csv`: base de dados utilizada no estudo.
- `TCC_Engenharia_da_computação___Sofia_Miranda.pdf`: versao em PDF do trabalho academico.

## Base de dados

A base utilizada e derivada do Atlas Brasil 2013, com informacoes de municipios brasileiros, incluindo indicadores de educacao, renda, longevidade, latitude, longitude e altitude.

Fonte indicada no script:

<https://www.kaggle.com/datasets/BrasilComCenso/atlas-idhm-brasil-1991-2000-e-2010-lat-e-long>

## Objetivo

Predizer o IDHM dos municipios de Minas Gerais a partir de variaveis socioeconomicas selecionadas, como:

- expectativa de vida;
- frequencia escolar em diferentes faixas etarias;
- percentual da populacao adulta com ensino fundamental;
- renda domiciliar per capita.

O estudo tambem busca analisar a relevancia das variaveis no comportamento do modelo por meio de tecnicas de interpretabilidade.

## Tecnologias

O projeto foi desenvolvido em Python, originalmente no Google Colab, usando principalmente:

- pandas;
- numpy;
- scikit-learn;
- scikit-elm;
- matplotlib;
- seaborn;
- shap.

## Como executar

### Google Colab

1. Abra o script `predição_idhm_mg.py` ou o notebook original no Google Colab.
2. Garanta que o arquivo `atlas2013_dadosbrutos_pt com lat long e altura.csv` esteja disponivel no mesmo diretorio de execucao.
3. Execute as celulas em ordem.

### Ambiente local

Instale as dependencias principais:

```bash
pip install pandas numpy scikit-learn scikit-elm matplotlib seaborn shap "dask[distributed]"
```

Depois execute:

```bash
python "predição_idhm_mg.py"
```

Observacao: o arquivo Python foi exportado de um notebook Colab. Caso execute localmente, pode ser necessario adaptar comandos especificos de notebook, como instalacao de pacotes com `!pip`, e revisar variaveis intermediarias criadas durante a execucao interativa.

## Fluxo da analise

1. Leitura da base de dados.
2. Filtragem dos registros de Minas Gerais.
3. Selecao das variaveis usadas na modelagem.
4. Analise de correlacao entre indicadores.
5. Separacao entre atributos de entrada e variavel alvo (`IDHM`).
6. Treinamento de pipelines com normalizacao e `ELMRegressor`.
7. Avaliacao com validacao cruzada e metrica R2.
8. Interpretacao do modelo com SHAP.
9. Simulacoes alterando variaveis socioeconomicas para comparar distribuicoes previstas de IDHM.

## Saidas geradas

Durante a execucao, o script pode gerar arquivos de imagem como:

- mapa de calor de correlacao;
- resumo SHAP;
- heatmap de valores SHAP;
- graficos de dependencia;
- graficos de simulacao de cenarios.

Essas imagens sao produtos derivados da execucao e nao precisam estar versionadas no repositorio.

## Autoria

Projeto desenvolvido por Sofia Miranda como parte do Trabalho de Conclusao de Curso em Engenharia da Computacao.
