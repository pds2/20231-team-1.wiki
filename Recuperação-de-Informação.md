# Métodos de Recuperação baseados em termos (_Term-based Retrieval Methods_)

## TF-IDF

Dado que $f_{t,d}$ representa o número de aparições do termo $t$ no documento $d$, temos que a fórmula da frequência do termo (_TF_) pode ser definida como:

$$
tf(t,d) = \left\{
\begin{array}{cl} 
1 + \log_{10} f_{t,d} & f_{t,d} > 0 \\
0 & f_{t, d} = 0
\end{array}
\right
$$

ou como $log_{10} (1 + f_{t, d})$.

Já a fórmula para o inverso da frequência em documentos (_IDF_) pode ser definida como

$$
idf(t) = log_{10} \frac{N}{df(t)}
$$

onde $N$ é o número total de documentos e $df(t)$ é a quantidade de documentos que contêm o termo $t$.

Por fim, temos que a pontuação *TF-IDF* do documento $d$ para o termo $t$ é dada por:

$$
tfidf(t, d) = tf(t, d) \cdot idf(t)
$$

o que pode ser interpretado como a frequência do termo $t$ no documento $d$ multiplicado pelo peso de relevância do termo, que seria o inverso da frequência com a qual ele aparece em documentos. 

## BM25

O *BM25* é uma extensão do *TF-IDF* que procura melhorar como o modelo lida com a *saturação de termos* (a ideia que a partir de certo número de aparições, o aumento na relevância do documento deveria diminuir) e com o *tamanho dos documentos* (quanto menor o documento, mais cada aparição do termo deve impactar na sua relevância).

Tendo $k_1$ como o parâmetro que controla a curva da saturação dos termos e $b$ o parâmetro que controla a normalização dos documentos, temos que a pontuação *BM25* pode ser calculada como:

$$
bm25(t, d) = \frac{(k_1 + 1) \cdot tf(t, d)}{k_1 \cdot ((1 - b) + b \cdot (l_d/l_{avg})) + tf(t, d)} \cdot idf(t)
$$

onde $l_d$ é o tamanho do documento $d$ e $l_{avg}$ é o tamanho médio de documento da coleção.

# Modelo Vetorial

No modelo vetorial, cada documento e cada pesquisa/busca são representados por vetores. Cada entrada do vetor corresponde a um termo diferente. A definição de termo depende da aplicação, podendo ser palavras, palavras chaves ou frases. Se um termo ocorre em um documento, o valor da entrada correspondente é positiva. Esses valores também são chamados de pesos e são calculados  através de modelos como o **TF-IDF** e o **BM25**.

O ranqueamento de relevância dos documentos em relação a uma busca podem ser calculados através do ângulo entre esses vetores. Quanto menor o ângulo entre o vetor de um documento e o da busca, mais relevante aquele documento é. Como os vetores são compostos apenas por valores não negativos, todos estão no "primeiro quadrante". Logo, podemos usar o cosseno do ângulo entre os vetores como uma medida da proximidade entre os vetores: quanto maior o cosseno, menor o ângulo e, consequentemente, mais próximos eles estão.

# TODO LSA/LSI

https://en.wikipedia.org/wiki/Latent_semantic_analysis