# Ljung-Box Statistic
If a certain series has $m$ observations, the Ljung-Box statistic is a weighted sum of the squares of the autocorrelations with varying lags.

When GARCH(1,1) model is implemented, a useful and scientific way to determine if the model is good is by first computing the Ljung-Box statistic for $u_i^2$ and then computing the Ljung-Box statistic for $u_i^2/\sigma_i^2$.

If the second value is significantly lower than the first value, then the model has done a good job of removing autocorrelation.

The assumption underlying a GARCH model is that volatility changes with the passage of time. When $u_i^2$ is high, there is a tendency for $u_{i+1}^2,u_{i+2}^2,\cdots$ to be high; when $u_i^2$ is low, there is a tendency for $u_{i+1}^2,u_{i+2}^2,\cdots$ to be low. We can test how true this is by examining the autocorrelation structure and this is where the Ljung-Box test comes in handy.