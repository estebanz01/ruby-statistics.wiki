## Statistics gem documentation
Here you will find the documentation for each of the possible functions and classes needed to work with the gem.

### Notes:
* If you are using `BigDecimal`, keep in mind that this gem will coerce it to `Rational`, for speed and accuracy.

## Categories
### Distributions
  * [Bernoulli distribution](https://github.com/estebanz01/ruby-statistics/wiki/Bernoulli-Distribution)
  * [Beta distribution](https://github.com/estebanz01/ruby-statistics/wiki/Beta-Distribution)
  * [Binomial distribution](https://github.com/estebanz01/ruby-statistics/wiki/Binomial-Distribution)
  * [Chi-squared distribution](https://github.com/estebanz01/ruby-statistics/wiki/Chi-squared-Distribution)
  * [F distribution](https://github.com/estebanz01/ruby-statistics/wiki/F-Distribution)
  * [Geometric distribution](https://github.com/estebanz01/ruby-statistics/wiki/Geometric-Distribution)
  * [LogSeries distribution](https://github.com/estebanz01/ruby-statistics/wiki/LogSeries-Distribution)
  * [Negative Binomial distribution](https://github.com/estebanz01/ruby-statistics/wiki/Negative-Binomial-Distribution)
  * [Normal distribution](https://github.com/estebanz01/ruby-statistics/wiki/Normal-distribution)
  * [Standard Normal distribution](https://github.com/estebanz01/ruby-statistics/wiki/Normal-distribution#standard-normal-distribution)
  * [Inverse Standard Normal distribution](https://github.com/estebanz01/ruby-statistics/wiki/Inverse-Standard-Normal-Distribution) (Also known as quantile function for standard normal distribution).
  * [Poisson distribution](https://github.com/estebanz01/ruby-statistics/wiki/Poisson-distribution)
  * [T-Student distribution](https://github.com/estebanz01/ruby-statistics/wiki/T-student-distribution)
  * [Continuous Uniform distribution](https://github.com/estebanz01/ruby-statistics/wiki/Continuous-Uniform-distribution)
  * [Weibull distribution](https://github.com/estebanz01/ruby-statistics/wiki/Weibull-distribution)
  * [Empirical distribution function (ECDF)](https://github.com/estebanz01/ruby-statistics/wiki/Empirical-Distribution-(ECDF))
  * [Gamma distribution](https://github.com/estebanz01/ruby-statistics/wiki/Gamma-Distribution)

### Tables
  * [Chi Squared distribution table](https://github.com/estebanz01/ruby-statistics/wiki/Chi-Squared-Distribution-Table)


### Statistical tests
#### A note about p-values
~~It's important to keep in mind this *bug* [#13](https://github.com/estebanz01/ruby-statistics/issues/13) conditioned by the way ruby calculates the decimal values. I hope to find a solution to that.~~ (Fixed in version [2.0.1](https://github.com/estebanz01/ruby-statistics/releases/tag/2.0.1)).

  * [Student's T-test](https://github.com/estebanz01/ruby-statistics/wiki/Student's-T-test)
  * [One way ANOVA and F-Test](https://github.com/estebanz01/ruby-statistics/wiki/One-way-ANOVA-and-F-Test)
  * [Goodness of fit test (Chi squared Distribution)](https://github.com/estebanz01/ruby-statistics/wiki/Goodness-of-fit-Test-(Chi-squared-Distribution)).
  * [Wilcoxon Rank-Sum test (Also known as Mann-Whitney U test)](https://github.com/estebanz01/ruby-statistics/wiki/Mann-Whitney-U-test).
  * [Kolmogorov-Smirnov test (KS Test)](https://github.com/estebanz01/ruby-statistics/wiki/Kolmogorov-Smirnov-Test-(KS-Test)).

#### Utilities
  * [Spearman's Rank Coefficient](https://github.com/estebanz01/ruby-statistics/wiki/Spearman's-Rank-Coefficient).