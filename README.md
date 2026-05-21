## Interpretação da saída do modelo OLS

Após estimar o modelo de Regressão Linear Simples com `statsmodels`, a saída apresenta os principais coeficientes do modelo.

A equação geral da regressão linear simples é:

\[
\hat{Y} = \alpha + \beta X
\]

Neste projeto, a variável dependente é o tempo de entrega e a variável explicativa é a distância percorrida. Assim, a equação estimada foi:

\[
\widehat{tempo} = 7{,}7367 + 1{,}9290 \cdot distancia
\]

O termo `Intercept` representa o intercepto da reta, também chamado de \(\alpha\). Ele indica o valor estimado de `tempo` quando a variável `distancia` é igual a zero.

O coeficiente associado à variável `distancia` representa o \(\beta\), ou seja, a inclinação da reta. Neste exemplo, o valor de \(\beta = 1{,}9290\), indicando que, para cada aumento de uma unidade na distância, espera-se um aumento médio de aproximadamente 1,9290 unidades no tempo de entrega.

O valor de `R-squared`, ou \(R^2\), foi igual a aproximadamente 0,997. Isso indica que cerca de 99,7% da variação observada no tempo de entrega é explicada pela distância percorrida.

Em uma regressão linear simples, com apenas uma variável explicativa e com intercepto, o \(R^2\) também corresponde ao quadrado da correlação de Pearson entre \(X\) e \(Y\).

# Resumo dos principais resultados
 ----------------------------------------
R-quadrado: 0.9972
Intercepto / Alfa: 7.7367
Coeficiente da distância / Beta: 1.9290

Equação estimada:
tempo_estimado = 7.7367 + 1.9290 * distancia
