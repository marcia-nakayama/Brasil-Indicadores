# Brasil-Indicadores
Esse repositório possui os principais indicadores de todas as  cidades das UF brasileiras
brasil-em-indicadores/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── docs/
│   ├── arquitetura/
│   ├── dicionario_dados/
│   ├── fontes/
│   └── metodologia/
│
├── notebooks/
│   ├── 01_cadastro_municipios.ipynb
│   └── 02_validacao_municipios.ipynb
│
├── src/
│   ├── ingestion/
│   │   └── ibge_municipios.py
│   ├── transformation/
│   └── validation/
│
├── sql/
│   ├── ddl/
│   └── quality_checks/
│
├── data/
│   ├── raw/
│   └── trusted/
│
└── tests/
