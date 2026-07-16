# Glossário Técnico: Algoritmos e Termos de Apostas Esportivas

Este glossário reúne as terminologias matemáticas, estatísticas e operacionais fundamentais para compreender o ecossistema de algoritmos em casas de apostas e modelagens preditivas quantitativas.

---

## Termos de Apostas e Mercado

### 1. Odds (Cotações)
Representação numérica da probabilidade implícita de um evento acontecer. Além de refletir as chances estimadas, as odds determinam o retorno financeiro em caso de acerto. Podem ser apresentadas nos formatos Decimal (ex: 2.00), Fracionário (ex: 1/1) ou Americano (ex: +100).

### 2. Overround (Margem da Casa / Vig / Juice)
A margem matemática que as casas de apostas embutem nas cotações para garantir rentabilidade a longo prazo. É calculada somando todas as probabilidades implícitas de um mercado; o valor que excede 100% constitui o Overround.

### 3. Book Balanceado (Balanced Book)
O estado ideal para uma casa de apostas, onde a distribuição dos valores apostados em cada resultado possível compensa perfeitamente os payouts. Nesse cenário, o lucro da casa é equivalente ao overround exato, anulando sua exposição ao risco estatístico de um resultado atípico.

### 4. Value Bet (Aposta de Valor)
Uma aposta cujo valor estimado de probabilidade pelo apostador (ou seu modelo preditivo) é maior do que a probabilidade implícita oferecida pela odd da casa de apostas. Matematicamente, ocorre quando:
\[\text{Probabilidade Estimada} \times \text{Odd} > 1\]

### 5. Arbitrage Betting (Surebet / Arbitragem)
Prática de apostar em todos os resultados possíveis de um evento em diferentes operadoras de apostas, aproveitando a discrepância de odds entre elas para garantir um lucro garantido (sem risco), independentemente de quem saia vencedor.

---

## Termos de Matemática e Modelagem Preditiva

### 6. Distribuição de Poisson
Modelo de probabilidade discreta que descreve a chance de ocorrência de eventos independentes em um intervalo fixo. No futebol, é utilizado para modelar e prever a quantidade de gols que cada equipe deve marcar em uma partida.

### 7. Expected Goals (xG)
Métrica probabilística avançada que atribui a cada finalização a chance de ela resultar em gol. É calculada com base em dados históricos e variáveis da jogada (como distância do gol, ângulo de chute, parte do corpo usada e pressão defensiva).

### 8. Critério de Kelly
Fórmula matemática usada para determinar o tamanho ideal de uma aposta (stake) proporcional ao tamanho atual da banca do investidor, visando maximizar o crescimento logarítmico do capital a longo prazo. A fórmula padrão é:
\[f^* = \frac{bp - q}{b}\]
Onde:
- \(f^*\) é a fração da banca a ser apostada.
- \(b\) são as odds líquidas (Odd - 1).
- \(p\) é a probabilidade real estimada de vitória.
- \(q\) é a probabilidade de derrota (\(1 - p\)).

### 9. Log Loss (Perda Logística)
Métrica de avaliação de modelos probabilísticos de classificação. Em vez de medir apenas a precisão (acerto de quem vence), ela penaliza severamente previsões confiantes que estão erradas, sendo crucial para avaliar a qualidade de calibração de um modelo de odds.

### 10. Backtesting
Processo de testar um modelo preditivo ou estratégia de apostas em um conjunto de dados históricos reais para simular sua rentabilidade, comportamento e níveis de oscilação financeira (drawdown) antes de usá-lo com dinheiro de verdade.
