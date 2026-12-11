# Desenvolvimento do Dashboard Data Marts – América Latina

## 1. Objetivo

Desenvolver um dashboard interativo para monitoramento dos Data Marts dos países da América Latina, utilizando dois arquivos de referência:

1. **Imagem de background:** `a_dark_high_tech_futuristic_dashboard_background.png`
2. **Especificação técnica:** `dashboard_data_marts_latam_spec.json`

A imagem deve ser utilizada como plano de fundo estrutural da interface. Todos os componentes, tabelas, indicadores, gráficos e processos devem ser construídos programaticamente, em tempo de execução.

## 2. Diretriz arquitetural

Adotar uma arquitetura baseada em camadas:

- Background: imagem estática utilizada como estrutura visual.
- Frontend: componentes dinâmicos renderizados sobre a imagem.
- Data Layer: serviços responsáveis pela obtenção e atualização dos dados.
- Backend: APIs para consulta de metadados e indicadores.
- Data Warehouse: fonte das informações dos Data Marts.
- DBT: responsável pelas transformações, documentação e testes de qualidade.

**IMPORTANTE:** Não reproduzir a imagem inteira como uma imagem estática contendo informações. Utilizar exclusivamente a imagem limpa como background e construir os elementos interativos por código.

## 3. Estrutura visual

Respeitar rigorosamente as três divisões existentes na imagem.

### ÁREA 1 — ESQUERDA: Países e Responsáveis

Renderizar dinamicamente:

- Tabela de países.
- Sigla ISO-2.
- Nome do país.
- Código ISO-3.
- Responsável pelo Data Mart.
- Campo de pesquisa.
- Ordenação por coluna.
- Paginação.

Interações:
- Selecionar país.
- Filtrar registros.
- Atualizar informações conforme o país selecionado.

### ÁREA 2 — CENTRO: Processo ETL

Construir uma representação visual dinâmica do processo ETL/ELT.

Etapas:

1. Sources: bancos de dados, arquivos, APIs e Cloud.
2. Transformations: processamento e modelagem com DBT.
3. Data Mart: destino das tabelas transformadas.

Exibir:
- Fontes de dados.
- Tecnologias utilizadas.
- Nome dos projetos DBT.
- Quantidade de modelos processados.
- Status das transformações.
- Indicadores de qualidade.
- Linhagem dos dados.
- Status da carga.

Implementar animações:
- Fluxo de partículas representando movimentação dos dados.
- Iluminação dos componentes ativos.
- Indicadores de execução.
- Mudança de cores conforme o status.
- Animação de conclusão das etapas.

Estados possíveis:
- Pending.
- Running.
- Completed.
- Failed.
- Warning.

### ÁREA 3 — DIREITA: Resumo Executivo

Construir cards e gráficos dinâmicos com:

1. Quantidade total de tabelas.
2. Volume total armazenado.
3. Nome do projeto DBT.
4. Data e horário da última carga.
5. Volume de dados por país.
6. Status geral da plataforma.
7. Indicadores de qualidade e confiabilidade.

Implementar gráficos de barras horizontais para comparar o volume armazenado por país.

Os indicadores devem responder aos filtros aplicados nas demais áreas.

## 4. Identidade visual

Utilizar a imagem fornecida como referência obrigatória.

Características:
- Dark Mode.
- Glassmorphism.
- Transparência nos componentes.
- Sombras suaves.
- Bordas neon azul e ciano.
- Detalhes em roxo.
- Tipografia moderna.
- Ícones tecnológicos.
- Animações suaves.

Não alterar a estrutura, proporção ou posicionamento das três áreas do background.

Os componentes devem possuir fundo transparente ou semitransparente, permitindo a visualização dos elementos gráficos originais.

## 5. Requisitos técnicos

Utilizar o arquivo JSON como especificação técnica principal.

Respeitar:
- Identificadores dos componentes.
- Estrutura de dados.
- Nomenclatura dos indicadores.
- Definições de cores.
- Estados do pipeline.
- Regras de interação.
- Entidades sugeridas.

Não utilizar os valores demonstrativos do JSON como dados reais de produção.

Criar uma camada de configuração independente da interface.

## 6. Integração de dados

Preparar uma arquitetura que permita integração com:

- DBT Cloud ou DBT Core.
- Amazon Redshift.
- Snowflake.
- Databricks SQL.
- APIs REST.
- Orquestradores ETL/ELT.

Prever serviços para consultar:

- Inventário de Data Marts.
- Países e responsáveis.
- Tabelas e modelos DBT.
- Execuções dos pipelines.
- Volume de armazenamento.
- Indicadores de qualidade.
- Histórico de cargas.

Separar os dados de demonstração dos dados de produção.

## 7. Interatividade

O dashboard deverá permitir:

- Filtrar por país.
- Visualizar informações individuais de cada Data Mart.
- Consultar o status das execuções.
- Atualizar indicadores.
- Navegar entre projetos DBT.
- Consultar volumes armazenados.
- Identificar falhas de processamento.
- Aplicar filtros cruzados entre componentes.

## 8. Responsividade

Preservar a composição original em telas desktop.

Em dispositivos menores:
- Reorganizar as três áreas verticalmente.
- Preservar a legibilidade.
- Adaptar tabelas e gráficos.
- Manter as funcionalidades de interação.

## 9. Entregáveis esperados

Desenvolver:

1. Interface completa do dashboard.
2. Componentes independentes e reutilizáveis.
3. Camada de dados desacoplada.
4. Serviços de integração preparados para APIs.
5. Animações do pipeline ETL.
6. Filtros e interações funcionais.
7. Dados mockados para demonstração.
8. Documentação técnica da solução.

## 10. Critério de aceite

O resultado deve apresentar visualmente a mesma estrutura da imagem de referência, com as três áreas preenchidas por componentes reais renderizados em tempo de execução.

A imagem deve permanecer estática como background.

Tabelas, cards, gráficos, textos, indicadores e animações devem ser elementos independentes, alimentados por dados dinâmicos.

Priorizar uma arquitetura escalável, modular e preparada para integração com o ecossistema de Engenharia de Dados e DBT.