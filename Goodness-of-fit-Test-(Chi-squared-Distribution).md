# Goodness of fit test
Implementation of the [Goodness of fit test](https://onlinecourses.science.psu.edu/stat504/node/60), that allow us to know _how well an observed sample fits an assumed model_. Commonly used to verify if a sample belongs to known distribution.

## Class methods

### Chi statistic
This method calculates the chi statistic for two specified samples. If the expected sample is a *number*, we asumme that all expected observations has the same probability to occur, hence we expect to see the same number of expected observations per each observed value.

It returns an array that contains the chi statistic and the degrees of freedom. In that order.

```ruby
# Random 'expected' numbers generated from standard normal distribution
pry(main)> expected_normal = [-0.5930114838676365, -0.4025881836528459, 1.6904562762442767, -0.6065665009474706, 2.1571589049493243]
# Random 'observed' numbers generated assuming an uniform distribution
pry(main)> observed_uniform = []
pry(main)> 5.times { observed_uniform << rand }
pry(main)> observed_uniform
=> [0.15229982549525445, 0.6174969765358469, 0.06408067766929659, 0.322094424510352, 0.9464338757655935]
# Chi statistic, where first value is the statistic and the second one is the degrees of freedom
pry(main)> StatisticalTest::ChiSquaredTest.chi_statistic(expected_normal, observed_uniform)
=> [-2.6989725859767617, 4] # [chi statistic, degrees of freedom]
```

## goodness of fit test
This method receives three parameters: The alpha value, the expected sample and the observed values. It returns a hash with the following keys:
* `probability`: it calculates the probability of the chi statistic, using the Chi squared [CDF](https://github.com/estebanz01/ruby-statistics/wiki/Chi-squared-Distribution#cumulative-function).
* `p_value`: It returns the p value, calculated as `1 - probability`.
* `alpha`: the specified alpha value.
* `null`: Either `true` or `false`. If true, it means that the null hypothesis *should not* be rejected.
* `alternative`: Either `true` or `false`. If true, it means that the null hypothesis *can* be rejected.
* `confidence_level`: Defined as `1 - alpha`.

Keep in mind that the `null` and `alternative` keys *cannot* be `true` at the same time.

```ruby
# Goodness of fit with alpha 0.05
pry(main)> StatisticalTest::ChiSquaredTest.goodness_of_fit(alpha = 0.05, expected_normal, observed_uniform)
=> {:probability=>-0.00023404003324054988, :p_value=>1.0002340400332406, :alpha=>0.05, :null=>true, :alternative=>false, :confidence_level=>0.95}
# Goodness of fit with alpha 0.01
pry(main)> StatisticalTest::ChiSquaredTest.goodness_of_fit(alpha = 0.01, expected_normal, observed_uniform)
=> {:probability=>-0.00023404003324054988, :p_value=>1.0002340400332406, :alpha=>0.01, :null=>true, :alternative=>false, :confidence_level=>0.99}
```