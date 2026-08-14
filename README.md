# Processo de Análise — Rede de Cafeterias

**Dataset:** `coffee-shop-dataset.csv` (149.116 transações, jan–jun/2023, 3 lojas)
**Público-alvo:** Gerente de Operações
**Metodologia:** processo estruturado em 6 etapas (Contexto de negócio → Entendimento da base → Hipóteses analíticas → Análise de dados → Insights → Recomendações)

Este documento registra, tópico a tópico, o raciocínio e as decisões técnicas por trás de cada etapa da análise, incluindo os prompts que direcionaram o trabalho em cada momento.

---

## 1. Definição do contexto de negócio

**Prompt utilizado:**
> "Vou colar meu dataset (ou descrever suas colunas) abaixo — depois me ajude a descobrir o que analisar primeiro e quais gráficos usar para começar."

Seguido, após o upload do arquivo, por:

> "Estou analisando os dados. Atue como um co-analista para me ajudar. As etapas da análise que eu sigo são: 1. Contexto de negócio, 2. Entendimento da base de dados, 3. Hipóteses analíticas, 4. Análise de dados, 5. Identificação de insights, 6. Recomendações de Negócio. Estamos na etapa 1 [...]"

com as respostas de negócio: consumidor da análise (Gerente de Operações), dor principal (entender crescimento do faturamento e suas alavancas) e ausência de decisão concreta a embasar.

**O que foi feito:**
Antes de formalizar o contexto, foi feita uma inspeção estrutural do CSV (linhas, colunas, tipos de dado) para embasar a conversa com fatos, em vez de assumir a estrutura da base. A partir disso, o contexto de negócio foi formalizado com três implicações práticas para o restante do trabalho:

- Como o consumidor é da área de Operações (não Marketing ou Financeiro), as alavancas priorizadas nas etapas seguintes foram as operacionalmente controláveis (mix de produto, desempenho por loja, horários de pico), não as de aquisição de clientes.
- Como não havia decisão pontual a embasar, o critério de sucesso passou a ser clareza diagnóstica — recomendações direcionais, não prescrições de investimento.
- Como a base cobre apenas 6 meses, foi registrada desde o início a limitação de não ser possível medir crescimento ano contra ano, apenas dentro do próprio período.

---

## 2. Entendimento da base de dados

**Prompt utilizado:**
> "Siga para a 'Etapa 2 — Entendimento da base de dados' e faça um overview da estrutura da base. (estatísticas descritivas, qualidade dos dados, distribuição de valores) Explique o que cada coluna representa e qual pode ser o significado de negócio desses dados. Depois responda: - que tipo de análise pode ser feita com essa base - quais perguntas de negócio poderiam ser respondidas com esses dados"

**O que foi feito:**
Foi realizado um perfil técnico completo da base via `pandas`, incluindo:

- Contagem de nulos e duplicatas (base limpa: zero nulos, zero `transaction_id` duplicado).
- Conversão das colunas monetárias (`unit_price`, `Total_Bill`), originalmente em texto no formato `"R$ 45,00"`, para tipo numérico.
- Validação de consistência: checagem de que `Total_Bill = transaction_qty × unit_price` em 100% das linhas, confirmando integridade da fonte.
- Estatísticas descritivas (média, mediana, distribuição) das variáveis numéricas.
- Mapeamento de cardinalidade das variáveis categóricas (lojas, categorias e tipos de produto, tamanhos).
- Identificação da granularidade da base: cada linha representa um item vendido, não um pedido completo (um `transaction_id` pode se repetir quando há mais de um item na mesma compra).

Cada coluna foi traduzida para seu significado de negócio (ex: `Size` como alavanca de ticket, colunas derivadas de data como insumo pronto para sazonalidade), e a saída foi fechada com uma lista de tipos de análise viáveis e perguntas de negócio respondíveis, preparando o terreno para a etapa de hipóteses.

---

## 3. Formulação de hipóteses analíticas

**Prompt utilizado:**
> "Siga para a Etapa 3 e gere as hipóteses analíticas que poderiam explicar padrões ou comportamentos relevantes usando as perguntas de negócio anteriores como base: Para cada hipótese: - explique a lógica - sugira como poderíamos testá-la usando os dados"

**O que foi feito:**
As perguntas de negócio levantadas na etapa anterior foram traduzidas em 9 hipóteses testáveis (H1–H9), organizadas em 5 blocos temáticos: crescimento (volume vs. ticket, sazonalidade), mix de produto, desempenho por loja, padrões temporais (hora e dia da semana) e tamanho do produto. Para cada hipótese, foi explicitada a lógica de negócio por trás dela e um método concreto de teste com as colunas disponíveis — critério necessário para que a etapa seguinte pudesse ser executada sem ambiguidade sobre "o que provaria o quê".

---

## 4. Teste das hipóteses e primeiro dashboard

**Prompt utilizado:**
> "Teste todas as hipóteses. Para cada hipótese, mostre os dados que a sustentam ou refutam, apresente uma visualização que evidencie o padrão, e conclua com um veredito claro: confirmada, parcialmente confirmada ou refutada. Como saída, adicione os resultados ao dashboard anterior no arquivo HTML para abrir no navegador."

**O que foi feito:**
Cada uma das 9 hipóteses foi testada com agregações em `pandas` (crescimento mês a mês, contribuição por categoria, por loja, por hora, por dia da semana, por tamanho de produto). Os resultados numéricos foram usados para atribuir um veredicto a cada hipótese:

| Veredicto | Quantidade |
|---|---|
| Confirmada | 5 (H1, H3, H5, H7, H9) |
| Parcialmente confirmada | 2 (H2, H4) |
| Refutada | 2 (H6, H8) |

O output foi entregue como dashboard HTML autocontido (dados embutidos em JSON, gráficos renderizados com Chart.js via CDN, sem dependência de servidor), com um card por hipótese contendo: contexto, gráfico, e veredicto. Optou-se por essa estrutura por hipótese porque era o nível de organização em que a análise estava sendo conduzida naquele momento.

---

## 5. Avaliação por nível acionável

**Prompt utilizado:**
> "Avalie todas as hipóteses listadas de acordo com os mecanismos acionável pelo time de Operação. Crie uma tabela com as hipóteses e adicione uma coluna mostrando o 'Nível Acionável' e preencha com valores Baixo, Médio e Alto para priorizar hipóteses com mecanismos do mais para o menos acionável."

**O que foi feito:**
As 9 hipóteses foram reavaliadas sob um critério diferente do veredicto estatístico: não "isso é verdade?", mas "isso vira uma ação que a Operação controla diretamente?". Cada hipótese recebeu uma classificação (Alto / Médio / Baixo) com a justificativa do mecanismo de ação correspondente. Esse exercício isolou 4 hipóteses de nível Alto (H1, H3, H7, H9) como as que efetivamente sustentam decisões operacionais imediatas — insumo direto para a etapa seguinte.

---

## 6. Reestruturação do dashboard por decomposição do faturamento

**Prompt utilizado:**
> "Reconstrua o dashboard em HTML reorganizando pela lógica de decomposição do faturamento, não por hipótese. Estruture em 4 blocos: (1) Visão geral [...] (2) Decomposição do crescimento: Volume vs ticket e normalização de fevereiro; (3) Alavancas por dimensão: Três painéis paralelos para loja, faixa horária e categoria [...] (4) Oportunidades: 3-4 ações prioritárias baseadas na avaliação das hipóteses por nível acionável. [...] Utilize a mesma tipografia de cores e fontes de texto utilizados na construção do dashboard em HTML anterior."

**O que foi feito:**
O dashboard foi refeito do zero com uma lógica de leitura executiva (decomposição do resultado) em vez de lógica de verificação (hipótese por hipótese), reaproveitando os mesmos dados já calculados nas etapas 4 e 5 — nenhum novo cálculo foi necessário, apenas reagregação e reapresentação. Foi calculada uma nova métrica não solicitada anteriormente: a normalização de fevereiro, comparando o crescimento medido a partir de janeiro (+103,8%) versus medido a partir do vale de fevereiro (+118,6%), para isolar o efeito de um mês atípico da leitura de tendência. A identidade visual (paleta, tipografia Fraunces/Inter/IBM Plex Mono) foi mantida integralmente, conforme solicitado, para preservar continuidade entre as peças.

---

## 7. Documento executivo consolidado por tema

**Prompt utilizado:**
> "Consolide os resultados das 8 hipóteses testadas em um documento executivo em HTML. Organize por tema (não por hipótese) agrupando: tendência de crescimento, padrões temporais, performance por loja e mix de categorias. Para cada tema, apresente o insight principal com os dados de suporte e uma recomendação acionável para o time de Operações. Use linguagem direta para um público executivo, sem jargão técnico. Inclua um resumo executivo no topo com as 3-4 conclusões mais importantes."

**O que foi feito:**
As 9 hipóteses testadas foram reagrupadas nos 4 temas solicitados (a hipótese de tamanho de produto, H9, foi incorporada ao tema de mix de categorias, por ser também uma decisão de produto). Para cada tema, o formato foi padronizado em três blocos — insight principal, dados de suporte com visualização, e recomendação de ação — e a linguagem técnica das etapas anteriores (nomes de hipóteses, termos estatísticos) foi substituída por linguagem direta voltada a um leitor executivo. Um resumo executivo com as 4 conclusões mais relevantes foi posicionado no topo do documento, e uma nota de limitação (período de apenas 6 meses) foi mantida ao final para preservar honestidade metodológica.

---

## Resumo das decisões técnicas recorrentes

- **Limpeza de dados:** conversão de colunas monetárias em formato texto brasileiro (`R$ 45,00`) para tipo numérico foi necessária em todas as etapas de cálculo.
- **Validação de integridade:** a checagem `Total_Bill = qty × unit_price` foi feita uma única vez, na Etapa 2, e reutilizada como premissa nas etapas seguintes.
- **Reuso de agregações:** os cálculos de crescimento por mês, loja, categoria e hora, feitos na Etapa 4, foram reaproveitados nas Etapas 5, 6 e 7 sem recomputação — apenas reagregados ou reapresentados sob diferentes lentes analíticas.
- **Entrega em HTML autocontido:** todos os artefatos visuais foram entregues como arquivos HTML únicos, com dados embutidos e gráficos via Chart.js (CDN), permitindo abertura direta no navegador sem dependências externas de servidor ou backend.
- **Consistência visual:** a partir do primeiro dashboard, a paleta de cores e a tipografia (Fraunces para títulos, Inter para corpo, IBM Plex Mono para rótulos técnicos) foram fixadas e reaplicadas em todas as peças subsequentes, a pedido explícito do usuário.
