# Fonte 1: Modelos Probabilísticos Aplicados a Apostas Esportivas

Este documento apresenta os fundamentos matemáticos e estatísticos da modelagem probabilística no futebol e outros esportes coletivos. Estes modelos são a base utilizada tanto por sindicatos de apostadores quanto pelas próprias casas de apostas para prever probabilidades reais de eventos.

## 1. A Distribuição de Poisson no Futebol

A Distribuição de Poisson é um modelo estatístico que expressa a probabilidade de um número de eventos ocorrer em um intervalo fixo de tempo ou espaço, sob a premissa de que esses eventos ocorrem com uma taxa média conhecida e de forma independente desde o último evento.

No futebol, a distribuição de Poisson é amplamente utilizada para prever o número de gols marcados por cada equipe em uma partida.

### A Fórmula de Poisson
A probabilidade de uma equipe marcar exatamente \(k\) gols é dada por:

\[P(k; \lambda) = \frac{\lambda^k \cdot e^{-\lambda}}{k!}\]

Onde:
- \(\lambda\) é a média esperada de gols (força de ataque do time A multiplicada pela força de defesa do time B, multiplicada pela média geral do campeonato).
- \(e\) é a base do logaritmo natural (aproximadamente 2.71828).
- \(k!\) é o fatorial de \(k\).

### Exemplo Prático de Cálculo de Expectativa de Gols (\(\lambda\))
Para calcular \(\lambda\) para o Time Mandante:
1. **Força de Ataque Mandante**: Média de gols marcados pelo Mandante em casa / Média de gols marcados por todos os mandantes do campeonato.
2. **Força de Defesa Visitante**: Média de gols sofridos pelo Visitante fora / Média de gols sofridos por todos os visitantes do campeonato.
3. **Média Esperada (\(\lambda_{Mandante}\))**: Força de Ataque Mandante \(\times\) Força de Defesa Visitante \(\times\) Média de gols de mandantes do campeonato.

Após calcular \(\lambda_{Mandante}\) e \(\lambda_{Visitante}\), as probabilidades de resultados exatos (ex: 1x0, 2x1) são calculadas multiplicando as probabilidades individuais de cada placar. A soma dessas probabilidades gera as chances de Vitória, Empate e Derrota (1X2).

---

## 2. O Sistema de Rating Elo

Originalmente desenvolvido por Arpad Elo para o xadrez, o sistema de rating Elo é usado em apostas esportivas para medir a força relativa de equipes ao longo do tempo de forma dinâmica.

### Funcionamento Matemático
A cada partida, o rating de ambas as equipes é atualizado com base no resultado real versus o resultado esperado.

1. **Cálculo da Expectativa de Vitória de A contra B (\(E_A\))**:
\[E_A = \frac{1}{1 + 10^{(R_B - R_A)/400}}\]
Onde \(R_A\) e \(R_B\) são os ratings atuais das equipes A e B.

2. **Atualização do Rating após o Jogo**:
\[R'_A = R_A + K \cdot (S_A - E_A)\]
Onde:
- \(R'_A\) é o novo rating.
- \(K\) é um fator de peso constante (determina o impacto de uma única partida no rating).
- \(S_A\) é o resultado real (1 para vitória, 0.5 para empate, 0 para derrota).

Se uma equipe com rating muito alto vence uma equipe fraca, a variação de rating é mínima. Se a equipe fraca vence (zebra), há uma transferência massiva de pontos de rating, ajustando rapidamente a estimativa de força real da equipe para as próximas rodadas.

---

## 3. Limitações dos Modelos Probabilísticos Clássicos
Embora eficientes, esses modelos clássicos ignoram variáveis contextuais cruciais:
- **Lesões e Suspensões**: Ausência de jogadores-chave.
- **Motivação**: Jogo de fim de temporada onde um time não disputa mais nada vs. um time lutando contra o rebaixamento.
- **Condições Climáticas e do Gramado**: Influenciam o ritmo de jogo e médias de gols.
- **Efeito Viagem/Logística**: Viagens longas em competições continentais (ex: Copa Libertadores).
