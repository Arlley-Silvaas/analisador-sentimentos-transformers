# Analisador de Sentimentos com Transformers

## Sobre o projeto

Este projeto tem como objetivo desenvolver um analisador de sentimentos capaz de classificar avaliações de produtos em três categorias: **positivo, neutro e negativo**.

Para isso, utilizamos técnicas de Processamento de Linguagem Natural (PLN) e Redes Neurais, com o modelo DistilBERT, baseado na arquitetura Transformer.

## Objetivos

- Desenvolver um sistema de classificação automática de sentimentos.
- Aplicar conceitos de Redes Neurais e Transformers.
- Comparar um modelo tradicional de aprendizado de máquina com um modelo baseado em Transformer.
- Avaliar o desempenho dos modelos por meio de métricas de classificação.

## Base de dados

Foi utilizada a base **B2W-Reviews01**, composta por avaliações de produtos publicadas no site Americanas.com.

As avaliações foram classificadas conforme suas notas:

- Notas 1 e 2: Negativo.
- Nota 3: Neutro.
- Notas 4 e 5: Positivo.

## Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- Scikit-learn
- PyTorch
- Hugging Face Transformers
- DistilBERT

## Metodologia

O desenvolvimento foi dividido nas seguintes etapas:

1. Carregamento e limpeza da base de dados.
2. Preparação e classificação das avaliações.
3. Separação dos dados em treinamento, validação e teste.
4. Desenvolvimento de um modelo baseline utilizando TF-IDF e Regressão Logística.
5. Implementação e treinamento do DistilBERT.
6. Avaliação e comparação dos resultados.

## Resultados

Foram utilizados dois modelos para comparação:

- **Baseline:** TF-IDF + Regressão Logística.
- **Transformer:** DistilBERT multilíngue.

### Experimento reduzido do DistilBERT

Devido às limitações de processamento, foi realizado um experimento reduzido com 2.000 avaliações para treinamento, 500 para validação e uma época.

| Métrica | Resultado |
|---|---:|
| Acurácia | 78,40% |
| F1 Macro | 54,31% |
| Training Loss | 0,676759 |
| Validation Loss | 0,600935 |

Esses resultados representam o experimento reduzido e não devem ser confundidos com os resultados obtidos no treinamento original.

### Resultados do experimento original

O treinamento original apresentou:

- Acurácia: 85,33%.
- F1 Macro: 73,78%.

## Integrantes
- Nathan Pereira de amorim gato
- Allyssandrus Barbosa da Silva
- Ryan Roger Mizael de Oliveira
- Leandro Costa De Almeida Filho
- Arlley Alisson Silvestre da Silva

## Conclusão

O projeto demonstra a aplicação de Redes Neurais e Transformers na análise automática de sentimentos em avaliações de produtos, explorando as possibilidades e limitações da classificação de textos em língua portuguesa.

## Como executar

O notebook pode ser aberto pelo Google Colab. As bibliotecas necessárias devem ser instaladas conforme as instruções presentes no próprio notebook.
