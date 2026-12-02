# Curso de Redes Neurais em Grafos (PT-BR)

Adaptação em português do [**Graph Neural Network Course**](https://github.com/mlabonne/graph-neural-network-course), de [Maxime Labonne](https://github.com/mlabonne): quatro notebooks práticos de introdução às Redes Neurais em Grafos (GNNs) com [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/).

> **Sobre esta adaptação.** O roteiro, os conjuntos de dados e os experimentos seguem o curso original. O texto e o código foram reescritos em português — não é uma tradução literal — e cada notebook ganhou uma seção extra que confere "na mão" a fórmula da camada estudada. Todo o crédito pela concepção do curso é do autor original; se este material for útil, visite e dê uma estrela no [repositório dele](https://github.com/mlabonne/graph-neural-network-course).

## Notebooks

| # | Notebook | Tema | Dados | Artigo original | Colab |
|---|---|---|---|---|---|
| 1 | [Redes Convolucionais em Grafos (GCN)](1_Redes_Convolucionais_em_Grafos.ipynb) | Representação de grafos no PyG, camada GCN, classificação de nós, *embeddings* | Zachary's Karate Club | [Graph Convolutional Networks: Introduction to GNNs](https://mlabonne.github.io/blog/posts/2022_02_20_Graph_Convolution_Network.html) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leticia-tavares/graph-neural-network-course-ptbr/blob/main/1_Redes_Convolucionais_em_Grafos.ipynb) |
| 2 | [Redes de Atenção em Grafos (GAT)](2_Redes_de_Atencao_em_Grafos.ipynb) | Autoatenção, múltiplas cabeças, GATv2, comparação com GCN | CiteSeer | [Graph Attention Networks: Self-Attention Explained](https://mlabonne.github.io/blog/posts/2022-03-09-Graph_Attention_Network.html) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leticia-tavares/graph-neural-network-course-ptbr/blob/main/2_Redes_de_Atencao_em_Grafos.ipynb) |
| 3 | [GraphSAGE](3_GraphSAGE.ipynb) | Amostragem de vizinhos, *mini-batches*, agregadores, escalabilidade | PubMed | [GraphSAGE: Scaling up Graph Neural Networks](https://mlabonne.github.io/blog/posts/2022-04-06-GraphSAGE.html) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leticia-tavares/graph-neural-network-course-ptbr/blob/main/3_GraphSAGE.ipynb) |
| 4 | [Graph Isomorphism Network (GIN)](4_Graph_Isomorphism_Network.ipynb) | Teste de Weisfeiler-Lehman, *pooling* global, classificação de grafos | PROTEINS | [GIN: How to Design the Most Powerful Graph Neural Network](https://mlabonne.github.io/blog/posts/2022-04-25-Graph_Isomorphism_Network.html) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leticia-tavares/graph-neural-network-course-ptbr/blob/main/4_Graph_Isomorphism_Network.ipynb) |

Os notebooks estão versionados **sem as saídas**; basta executá-los do início ao fim.

## O que há de diferente em relação ao original

- **Seções "na mão".** GCN: normalização simétrica com álgebra matricial. GAT: cálculo dos coeficientes de atenção. GraphSAGE: fórmula da `SAGEConv`. GIN: implementação do teste de Weisfeiler-Lehman e conferência da `GINConv`.
- **Resultados relatados como medidos.** Os comentários descrevem o que foi obtido ao executar o código, inclusive quando difere do artigo original (por exemplo, a GAT nem sempre supera a GCN no CiteSeer; a GCN fica presa na classe majoritária no PROTEINS).
- **Avaliação.** No notebook 3, a validação é feita no grafo inteiro; no notebook 4, há uma linha de referência (classe majoritária) e as grades de acerto/erro usam os grafos de teste correspondentes às previsões.
- **Exercícios e referências** ao final de cada notebook, com ponte para predição de enlaces.

## Como executar

**Google Colab:** use os botões da tabela. A primeira célula de cada notebook instala o que faltar.

**Localmente:**

```bash
git clone https://github.com/leticia-tavares/graph-neural-network-course-ptbr.git
cd graph-neural-network-course-ptbr
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Observações:

- O notebook 3 usa o `NeighborLoader`, que exige `pyg-lib` ou `torch-sparse` — veja as [instruções de instalação do PyG](https://pytorch-geometric.readthedocs.io/en/latest/install/installation.html).
- Os conjuntos de dados são baixados automaticamente para a pasta `dados/` na primeira execução.
- O treino da GAT no notebook 3 leva alguns minutos em CPU.

## Créditos e referências

- **Curso original:** Maxime Labonne, [*Graph Neural Network Course*](https://github.com/mlabonne/graph-neural-network-course) e os artigos correspondentes em seu [blog](https://mlabonne.github.io/blog/). O autor também publicou o livro *Hands-On Graph Neural Networks Using Python* (Packt, 2023).
- T. N. Kipf, M. Welling, [*Semi-Supervised Classification with Graph Convolutional Networks*](https://arxiv.org/abs/1609.02907), 2016.
- P. Veličković et al., [*Graph Attention Networks*](https://arxiv.org/abs/1710.10903), 2018.
- S. Brody, U. Alon, E. Yahav, [*How Attentive are Graph Attention Networks?*](https://arxiv.org/abs/2105.14491), 2022.
- W. Hamilton, R. Ying, J. Leskovec, [*Inductive Representation Learning on Large Graphs*](https://arxiv.org/abs/1706.02216), 2017.
- K. Xu et al., [*How Powerful are Graph Neural Networks?*](https://arxiv.org/abs/1810.00826), 2019.

Adaptação para o português: [Letícia Tavares](https://github.com/leticia-tavares).
