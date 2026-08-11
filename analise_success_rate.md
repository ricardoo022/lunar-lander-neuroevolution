# Analise por Taxa de Sucesso

## Objetivo

Esta analise complementa a analise por fitness guardada nos logs de treino. Como a fitness e uma funcao objetivo manual, valores elevados de fitness nao garantem necessariamente que o controlador aterre com sucesso de forma consistente. Por isso, foi avaliada a taxa de sucesso dos melhores individuos finais de cada log.

Cada `log*.txt` foi avaliado carregando o ultimo individuo guardado e testando-o em `100` episodios independentes. Para cada individuo foram registados:

- taxa de sucesso de aterragem;
- numero de sucessos em 100 episodios;
- fitness media em teste;
- fitness final observada durante o treino.

Os resultados completos foram guardados em `success_rate_results.csv`.

## Criterio de escolha

O melhor experimento deve ser escolhido principalmente pela taxa de sucesso media entre as suas execucoes independentes. A fitness media de teste deve ser usada como criterio secundario, sobretudo quando duas configuracoes apresentam taxas de sucesso semelhantes.

Assim, foram considerados dois niveis de comparacao:

- **melhor individuo isolado**: melhor `log*.txt` individual;
- **melhor configuracao geral**: melhor pasta de experimento, agregando as 5 execucoes quando disponiveis.

Para escolher uma configuracao de algoritmo, a comparacao por pasta e mais importante do que escolher apenas o melhor log isolado, porque mede consistencia entre execucoes.

## Resultados agregados por experimento

| Experimento | Runs | Success rate medio | Melhor success rate | Fitness media de teste |
|---|---:|---:|---:|---:|
| `02_required_2_shape8-12-2_pop100_gen100_mut0.05_cross0.5_elite0_tour5_wind0` | 5 | 0.97 | 1.00 | 134.14 |
| `07_required_7_shape8-12-2_pop100_gen100_mut0.008_cross0.9_elite1_tour5_wind0` | 5 | 0.90 | 1.00 | 122.57 |
| `08_required_8_shape8-12-2_pop100_gen100_mut0.05_cross0.9_elite1_tour5_wind0` | 5 | 0.87 | 1.00 | 116.98 |
| `06_required_6_shape8-12-2_pop100_gen100_mut0.05_cross0.5_elite1_tour5_wind0` | 5 | 0.87 | 0.99 | 116.73 |
| `Logs_wihtout_wind` | 5 | 0.85 | 1.00 | 104.54 |
| `04_required_4_shape8-12-2_pop100_gen100_mut0.05_cross0.9_elite0_tour5_wind0` | 5 | 0.82 | 1.00 | 106.78 |
| `05_required_5_shape8-12-2_pop100_gen100_mut0.008_cross0.5_elite1_tour5_wind0` | 5 | 0.78 | 0.98 | 94.43 |
| `01_wind_best_meta1_shape8-12-2_pop100_gen100_mut0.05_cross0.5_elite0_tour5_wind1` | 5 | 0.75 | 0.80 | 102.74 |
| `03_required_3_shape8-12-2_pop100_gen100_mut0.008_cross0.9_elite0_tour5_wind0` | 5 | 0.72 | 1.00 | 82.70 |
| `01_required_1_shape8-12-2_pop100_gen100_mut0.008_cross0.5_elite0_tour5_wind0` | 5 | 0.66 | 1.00 | 56.24 |
| `Logs_with_wind` | 5 | 0.61 | 0.81 | 83.66 |

## Melhor configuracao geral

A melhor configuracao geral foi:

`02_required_2_shape8-12-2_pop100_gen100_mut0.05_cross0.5_elite0_tour5_wind0`

Esta configuracao corresponde a:

- rede `(8, 12, 2)`;
- populacao `100`;
- `100` geracoes;
- mutacao `0.05`;
- crossover `0.5`;
- elitismo `0`;
- torneio de tamanho `5`;
- sem vento.

Obteve uma taxa de sucesso media de `0.97`, ou seja, em media, os melhores individuos das 5 execucoes aterraram com sucesso em 97 de cada 100 episodios de teste. Tambem teve fitness media de teste elevada (`134.14`), muito acima das restantes configuracoes agregadas.

Este resultado torna a configuracao `02_required_2` a melhor escolha para representar o metodo sem vento, porque combina sucesso elevado com consistencia entre varias execucoes.

## Melhor individuo isolado

O melhor individuo isolado observado foi:

`07_required_7_shape8-12-2_pop100_gen100_mut0.008_cross0.9_elite1_tour5_wind0/log4.txt`

Resultado em teste:

- success rate: `1.00`;
- sucessos: `100/100`;
- fitness media de teste: `137.886`.

Apesar de este individuo ter sido o melhor log individual, a configuracao `07_required_7` teve success rate medio de `0.90`, abaixo dos `0.97` da configuracao `02_required_2`. Portanto, `07_required_7/log4.txt` e o melhor controlador individual encontrado nesta avaliacao, mas `02_required_2` e a melhor configuracao geral.

## Comparacao com a analise por fitness

A analise por fitness ja sugeria que a configuracao com mutacao `0.05` e crossover `0.5` era uma das mais fortes. A avaliacao por taxa de sucesso confirma essa conclusao de forma mais robusta.

No entanto, os resultados tambem mostram que a fitness final de treino nao e suficiente para escolher o melhor controlador. Varios logs tiveram fitness final perto de `137.9`, mas taxas de sucesso muito diferentes. Por exemplo, alguns individuos com fitness de treino elevada ficaram abaixo de `0.50` de success rate em teste.

Isto acontece porque a fitness usada no treino mede uma combinacao de distancia, velocidade, angulo, contacto das pernas e bonus de aterragem. Essa metrica ajuda a guiar a evolucao, mas nao substitui uma avaliacao direta da tarefa final: aterrar com sucesso.

## Experiencias com vento

As experiencias com vento tiveram desempenho inferior. A pasta original `Logs_with_wind` obteve success rate medio de `0.61`, enquanto a nova experiencia `01_wind_best_meta1...wind1` obteve `0.75` em 5 runs.

Isto sugere que a configuracao baseada na melhor experiencia sem vento melhorou o desempenho com vento, mas ainda nao atingiu a robustez observada no ambiente sem vento. Para vento, seria recomendavel continuar os testes com:

- mais episodios de teste por individuo;
- possivel avaliacao durante treino com multiplas sementes;
- ajustes na funcao objetivo para penalizar melhor instabilidade lateral.

## Conclusao

Com base na taxa de sucesso, a melhor configuracao geral e `02_required_2`, com mutacao `0.05`, crossover `0.5` e sem elitismo. Esta configuracao obteve `0.97` de success rate medio em 5 execucoes, sendo a mais consistente e a melhor candidata para representar o resultado final sem vento.

O melhor individuo isolado foi `07_required_7/log4.txt`, com `100/100` sucessos e fitness media de teste `137.886`. Ainda assim, para comparar algoritmos, a configuracao `02_required_2` e preferivel porque apresenta melhor desempenho medio entre execucoes independentes.
