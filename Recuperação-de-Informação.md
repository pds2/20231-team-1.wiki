# Métodos de Recuperação baseados em termos (_Term-based Retrieval Methods_)

## Modelos de Ponderação

### TF-IDF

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

### BM25

O *BM25* é uma extensão do *TF-IDF* que procura melhorar como o modelo lida com a *saturação de termos* (a ideia que a partir de certo número de aparições, o aumento na relevância do documento deveria diminuir) e com o *tamanho dos documentos* (quanto menor o documento, mais cada aparição do termo deve impactar na sua relevância).

Tendo $k_1$ como o parâmetro que controla a curva da saturação dos termos e $b$ o parâmetro que controla a normalização dos documentos, temos que a pontuação *BM25* pode ser calculada como:

$$
bm25(t, d) = \frac{(k_1 + 1) \cdot tf(t, d)}{k_1 \cdot ((1 - b) + b \cdot (l_d/l_{avg})) + tf(t, d)} \cdot idf(t)
$$

onde $l_d$ é o tamanho do documento $d$ e $l_{avg}$ é o tamanho médio de documento da coleção.

Uma variação da fórmula de IDF comumente usada para o BM25 é a seguir:

$$
idf(t)=ln(\frac{N-df(t)+0.5}{df(t)+0.5}+1)
$$

## Modelos de ranqueamento

### Modelo Vetorial

No modelo vetorial, cada documento e cada pesquisa/busca são representados por vetores. Cada entrada do vetor corresponde a um termo diferente. A definição de termo depende da aplicação, podendo ser palavras, palavras chaves ou frases. Se um termo ocorre em um documento, o valor da entrada correspondente é positiva. Esses valores também são chamados de pesos e são calculados  através de modelos como o **TF-IDF** e o **BM25**.

$$
d_j = \begin{bmatrix} w(t_1, d_j) & w(t_2, d_j) & \ldots & w(t_m, d_j)\end{bmatrix}
$$

O ranqueamento de relevância dos documentos em relação a uma busca podem ser calculados através do ângulo entre esses vetores. Quanto menor o ângulo entre o vetor de um documento e o da busca, mais relevante aquele documento é. Como os vetores são compostos apenas por valores não negativos, todos estão no "primeiro quadrante". Logo, podemos usar o cosseno do ângulo entre os vetores como uma medida da proximidade entre os vetores: quanto maior o cosseno, menor o ângulo e, consequentemente, mais próximos eles estão.

### LSA/LSI

O modelo LSA/LSI pode ser entendido como uma extensão do modelo vetorial clássico. O ranqueamento de relevância dos documentos é calculado da mesma forma (ângulo entre os vetores da busca e do documento). Entretanto, os vetores utilizados não são os mesmos do modelo vetorial.

No modelo LSA/LSI, ao invés de calcularmos vetores para cada documento com uma entrada por termo, calculamos a chamada matriz termo-documento (_document-term matrix_) $X$, onde cada linha representa um termo e cada coluna representa um documento, com os valores $X_{i,j}$ tendo como valor o peso do termo $i$ no documento $j$:

$$
X = \begin{bmatrix} 
w(t_1, d_1) & w(t_1, d_2) & \ldots & w(t_1, d_n) \\
w(t_2, d_1) & w(t_2, d_2) & \ldots & w(t_2, d_n) \\
\vdots      & \vdots      & \ddots & \vdots      \\
w(t_m, d_1) & w(t_m, d_2) & \ldots & w(t_m, d_n)
\end{bmatrix}
$$

Até esse momento, temos uma matriz na qual as colunas são os vetores que temos no modelo vetorial clássico. O diferencial é que, com o objetivo de capturar melhor a semelhança entre os termos, substituímos essa matriz $X$ por sua aproximação de posto baixo (_low rank approximation_) $X_k$, onde $k$ é o rank da matriz reduzida (e a dimensão do espaço vetorial que ela representa). As dimensões nesse novo espaço vetorial não correspondem mais a um único termo, mas a uma "mistura" de termos semelhantes. A ideia é que vetores que tem semelhança semântica (falam dos mesmos assuntos), mas não são próximos no espaço vetorial inicial (pois usam palavras diferentes) são transferidos para esse espaço vetorial reduzido onde sua proximidade é maior.

$$
X_k = T_k \Sigma_k D_k^T
$$

**Observação**: após essa transformação, os vetores dos documentos passam a poder conter entradas negativas, mas isso não atrapalha em nada o funcionamento do modelo.

Nessa fatoração, temos que cada $d_j = T_k \Sigma_k \hat{d_j} \rightarrow \hat{d_j} = \Sigma_k^{-1} T_k^T d_j$. Portanto, para compararmos um vetor de busca $q$ no espaço vetorial inicial com os vetores dos documentos no espaço reduzido, precisamos fazer estas mesmas transformações lineares nele:

$$
\hat{q} = \Sigma_k^{-1} T_k^T q
$$

Por fim, basta compararmos os ângulos de $\hat{q}$ com os vetores de documentos $\hat{d_j}$, ambos previamente multiplicados à esquerda por $\Sigma_k$ para escalar as entradas de acordo com os valores singulares, e teremos um ranqueamento de relevância.

$$
relevancia(d_j, q) = cos(\hat{q} \Sigma_k, \hat{d_j} \Sigma_k)
$$