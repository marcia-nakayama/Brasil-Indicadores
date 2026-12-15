 # 🇧🇷 Brasil em Indicadores

### Inteligência territorial e exploração de mercados

Uma plataforma de dados para explorar, compreender e comparar os municípios brasileiros por meio de indicadores demográficos, econômicos e sociais provenientes de fontes públicas oficiais.

---

## 🎯 Sobre o projeto

O Brasil em Indicadores nasce com o propósito de facilitar o acesso à informação territorial e transformar dados públicos em conhecimento útil para análises de mercado e tomada de decisão.

A proposta é reunir diferentes fontes de dados em uma estrutura integrada, confiável e documentada, permitindo analisar características e diferenças entre municípios, estados e regiões brasileiras.

## 💡 Problema que buscamos resolver

Informações sobre os municípios brasileiros estão distribuídas em diferentes fontes, formatos e períodos de referência.

Essa fragmentação dificulta a comparação territorial, exige esforço de coleta e tratamento e torna mais complexa a construção de análises consistentes.

O projeto busca reduzir esse esforço por meio de uma base integrada de indicadores territoriais.

## 🔎 O que queremos construir

- Consulta de indicadores por município.
- Comparação entre municípios e regiões.
- Análise histórica de indicadores.
- Rankings e filtros territoriais.
- Visualização de características demográficas e econômicas.
- Identificação de oportunidades, características e desafios territoriais.
- Relatórios para apoiar análises de inteligência de mercado.

## 🏗️ Arquitetura de dados

O projeto adota uma arquitetura organizada em camadas:

| Camada | Finalidade |
|---|---|
| RAW | Armazenamento dos dados originais das fontes. |
| TRUSTED | Dados tratados, padronizados e validados. |
| REFINED | Modelos analíticos preparados para consumo. |
| INTELLIGENCE | Indicadores, análises e visualizações. |

## 🧰 Tecnologias

| Tecnologia | Aplicação |
|---|---|
| Python | Ingestão, tratamento e validação de dados. |
| SQL | Consultas e transformação de dados. |
| Google BigQuery | Armazenamento e processamento analítico. |
| Google Cloud Dataform | Modelagem e documentação de dados. |
| Git e GitHub | Versionamento e gestão do código. |
| Looker | Visualização e exploração de indicadores (etapa futura). |

## 📚 Fontes de dados

A prioridade será utilizar fontes públicas oficiais, com documentação e rastreabilidade.

Fontes previstas:

- [IBGE](https://www.ibge.gov.br/) — informações territoriais, demográficas e econômicas.
- [Banco Central do Brasil](https://www.bcb.gov.br/) — informações econômicas e financeiras.
- [Ministério do Trabalho e Emprego](https://www.gov.br/trabalho-e-emprego/) — informações de emprego formal.
- Outras instituições públicas, conforme a evolução do catálogo de indicadores.

## 🛡️ Princípios de qualidade

A confiabilidade dos dados é um princípio central do projeto.

- Preservação dos dados originais.
- Identificação e documentação das fontes.
- Rastreabilidade das cargas.
- Validação de duplicidades e valores ausentes.
- Padronização de identificadores territoriais.
- Registro dos períodos de referência.
- Documentação das transformações e limitações metodológicas.

Dados não validados não devem ser apresentados como informações aprovadas.

## 🗺️ Roadmap

- [x] Definição inicial da proposta do produto.
- [x] Identificação das primeiras fontes de dados.
- [x] Primeira coleta de municípios pela API do IBGE.
- [x] Criação do projeto no Google Cloud.
- [x] Criação inicial do dataset e da tabela municipal.
- [x] Criação do repositório GitHub.
- [ ] Organização e versionamento do código.
- [ ] Carga dos municípios no BigQuery.
- [ ] Validação e documentação da dimensão municipal.
- [ ] Estruturação das camadas RAW, TRUSTED e REFINED.
- [ ] Construção dos primeiros indicadores demográficos e econômicos.
- [ ] Desenvolvimento da experiência de exploração territorial.

## 📌 Status atual

**Fase: Estruturação da plataforma e fundação de dados.**

O desenvolvimento está concentrado na construção da infraestrutura, organização das fontes oficiais e estabelecimento dos padrões de qualidade e documentação.

---

## 🌎 Visão

Construir uma plataforma de inteligência territorial que transforme dados públicos dispersos em informação acessível, comparável e confiável, contribuindo para uma compreensão mais profunda das realidades e oportunidades dos territórios brasileiros.

---

*Projeto independente de estudo e desenvolvimento em Engenharia de Dados, Analytics e Inteligência Territorial.*
