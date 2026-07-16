# Engenharia de Prompts e Cicatrizes (Troubleshooting)

Este documento registra o processo de desenvolvimento e refinamento dos prompts utilizados dentro do NotebookLM durante a análise das fontes de algoritmos de apostas esportivas, documentando erros ("cicatrizes"), aprendizados e melhorias de performance na interação com a IA.

---

## 1. Primeiras Tentativas (Prompts Simples)

No início dos testes com o NotebookLM, foram executados prompts mais genéricos sem delimitação de regras e persona.

### Prompt Simples 1
> **User**: "Me explica como as casas de apostas ganham dinheiro."

#### Resposta da IA:
*A IA forneceu um resumo genérico dizendo que as pessoas perdem e a casa ganha, mas falhou em explicar a matemática por trás das odds e o conceito exato de overround de forma estruturada.*

#### Cicatriz / Ponto de Falha:
- **Falta de Profundidade Técnica**: A resposta foi muito simplista e comercial, sem demonstrar as equações matemáticas ou explicar como o balanceamento do livro de apostas (book balancing) funciona na prática.

---

## 2. Refinamento de Prompts (Prompts Avançados/Estruturados)

Para obter respostas de nível profissional, foram aplicadas técnicas de Engenharia de Prompts (roleplay, restrições claras de formato, solicitações de fórmulas passo a passo).

### Prompt Avançado 2 (Explicando Conceitos Complexos)
> **User**: "Aja como um Engenheiro Quantitativo (Quant) especializado no mercado de apostas esportivas. Com base apenas nas fontes fornecidas, explique detalhadamente a mecânica matemática do 'Overround' (margem da casa). Apresente a fórmula geral, um exemplo prático com três resultados possíveis (Vitória Mandante, Empate, Vitória Visitante) e demonstre matematicamente como a casa garante lucro sem se expor ao risco."

#### Resposta da IA (Formatada e Correta):
*A IA utilizou corretamente os conceitos das fontes fornecidas, gerando a fórmula do Overround:*
\[\text{Overround} = \left( \sum_{i=1}^{n} \frac{1}{\text{Odd}_i} \right) - 1\]
*E demonstrou passo a passo, através de um exemplo de 1X2, como a probabilidade implícita ultrapassa 100%, gerando o lucro embutido conhecido como margem da casa ou vigorish.*

#### O que funcionou:
- **Roleplay ("Aja como um...")**: Definiu o tom técnico correto e o nível de jargão adequado (Quant).
- **Limitação de Contexto ("Com base apenas nas fontes...")**: Evitou que a IA alucinasse ou trouxesse dados genéricos de fora das fontes selecionadas.
- **Estruturação de Saída ("Apresente a fórmula geral, um exemplo...")**: Garantiu que a resposta viesse com formato matemático e representações visuais legíveis.

---

## 3. Cicatrizes e Soluções (Troubleshooting)

Durante as sessões de estudo com o NotebookLM, foram identificadas algumas limitações e comportamentos que exigiram contorno:

### A. Alucinação de Fórmulas Matemáticas em Markdown
* **Problema**: O NotebookLM às vezes quebra a renderização de fórmulas matemáticas escritas em LaTeX se elas não forem explicitadas entre delimitadores padrão (\`$$\` ou \`\(...\)\`).
* **Solução**: Sempre adicionar ao prompt a restrição: *"Apresente todas as fórmulas matemáticas formatadas estritamente em notação LaTeX legível em Markdown usando delimitadores de bloco \`$$\` ou em linha \`\(...\)\`."*

### B. Confusão de Fontes e Escopo
* **Problema**: Ao perguntar sobre "algoritmos preditivos", a IA tendia a generalizar usando conhecimentos genéricos da internet sobre regressão linear simples, ignorando os detalhes específicos de Poisson e Elo presentes nas fontes enviadas.
* **Solução**: Restringir o escopo com palavras-chave fortes de instrução no início do prompt, como: *"Analise especificamente a seção 'Distribuição de Poisson no Futebol' do documento 'Fonte 1'..."*

### C. Geração de Códigos Incompletos
* **Problema**: Ao pedir exemplos em Python para calcular o Critério de Kelly ou Poisson, a IA do NotebookLM tendia a truncar o código no meio devido a limites internos de tokens gerados em caixas de chat de leitura rápida.
* **Solução**: Pedir scripts modulares e focados em apenas uma função por vez (ex: pedir apenas a função de Poisson, e depois pedir a função do Critério de Kelly em um prompt subsequente).
