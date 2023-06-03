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

# Modelo Vetorial
