# 📘 Introdução ao Pandas

[![Made with Python](https://img.shields.io/badge/Made%20with-Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Este repositório contém um notebook em Python voltado para o **estudo introdutório da biblioteca Pandas**, uma das principais ferramentas para **análise e manipulação de dados** no ecossistema Python.  
O conteúdo abrange desde a importação de bancos de dados até o tratamento, análise, visualização e filtragem de informações.

---

## 📚 Conteúdo do Notebook

### 🧩 1. Introdução ao Pandas
- O que é o Pandas e suas aplicações  
- Estruturas principais: **Series** e **DataFrames**  
- Importação e primeiros comandos

### 📥 2. Importando Bases de Dados
- Leitura de arquivos:
  - `.csv`
  - `.xlsx`
  - `.json`
  - `.txt`
- Uso de funções como `pd.read_csv()` e `pd.read_excel()`  
- Visualização inicial dos dados com:
  - `head()`, `tail()`, `info()`, `describe()`

### 🧹 3. Tratamento de Dados
- Renomear e reorganizar colunas  
- Alterar tipos de dados (`astype`)  
- Identificação e tratamento de valores nulos:
  - `isnull()`, `notnull()`, `fillna()`, `dropna()`  
- Criação e exclusão de colunas

### 📊 4. Estatísticas e Métricas
- Cálculo de estatísticas básicas:
  - `mean()`, `median()`, `mode()`, `describe()`  
- Uso de funções e expressões personalizadas (`apply`, `lambda`)

### 📈 5. Visualização de Dados
- Criação de gráficos simples com Pandas:
  - `.plot.bar()`, `.plot.line()`, `.plot.scatter()`  
- Integração com **Matplotlib** e **Seaborn**

### 🗂️ 6. Exclusão e Filtragem de Registros
- Remoção de registros com `drop()`  
- Aplicação de filtros:
  - `df[df['coluna'] > valor]`
  - `df.query()`  
- Combinação de filtros usando `&` (AND) e `|` (OR)

---


