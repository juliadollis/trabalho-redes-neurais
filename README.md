# Trabalho de Redes Neurais

Disciplina: Introdução a Redes Neurais

Rede densa treinada no Fashion-MNIST, mudando uma escolha de treinamento por vez:

- inicialização dos parâmetros
- learning rate
- momentum
- escalonamento do learning rate
- otimizador (SGD, RMSProp, Adam)
- regularização (L2 e dropout)

Tudo está no notebook [`treinamento_de_redes_neurais.ipynb`](treinamento_de_redes_neurais.ipynb), já executado.

## Resultado

| Escolha | Melhor opção |
|---|---|
| Inicialização | Xavier (empatada com He) |
| Otimizador | SGD |
| Momentum | 0,9 |
| Learning rate inicial | 0,01 |
| Escalonamento | cosseno |
| Regularização | nenhuma |
| Acerto no teste | 89,35% (base: 88,22%) |

- Inicialização com zeros ou com desvio 1: a rede não treina (10% de acerto).
- Learning rate 1,0 diverge. Errar o melhor valor por um fator de 10 custa cerca de 1 ponto.
- O escalonador foi o maior ganho: +0,8 a +2,1 pontos.
- SGD, RMSProp e Adam empatam quando cada um usa o seu melhor learning rate.
- O dropout reduz o sobreajuste pela metade, mas não muda o acerto em 15 épocas.
- Juntar a melhor opção de cada experimento rendeu menos que o esperado.

![Escalonamento do learning rate](figuras/04_escalonador.png)

## Detalhes

- dados: 50 mil imagens de treino, 10 mil de validação, 10 mil de teste
- rede: 784 → 512 → 256 → 128 → 10, com ReLU
- 15 épocas, lotes de 128
- 3 sementes por opção (117 treinos no total)
- escolha feita na validação, teste usado só no final

## Para rodar

```bash
pip install -r requirements.txt
jupyter notebook treinamento_de_redes_neurais.ipynb
```

- roda em CPU, de 10 a 30 minutos
- para testar rápido: `MODO_RAPIDO = True` na primeira célula

## Arquivos

| Caminho | Conteúdo |
|---|---|
| `treinamento_de_redes_neurais.ipynb` | Notebook com código, tabelas, gráficos e conclusão |
| `resultados/` | Tabelas em CSV |
| `figuras/` | Gráficos em PNG |
| `requirements.txt` | Bibliotecas |
