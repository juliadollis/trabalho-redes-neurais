# Como treinar uma rede neural: o que muda quando se mexe em cada botão

Trabalho da disciplina de Introdução a Redes Neurais.

A mesma rede neural é treinada 117 vezes no Fashion-MNIST, mudando uma escolha de treinamento por vez, para medir o efeito de cada uma: inicialização dos parâmetros, learning rate, momentum, escalonamento do learning rate, algoritmo de otimização (SGD, RMSProp, Adam) e regularização (L2 e dropout).

Tudo está em um único notebook, que explica cada ideia antes de testá-la:

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/juliadollis/treinamento-de-redes-neurais/blob/main/treinamento_de_redes_neurais.ipynb)

## Resultado em uma tabela

Melhor combinação encontrada, escolhida no conjunto de validação e avaliada uma única vez no conjunto de teste:

| Escolha | Valor |
|---|---|
| Inicialização | Xavier (empatada com He) |
| Algoritmo | SGD |
| Momentum | 0,9 |
| Learning rate inicial | 0,01 |
| Escalonamento | cosseno |
| Regularização | nenhuma |
| Acerto no teste | 89,35% (desvio 0,12 entre três sementes) |
| Acerto no teste da configuração de base | 88,22% (desvio 0,28) |

O que cada questão mostrou:

| Questão | Opções testadas | O que foi visto |
|---|---|---|
| Inicialização | He, Xavier, normal com desvio 1, zeros | Com zeros ou escala grande demais a rede não treina (10% de acerto). He e Xavier empatam |
| Learning rate | 1,0 · 0,1 · 0,01 · 0,001 | 1,0 diverge. 0,01 é o melhor. Errar por um fator de 10 custa 1 ponto |
| Momentum | 0 · 0,5 · 0,9 · 0,9 com Nesterov | +1,3 ponto de 0 para 0,9. Parte do efeito é aumentar o passo efetivo |
| Escalonamento | constante, degraus, cosseno | O maior ganho: +0,8 a +2,1 pontos, com menos variação entre sementes |
| Algoritmo | SGD, RMSProp, Adam | Empatam quando cada um usa o seu melhor learning rate |
| Regularização | nenhuma, L2, dropout, L2 + dropout | Dropout corta o sobreajuste pela metade, mas o acerto não muda em 15 épocas |

Todos os números acima vêm da execução gravada no notebook (CPU, sementes 0, 1 e 2) e estão nas tabelas da pasta `resultados/`.

![Escalonamento do learning rate](figuras/04_escalonador.png)

## Três lições

1. Primeiro o que impede o treino, depois o ajuste fino. Inicialização errada ou learning rate grande demais derrubam o acerto de 88% para 10%. Todo o resto, somado, vale cerca de 1 ponto.
2. As escolhas interagem. Juntar a melhor opção de cada questão rendeu metade do ganho esperado e perdeu para uma configuração mais simples.
3. Sem repetir com várias sementes, não dá para concluir quase nada. A maior parte das diferenças medidas é menor que o desvio entre sementes.

## Como o experimento foi desenhado

- Dados: 50 mil imagens para treino, 10 mil para validação e 10 mil para teste.
- Rede: totalmente conectada, 784 → 512 → 256 → 128 → 10, com ReLU (567 mil parâmetros). É a mesma em todos os experimentos.
- Uma mudança por vez a partir de uma configuração de base (He, SGD, learning rate 0,01, momentum 0,9, sem escalonador, sem regularização).
- Três sementes por opção. As tabelas mostram média e desvio padrão.
- 15 épocas por treino, lotes de 128 imagens.
- As opções são comparadas na validação. O teste só é usado no fim, na configuração escolhida.

## Como rodar

No Google Colab (não precisa instalar nada):

1. Abrir o notebook pelo botão acima.
2. Menu Ambiente de execução → Alterar o tipo de ambiente de execução → GPU.
3. Menu Ambiente de execução → Executar tudo.

No próprio computador:

```bash
pip install -r requirements.txt
jupyter notebook treinamento_de_redes_neurais.ipynb
```

A execução completa leva de 10 a 30 minutos, conforme a máquina. Para um teste de poucos minutos, trocar `MODO_RAPIDO = False` por `True` na primeira célula de código. O Fashion-MNIST (cerca de 30 MB) é baixado sozinho na primeira execução.

Rodando de novo em outra máquina ou em GPU, os números mudam na primeira casa decimal e opções empatadas podem trocar de ordem. Os textos de leitura do notebook citam os números da execução gravada nele.

## O que há no repositório

| Caminho | Conteúdo |
|---|---|
| `treinamento_de_redes_neurais.ipynb` | O notebook, já executado: explicação, código, tabelas, gráficos e conclusão |
| `resultados/todas_as_medidas.csv` | Todas as medidas: uma linha por configuração, semente e época |
| `resultados/resumo_*.csv` | A tabela-resumo de cada experimento |
| `resultados/placar_geral.csv` | Todas as configurações treinadas, da melhor para a pior na validação |
| `resultados/teste.csv` | Acerto no teste da configuração de base e da vencedora |
| `figuras/` | Os gráficos do notebook em PNG |
| `requirements.txt` | Bibliotecas necessárias |

## Roteiro do notebook

| Seção | Assunto |
|---|---|
| 0 | Regras do jogo, dados, rede, laço de treinamento e ponto de partida |
| 1 | Inicialização dos parâmetros |
| 2 | Learning rate |
| 3 | Momentum |
| 4 | Escalonamento do learning rate |
| 5 | Algoritmo de otimização: SGD, RMSProp e Adam |
| 6 | Regularização: L2 e dropout |
| 7 | A melhor combinação, segunda rodada e placar geral |
| 8 | Avaliação no conjunto de teste e matriz de confusão |
| 9 | Conclusão e limites do estudo |
