# Lista de Exercícios — Validação Cruzada e Regressão Não Linear

Resolução da lista de **Introdução à Estatística Computacional** (Sistemas de Informação — UESB)
sobre validação cruzada (k = 5) e modelos de regressão não linear.

Tudo está em [`lista_validacao_cruzada.ipynb`](lista_validacao_cruzada.ipynb): código, saídas
e as respostas escritas logo abaixo de cada questão. O notebook já vem executado, então o
GitHub renderiza tabelas e gráficos direto na página.

## O que cada questão cobre

1. Regressão linear com validação cruzada.
2. Regressão polinomial (linear / grau 2 / grau 3).
3. Regressão exponencial (linearização com `ln`).
4. Regressão logarítmica vs. linear.
5. Regressão potência (log-log).
6. Regressão logística de crescimento com `scipy.optimize.curve_fit`.
7. Árvore de decisão para regressão (varia `max_depth`).
8. Random Forest vs. árvore vs. regressão linear múltipla.
9. k-NN para regressão (varia `n_neighbors`).
10. Comparação geral de seis modelos numa base parabólica simulada.

Em todas as questões com validação cruzada uso o mesmo critério:
`KFold(n_splits=5, shuffle=True, random_state=42)`.

## Alguns resultados que valem destacar

| Questão | Resultado principal |
|---|---|
| Q2 | Polinômio grau 3 venceu (MQE ~23,9 contra 353,6 do linear) — relação com pico |
| Q3 | Exponencial quase perfeito (R2 ~1,000 na escala log; MQE ~0,28) |
| Q4 | Logarítmico MQE ~2,32 contra 53,5 do linear |
| Q6 | Logística: L ~101,6 (teto de adoção ~100%) |
| Q8 | Regressão linear venceu Random Forest e árvore (base pequena e quase linear) |
| Q9 | Melhor k-NN com n_neighbors = 3 |
| Q10 | Polinômio grau 2 escolhido (modelo "verdadeiro"); linear teve o maior erro |

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook lista_validacao_cruzada.ipynb
```

## Arquivos

- `lista_validacao_cruzada.ipynb` — resolução completa (código + respostas).
- `requirements.txt` — bibliotecas usadas.
