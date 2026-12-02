# Apache Spark + PySpark — Estudos de Processamento de Dados

Repositório de estudos práticos sobre **Apache Spark** e **PySpark**, reunindo notebooks sobre RDDs, leitura e escrita de dados, limpeza, integração, engenharia de atributos (*feature engineering*) e análise exploratória.

O objetivo é registrar a evolução dos estudos em Big Data e processamento distribuído, com exemplos aplicados a diferentes conjuntos de dados.

## 📚 Trilha de estudos

Os notebooks estão numerados em uma sequência sugerida de aprendizagem:

| Ordem | Notebook | Conteúdo |
|---|---|---|
| 01 | [Leitura e Escrita de Dados](01_LeituraEscritaDeDados.ipynb) | Fundamentos de RDD, criação e inspeção de conjuntos distribuídos, transformações, ações e operações de leitura e escrita com Spark. |
| 02 | [Limpeza de Dados](02_LimpezaDeDados.ipynb) | Leitura de dados, inspeção de estruturas e preparação/limpeza de dados com DataFrames PySpark. |
| 03 | [Integração de Dados](03_IntegracaoDados.ipynb) | Integração de tabelas com operações de *join* e combinação de dados de diferentes entidades. |
| 04 | [Feature Engineering](04_Feature_Engineering.ipynb) | Preparação de dados para análise, tratamento de campos e criação/transformação de atributos. |
| 05 | [Análise da Rede Social YouTube](05_AnaliseRedeSocialYoutube.ipynb) | Exploração de dados de vídeos e influenciadores, com métricas como visualizações, curtidas e comentários. |

### Abrir no Google Colab

| Notebook | Abrir |
|---|---|
| 01 — Leitura e Escrita de Dados | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kleitonfr/apache-spark-rdd/blob/main/01_LeituraEscritaDeDados.ipynb) |
| 02 — Limpeza de Dados | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kleitonfr/apache-spark-rdd/blob/main/02_LimpezaDeDados.ipynb) |
| 03 — Integração de Dados | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kleitonfr/apache-spark-rdd/blob/main/03_IntegracaoDados.ipynb) |
| 04 — Feature Engineering | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kleitonfr/apache-spark-rdd/blob/main/04_Feature_Engineering.ipynb) |
| 05 — Análise da Rede Social YouTube | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kleitonfr/apache-spark-rdd/blob/main/05_AnaliseRedeSocialYoutube.ipynb) |

## 🧠 Conceitos e tecnologias explorados

- **RDD (Resilient Distributed Dataset):** criação, particionamento, transformações e ações.
- **Transformações:** `map()`, `flatMap()`, `filter()`, `reduceByKey()` e `sortByKey()`.
- **Ações:** `first()`, `take()`, `collect()`, `count()` e gravação de resultados.
- **DataFrames e Spark SQL:** leitura, inspeção, manipulação e consulta de dados estruturados.
- **Qualidade e preparação de dados:** limpeza, tratamento de campos e engenharia de atributos.
- **Integração:** combinação de conjuntos de dados por meio de `join()`.
- **Armazenamento:** leitura e escrita de arquivos CSV e Parquet.

## 🚀 Como executar

### Google Colab

Use os links da tabela acima para abrir cada notebook diretamente no Google Colab. Alguns exercícios utilizam arquivos de dados externos (por exemplo, CSVs e diretórios Parquet); disponibilize esses arquivos no caminho esperado pelo notebook ou ajuste os caminhos para o seu ambiente.

### Ambiente local

Instale o PySpark:

```bash
pip install pyspark
```

Em seguida, abra os arquivos `.ipynb` no Jupyter Notebook, JupyterLab ou em outra ferramenta compatível.

## 📁 Estrutura do repositório

```text
apache-spark-rdd/
├── 01_LeituraEscritaDeDados.ipynb
├── 02_LimpezaDeDados.ipynb
├── 03_IntegracaoDados.ipynb
├── 04_Feature_Engineering.ipynb
├── 05_AnaliseRedeSocialYoutube.ipynb
└── README.md
```

## 🎯 Objetivo

Este repositório faz parte do meu processo de aprendizado em **Big Data, engenharia de dados e processamento distribuído**. Os notebooks documentam exercícios práticos para compreender os conceitos do Apache Spark e sua aplicação na preparação, integração e análise de dados.

## 👨‍💻 Autor

**Kleiton Ferreira**

Estudante de Análise e Desenvolvimento de Sistemas e desenvolvedor Full Stack, explorando tecnologias relacionadas a dados, Big Data, processamento distribuído e inteligência artificial.

---

⭐ Se este repositório foi útil para seus estudos, fique à vontade para acompanhar o projeto e explorar os notebooks.
