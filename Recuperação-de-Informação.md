# Métodos de Recuperação baseados em termos (_Term-based Retrieval Methods_)

## TF-IDF

Dado que $f_{t,d}$ representa o número de aparições do termo $t$ no documento $d$, temos que a fórmula da frequência do termo pode ser definida como:

$$
tf(t,d) = \left \{
\begin{array}{cl} 
1 + \log_{10} f_{t,d} & f_{t,d} > 0 \\
0 & f_{t, d} = 0
\end{array}
\right
$$

ou como $log_{10} (1 + f_{t, d})$ 

## BM25

# Modelo Vetorial
