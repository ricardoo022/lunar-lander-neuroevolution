# Analise dos Experimentos

## Dados analisados

Foram analisados todos os ficheiros `log*.txt` encontrados nas pastas de resultados do projeto, excluindo a pasta `venv`. Cada log contem, por geracao, a fitness do melhor individuo, a topologia da rede e o genotipo correspondente.

As metricas usadas nesta analise foram:

- **Fitness inicial media**: media da melhor fitness na geracao inicial.
- **Fitness final media**: media da melhor fitness na ultima geracao.
- **Desvio padrao final**: variabilidade da fitness final entre as 5 execucoes.
- **Melhor fitness final**: melhor valor final observado entre as execucoes.
- **Melhoria media**: diferenca media entre fitness final e fitness inicial.
- **Geracao media ate 137.9**: rapidez com que as execucoes atingiram uma fitness elevada. Quando nem todas atingiram esse valor, e indicado o numero de execucoes que o conseguiram.

Nota importante: os logs nao guardam diretamente a taxa de sucesso de aterragem. Assim, as conclusoes abaixo baseiam-se na fitness registada durante a evolucao. Para concluir sobre sucesso real de aterragem, e necessario carregar os melhores individuos e testa-los em multiplos episodios, medindo fitness media e taxa de sucesso.

## Resultados gerais

| Experimento | Runs | Fitness inicial media | Fitness final media | Desvio final | Melhor final | Melhoria media | Geracao media ate 137.9 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `01_required_1_shape8-12-2_pop100_gen100_mut0.008_cross0.5_elite0_tour5_wind0` | 5 | 85.443 | 137.856 | 0.056 | 137.929 | 52.413 | 51.6 / 5 |
| `02_required_2_shape8-12-2_pop100_gen100_mut0.05_cross0.5_elite0_tour5_wind0` | 5 | 61.756 | 137.929 | 0.004 | 137.933 | 76.173 | 43.4 / 5 |
| `03_required_3_shape8-12-2_pop100_gen100_mut0.008_cross0.9_elite0_tour5_wind0` | 5 | 137.626 | 137.832 | 0.131 | 137.934 | 0.205 | 52.8 / 4 |
| `04_required_4_shape8-12-2_pop100_gen100_mut0.05_cross0.9_elite0_tour5_wind0` | 5 | 137.522 | 137.899 | 0.011 | 137.918 | 0.377 | 53.8 / 5 |
| `05_required_5_shape8-12-2_pop100_gen100_mut0.008_cross0.5_elite1_tour5_wind0` | 5 | 137.049 | 137.894 | 0.018 | 137.915 | 0.845 | 66.0 / 4 |
| `06_required_6_shape8-12-2_pop100_gen100_mut0.05_cross0.5_elite1_tour5_wind0` | 5 | 85.904 | 137.907 | 0.022 | 137.929 | 52.004 | 63.0 / 5 |
| `07_required_7_shape8-12-2_pop100_gen100_mut0.008_cross0.9_elite1_tour5_wind0` | 5 | 85.045 | 137.873 | 0.092 | 137.923 | 52.828 | 54.5 / 4 |
| `08_required_8_shape8-12-2_pop100_gen100_mut0.05_cross0.9_elite1_tour5_wind0` | 5 | 112.760 | 137.889 | 0.008 | 137.899 | 25.129 | 70.2 / 4 |
| `Exp1_mut0.008_cross0.5_elite0` | 5 | 112.188 | 137.863 | 0.079 | 137.920 | 25.675 | 28.2 / 5 |
| `Exp2_mut0.05_cross0.5_elite0` | 5 | 111.650 | 137.903 | 0.051 | 137.939 | 26.252 | 42.2 / 4 |
| `Exp3_mut0.008_cross0.9_elite0` | 5 | 137.739 | 137.878 | 0.088 | 137.934 | 0.139 | 64.2 / 5 |
| `Exp4_mut0.05_cross0.9_elite0` | 5 | 137.567 | 137.901 | 0.004 | 137.907 | 0.334 | 49.8 / 5 |
| `Exp5_mut0.008_cross0.5_elite1` | 5 | 111.395 | 137.912 | 0.008 | 137.923 | 26.517 | 70.4 / 5 |
| `Exp6_mut0.05_cross0.5_elite1` | 5 | 85.359 | 137.871 | 0.070 | 137.911 | 52.512 | 58.0 / 4 |
| `Exp7_mut0.008_cross0.9_elite1` | 5 | 137.520 | 137.874 | 0.093 | 137.930 | 0.354 | 55.8 / 4 |
| `Exp8_mut0.05_cross0.9_elite1` | 5 | 111.301 | 137.891 | 0.014 | 137.908 | 26.590 | 78.0 / 5 |
| `Logs_wihtout_wind` | 5 | 111.974 | 137.886 | 0.062 | 137.919 | 25.912 | 55.5 / 4 |
| `Logs_with_wind` | 5 | 137.085 | 137.754 | 0.042 | 137.830 | 0.668 | nao atingiu |

## Leitura dos resultados

### 1. Todas as configuracoes sem vento convergem para valores muito proximos

As experiencias sem vento terminam quase todas entre `137.83` e `137.93`. Isto mostra que o algoritmo consegue encontrar controladores com fitness elevada para o ambiente sem vento em praticamente todas as configuracoes testadas.

No entanto, a proximidade dos valores finais tambem significa que a fitness final isolada nao separa muito bem as configuracoes. Para comparar os metodos, e mais informativo olhar para estabilidade, rapidez de convergencia e variabilidade entre execucoes.

### 2. A mutacao alta tende a ser mais consistente

Nas experiencias principais, a mutacao `0.05` apresenta alguns dos melhores resultados medios e menores desvios:

- `02_required_2`: fitness final media `137.929`, desvio `0.004`.
- `04_required_4`: fitness final media `137.899`, desvio `0.011`.
- `06_required_6`: fitness final media `137.907`, desvio `0.022`.
- `08_required_8`: fitness final media `137.889`, desvio `0.008`.

Isto sugere que, neste problema e com a funcao objetivo atual, uma taxa de mutacao mais elevada favorece a exploracao sem degradar demasiado as boas solucoes. A mutacao `0.008` tambem funciona, mas apresenta maior variabilidade em algumas configuracoes, por exemplo em `03_required_3` e `07_required_7`.

### 3. O crossover 0.5 foi competitivo e, em alguns casos, melhor que 0.9

Comparando configuracoes semelhantes, o crossover `0.5` nao ficou atras do `0.9`. Pelo contrario, algumas das melhores medias aparecem com crossover `0.5`:

- `02_required_2`: mutacao `0.05`, crossover `0.5`, elitismo `0`, media `137.929`.
- `06_required_6`: mutacao `0.05`, crossover `0.5`, elitismo `1`, media `137.907`.
- `Exp5`: mutacao `0.008`, crossover `0.5`, elitismo `1`, media `137.912`.

Uma explicacao plausivel e que os pesos de uma rede neuronal sao interdependentes. Recombinar demasiado frequentemente pode partir combinacoes de pesos que funcionam bem em conjunto. Assim, um crossover mais moderado pode preservar melhor controladores ja razoaveis, deixando a mutacao fazer ajustes locais.

### 4. O elitismo nao foi sempre decisivo

O elitismo ajuda teoricamente a preservar os melhores individuos, mas nos resultados observados nao ha uma vantagem universal. Algumas configuracoes sem elitismo foram tao boas ou melhores que as equivalentes com elitismo:

- `02_required_2` sem elitismo obteve media `137.929`.
- `06_required_6` com elitismo obteve media `137.907`.

Isto indica que, para estes parametros e esta funcao objetivo, a populacao ja consegue manter boas solucoes mesmo sem elitismo. Ainda assim, o elitismo continua defensavel, porque reduz o risco de perder boas solucoes por reavaliacao ou variacao genetica. A diferenca pratica, contudo, parece pequena.

### 5. A convergencia e muito rapida em varias execucoes

Muitas experiencias atingem valores perto do maximo logo nas primeiras geracoes. Por exemplo:

- `Exp1` atingiu `137.9` em media pela geracao `28.2`.
- `02_required_2` atingiu `137.9` em media pela geracao `43.4`.
- `Exp4` atingiu `137.9` em media pela geracao `49.8`.

Isto sugere que 100 geracoes sao suficientes para estas configuracoes. Em algumas experiencias, as geracoes finais parecem servir mais para estabilizar e refinar ligeiramente a solucao do que para produzir grandes saltos de desempenho.

### 6. As experiencias com vento tiveram desempenho inferior

A pasta `Logs_with_wind` apresenta fitness final media `137.754`, abaixo da pasta `Logs_wihtout_wind`, que obteve `137.886`. Alem disso, nenhuma das execucoes com vento atingiu `137.9`.

Isto indica que o vento torna o problema mais dificil e que a configuracao usada sem vento nao transfere perfeitamente para um ambiente mais instavel. Para a Meta 2, isto justifica experimentar alteracoes especificas, como:

- aumentar ligeiramente a capacidade da rede, por exemplo `(8, 16, 2)` ou `(8, 12, 8, 2)`;
- aumentar diversidade, usando mutacao mais exploratoria;
- avaliar cada individuo em mais do que um episodio ou com sementes diferentes;
- adaptar a funcao objetivo para valorizar estabilidade lateral e recuperacao de perturbacoes.

## Melhores configuracoes observadas

Considerando apenas a fitness final media, as melhores configuracoes foram:

1. `02_required_2`: mutacao `0.05`, crossover `0.5`, elitismo `0`, media `137.929`.
2. `Exp5`: mutacao `0.008`, crossover `0.5`, elitismo `1`, media `137.912`.
3. `06_required_6`: mutacao `0.05`, crossover `0.5`, elitismo `1`, media `137.907`.
4. `Exp2`: mutacao `0.05`, crossover `0.5`, elitismo `0`, media `137.903`.
5. `Exp4`: mutacao `0.05`, crossover `0.9`, elitismo `0`, media `137.901`.

A configuracao mais forte e consistente parece ser mutacao `0.05` com crossover `0.5`. O elitismo pode ser mantido ou removido, pois os resultados nao mostram uma diferenca decisiva.

## Conclusoes

Os resultados mostram que o algoritmo evolucionario implementado e capaz de evoluir controladores eficazes para o Lunar Lander sem vento. Todas as configuracoes principais atingiram fitness final elevada, o que valida a representacao por pesos reais da rede neuronal, a selecao por torneio, o crossover uniforme e a mutacao gaussiana adaptativa.

A taxa de mutacao teve impacto relevante. A mutacao `0.05` foi, em geral, mais consistente do que `0.008`, sugerindo que o problema beneficia de maior exploracao do espaco de pesos. Isto e particularmente plausivel porque pequenas alteracoes nos pesos da rede podem nao ser suficientes para alterar comportamentos de voo de forma significativa.

O crossover `0.5` mostrou-se competitivo e frequentemente superior ao `0.9`. Isto sugere que recombinacao excessiva pode prejudicar combinacoes de pesos ja ajustadas. Em redes neuronais, os genes nao sao independentes; por isso, partir demasiado frequentemente blocos de pesos pode reduzir a qualidade dos descendentes.

O elitismo nao apresentou uma vantagem clara nos resultados obtidos. Embora seja uma tecnica teoricamente util para preservar os melhores individuos, neste conjunto de experiencias o seu efeito foi pequeno. A decisao de o manter pode ser justificada por seguranca e estabilidade, mas nao pelos resultados como fator claramente dominante.

As experiencias com vento tiveram pior desempenho, o que confirma que o ambiente com vento e mais exigente. A melhor estrategia para a Meta 2 devera partir da melhor configuracao sem vento, mas introduzir alteracoes orientadas para robustez, como avaliacao em multiplos episodios, maior diversidade genetica e possivelmente uma rede com maior capacidade.

## Limitacoes da analise

Esta analise usa apenas os valores de fitness guardados nos logs. Como a funcao objetivo foi definida manualmente, fitness elevada nao garante automaticamente uma taxa de sucesso perfeita. Para completar a analise experimental do relatorio, recomenda-se testar os melhores individuos finais de cada configuracao em muitos episodios independentes e registar:

- fitness media de teste;
- taxa de sucesso;
- numero medio de passos ate terminar;
- comportamento qualitativo observado, como queda brusca, aterragem fora da plataforma, estabilizacao perto do solo ou uso excessivo dos motores.

Sem essa validacao adicional, as conclusoes sao fortes relativamente ao processo evolutivo, mas ainda incompletas relativamente ao desempenho real de aterragem.
