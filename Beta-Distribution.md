# Beta Distribution

## Instance methods
### Beta function
It calculates the beta function for any particular `x` and `y` values. If not specified, it will use the `alpha` and `beta` used during instantiation.
```ruby
irb(main):005:0> alpha = rand(-5..5)
=> 3
irb(main):006:0> beta = rand(-5..5)
=> 4
irb(main):007:0> beta_distribution = Statistics::Distribution::Beta.new(alpha, beta)
=> #<Statistics::Distribution::Beta:0x007f9db422bfb0 @alpha=3, @beta=4>
irb(main):008:0> beta_distribution.beta_function
=> 0.016666666666666666
irb(main):009:0> beta_distribution.beta_function(rand(1..3), rand(1..3))
=> 1
```