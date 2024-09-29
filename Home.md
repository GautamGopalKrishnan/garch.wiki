# GARCH

Generalized autoregressive conditional heteroscedasticity (GARCH) is a model to estimate volatilities. An important application for using such models is predicting stock prices in the future (by various methods such as Monte Carlo simulations). Details about this can be found in a related project [here](https://github.com/GautamGopalKrishnan/montecarlo) on github.

The GARCH(1,1) model was proposed by Bollerslev in 1986. A related but simpler model is the Exponential Weighted Moving Average (EWMA).

The equation for GARCH(1,1) is given by

<p align="center"> $\sigma_n^2 = \gamma V_L + \alpha u_{n-1}^2 + \beta\sigma_{n-1}^2$</p>

The meaning of the variables are as follows:
- $S_i$: Price of the stock index on day $i$
- $V_L$: Long term volatility
- $u_i$: The percent change of the market variable (i.e $\frac{S_i - S_{i-1}}{S_{i-1}}$)
- $\sigma_i$: The volatility on day $i$, as estimated at the end of day $i-1$.
- $\omega$:   This is $\gamma V_L$ which is introduced for convenience.

$\alpha, \beta, \gamma$ are weights which sum to $1$.

The EWMA model is a particular case of GARCH(1, 1) where $\gamma = 0$.

- The GARCH(1, 1) model can also be written

<p align="center"> $\sigma_n^2 = \omega + \alpha u_{n-1}^2 + \beta\sigma_{n-1}^2$</p>

This is the form we use to estimate the parameters. The long term volatility $V_L$ is then given by $\frac{\omega}{1-\alpha-\beta}$.

- Given historical data of a stock index, the parameters $\omega, \alpha, \beta$ are values which maximize

<p align="center"> $\sum\left(-\ln(\sigma_i^2) - \frac{u_i^2}{\sigma_i^2}\right)$</p>

by the maximum likelihood method.

- Once these parameters are known, the expected value of the volatility in the future (say $t$ days from now) can be computed from

<p align="center"> $\mathbb{E}[\sigma_{n+t}^2] = V_L + (\alpha+\beta)^t(\sigma_n^2 - V_L)$</p>

- The GARCH (1,1) model recognizes that over time the variance tends to get pulled back to a long-run average level of $V_L$.

- The $(1,1)$ in GARCH(1,1) indicates that $\sigma_n^2$ is based on the most recent observation of $u^2$ and the most recent estimate of the variance rate. The more general GARCH(p, q) model calculates $\sigma_n^2$ from the most recent $p$ observations on $u^2$ and the most recent $q$ estimates of the variance rate. The GARCH(1,1) is by far the most popular of the GARCH models.
