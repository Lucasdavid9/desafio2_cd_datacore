# Desafio de Ciência de Dados: Catálogo de Streaming

## Integrantes

- Lucas David Martins de Jesus
- Marcos Eduardo de Sousa Barbosa


## Estrutura do repositório

```text
.
├── dados/
│   └── catalogo_streaming.csv
├── analise_streaming.ipynb
└── README.md
```

- `dados/catalogo_streaming.csv`: base original (fictícia), sem alterações.
- `analise_streaming.ipynb`: notebook executado e comentado.
- `README.md`: este arquivo.

## Como rodar

Abra o notebook e use **"Reiniciar e executar tudo"**. A base é lida com:

```python
pd.read_csv('dados/catalogo_streaming.csv')
```

Bibliotecas necessárias: `pandas`, `numpy`, `scipy` e `matplotlib`.

## A base

Catálogo fictício de uma plataforma de streaming, com 532 linhas brutas (520 títulos únicos) e 13 colunas. A base tem problemas propositais para praticar a limpeza: duplicatas, valores ausentes, gêneros escritos de formas diferentes e durações impossíveis.

## Perguntas investigadas

1. **Quais gêneros geram mais visualizações?** Apoia decisões de licenciamento e produção.
2. **Filmes mais longos têm avaliações melhores?** Mostra se a duração influencia a satisfação.
3. **Filmes Originais têm avaliação média maior que Licenciados?** Ajuda a justificar a produção de conteúdo próprio. Respondida com teste de hipótese.

## Principais conclusões

- **Gêneros:** Ação e Comédia lideram em visualizações típicas. Documentário tem a menor audiência, mas a maior nota média.
- **Duração e nota:** correlação positiva, porém fraca (Spearman = 0,16).
- **Teste de hipótese (t de Welch):**
  - Hipótese nula (H0): as médias de Originais e Licenciados são iguais.
  - Hipótese alternativa (H1): as médias são diferentes.
  - Resultado: Originais 3,68 contra Licenciados 3,37 (diferença de 0,31), valor-p = 4,09e-08.
  - Como o valor-p é menor que 0,05, rejeitamos H0. A diferença não é acaso, e o efeito é moderado (d de Cohen = 0,56).
- **Limitações:** base fictícia, análise observacional (não prova causa) e sem controle por gênero, ano ou país.

## Divisão do trabalho

- **Lucas David:** limpeza dos dados, definição das perguntas e revisão final.
- **Marcos Eduardo:** teste de hipótese e README.