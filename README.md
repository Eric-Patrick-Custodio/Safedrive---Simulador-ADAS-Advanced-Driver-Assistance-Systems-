# SafeDrive – Simulador ADAS

Simulador, em Python, de um sistema de assistência ao motorista (ADAS). Ele recebe a velocidade e a leitura dos sensores do carro e avalia o risco de colisão e de saída de faixa.

Projeto da disciplina Algoritmos e Programação I, do 1º semestre de Ciência da Computação no Mackenzie.

## Como funciona

1. **Sensores:** recebe três leituras de distância e usa a mediana, para descartar uma leitura errada.
2. **Distância segura:** calcula com base na velocidade, no tempo de reação e no atrito da pista.
3. **Colisão frontal:** classifica como `SEGURO`, `ATENÇÃO` ou `RISCO DE COLISÃO` e decide se aciona a frenagem automática (AEB).
4. **Faixas:** verifica a margem lateral, que aumenta acima de 80 km/h.
5. **Status geral:** junta as avaliações em uma decisão final.

## Como executar

Precisa do Python 3.

```bash
python safedrive.py
```

O programa não mostra perguntas na tela. Digite um valor por linha, nesta ordem:

| Ordem | Valor | Exemplo |
|---|---|---|
| 1 | Velocidade do carro (km/h) | 100 |
| 2 | Velocidade do carro da frente (km/h) | 60 |
| 3 a 5 | Três leituras de distância (m) | 30, 32 e 90 |
| 6 | Atrito da pista | 0.7 |
| 7 | Modo: 1 esportivo, 2 normal, 3 seguro | 2 |
| 8 | Distância da faixa esquerda (m) | 1.2 |
| 9 | Distância da faixa direita (m) | 0.6 |

Resultado desse exemplo:

```text
Distância validada: 32.00 m
Distância segura: 97.85 m
Status frontal: RISCO DE COLISÃO
AEB: ACIONADO
Margem lateral exigida: 0.70 m
Faixa esquerda: NORMAL
Faixa direita: PERIGO DE INVASÃO
STATUS GERAL: INTERVENÇÃO CRÍTICA EXIGIDA
```

## Restrições do trabalho

O enunciado não permitia listas, laços, classes nem funções prontas como `sort()`, `min()` e `max()`. Por isso, a mediana foi feita só com condicionais.
