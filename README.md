# 📊 Caderno Temático NotebookLM: Algoritmos de BETs e Apostas Esportivas

[![GitHub license](https://img.shields.io/github/license/mashape/apistatus.svg)]()
[![NotebookLM Study Guide](https://img.shields.io/badge/NotebookLM-AI%20Study%20Guide-blueviolet)]()
[![AI Project](https://img.shields.io/badge/DIO-Desafio%20de%20Projeto-orange)]()

Este repositório foi desenvolvido para o desafio de projeto da **DIO (Digital Innovation One)**: *"Acelere sua Aprendizagem com IA: Explore o Poder do NotebookLM"*. 

O objetivo deste projeto é explorar o poder da Inteligência Artificial aplicada ao aprendizado ativo, utilizando o **Google NotebookLM** para estruturar, sintetizar e revisar de forma aprofundada a matemática, a estatística e os algoritmos de Machine Learning que regem as plataformas de apostas esportivas (BETs).

---

## 🎯 Contexto e Objetivos

### O Tema: Algoritmos de Apostas Esportivas (BETs)
O mercado de apostas esportivas online expandiu-se massivamente, impulsionado por algoritmos avançados e modelos matemáticos de alta precisão. Compreender o funcionamento interno desse mercado não é apenas útil para potenciais modeladores preditivos ou analistas de dados, mas também crucial para conscientização matemática sobre a real probabilidade de lucro e risco financeiro.

### Objetivos de Estudo:
1. **Compreender as Métricas Probabilísticas**: Entender como modelos tradicionais (ex: Distribuição de Poisson, Modelos de Classificação Elo) são aplicados no esporte.
2. **Desvendar as Margens das Operadoras**: Compreender matematicamente a margem de lucro embutida nas odds (o *Overround*).
3. **Mapear Modelos Modernos**: Conhecer o papel de algoritmos de Machine Learning (XGBoost, Random Forests) e métricas modernas como Expected Goals (xG).
4. **Validar Gestão de Risco**: Estudar estratégias de proteção de capital e alocação de ativos (Critério de Kelly).

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM e estruturar nossa base de conhecimento livre de alucinações genéricas, criamos e selecionamos 3 artigos técnicos estruturados. Você pode acessá-los diretamente na pasta [fontes/](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/fontes/):

1. **[Fonte 1: Modelos Probabilísticos](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/fontes/fonte1_modelagem_probabilistica.md)**: Detalhamento matemático da **Distribuição de Poisson** e do **Sistema de Rating Elo**.
2. **[Fonte 2: Precificação e Risco das Casas](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/fontes/fonte2_funcionamento_odds_casas.md)**: Explicação sobre **Odds**, **Probabilidade Implícita**, **Overround** e balanceamento do fluxo de capital.
3. **[Fonte 3: IA e Aprendizado de Máquina](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/fontes/fonte3_machine_learning_apostas.md)**: Engenharia de variáveis, papel do **Expected Goals (xG)**, algoritmos de classificação (**XGBoost**, **Regressão Logística**) e o processo de **Backtesting**.

---

## 🧠 Engenharia de Prompts & "Cicatrizes"

A interação com a inteligência artificial do NotebookLM foi refinada através de testes. Documentamos nossa curva de aprendizado e ajustes no documento de **[Testes e Cicatrizes](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/prompts/testes_e_cicatrizes.md)**.

### Exemplos do Processo de Refinamento:

*   ❌ **Prompt Simples (Pouco eficaz)**: *"Me explica como as casas de apostas ganham dinheiro."*
    *   **Resultado**: Resposta muito conceitual, focando em "perdas de clientes", sem demonstrar o funcionamento numérico da precificação.
*   🚀 **Prompt Avançado (Sucesso)**: *"Aja como um Engenheiro Quantitativo (Quant) especializado no mercado de apostas esportivas. Com base apenas nas fontes fornecidas, explique detalhadamente a mecânica matemática do 'Overround' (margem da casa). Apresente a fórmula geral..."*
    *   **Resultado**: Resposta técnica contendo a fórmula matemática do Overround, aplicação no mercado 1X2 e simulação exata mostrando a soma de probabilidade superior a 100%.

> [!TIP]
> **Cicatriz de Aprendizado**: IAs muitas vezes alucinam fórmulas matemáticas ou geram markdown quebrado em LaTeX se não especificarmos os delimitadores corretos. Adicionar instruções como *"formate as fórmulas matemáticas estritamente em notação LaTeX legível"* resolveu este problema na maioria dos prompts de estudo.

---

## 📖 Miniguia de Estudo (Entrega Final)

Consolidação dos conhecimentos adquiridos por meio da IA e da curadoria das fontes.

### 📝 Resumo Estruturado do Assunto

*   **Fundamento Matemático**: Casas de apostas não criam odds baseadas em quem acham que vai ganhar puramente. Elas calculam a probabilidade real de um evento e aplicam um multiplicador redutor.
*   **O Filtro do Overround**: O Overround é a taxa embutida na odd. Por exemplo, em odds de 1.90 vs 1.90 para eventos com 50% de chance teórica (como cara ou coroa), a soma das probabilidades é de $105.26\%$. Os $5.26\%$ a mais representam a margem de lucro livre de risco da casa se o volume de apostas for equilibrado.
*   **A Evolução das Previsões**: Previsões baseadas em estatísticas simples (ex: histórico de vitórias) dão lugar a modelos de aprendizado de máquina que analisam variáveis de qualidade como **Expected Goals (xG)**, que quantifica a chance de gols com base em dados espaciais da finalização, e algoritmos modernos como **XGBoost** que corrigem recursivamente erros de árvore de decisão.
*   **A Regra de Ouro**: A única forma de vencer o sistema a longo prazo é encontrar **Apostas de Valor (Value Bets)**, ou seja, odds oferecidas maiores do que as probabilidades reais do evento se concretizar, gerindo o dinheiro usando o **Critério de Kelly** para mitigar riscos de falência.

### 🔍 Glossário e Conceitos Aprendidos
Consulte o dicionário de termos matemáticos e do mercado no arquivo **[Glossário Técnico](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/miniguia/glossario.md)**.

### 📋 Prompts de Estudo Reutilizáveis
Acesse uma lista pronta de instruções para colar na IA e impulsionar suas próximas revisões em **[Prompts Reutilizáveis](file:///C:/Users/gregs/.gemini/antigravity/scratch/miniguia-estudos-notebooklm/miniguia/prompts_reutilizaveis.md)**.

---

## 🛠️ Como Clonar e Usar este Projeto no seu NotebookLM

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/SEU-USUARIO/miniguia-estudos-notebooklm.git
   cd miniguia-estudos-notebooklm
   ```

2. **Acesse o Google NotebookLM**:
   - Vá para [NotebookLM](https://notebooklm.google/).

3. **Crie um novo Notebook** e faça o upload das fontes localizadas na pasta `fontes/` deste projeto:
   - `fonte1_modelagem_probabilistica.md`
   - `fonte2_funcionamento_odds_casas.md`
   - `fonte3_machine_learning_apostas.md`

4. **Comece a estudar**:
   - Use o guia em `miniguia/prompts_reutilizaveis.md` para iniciar as conversas e extrair resumos ou criar o seu Guia de Estudos Personalizado direto na plataforma!
