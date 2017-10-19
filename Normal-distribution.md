## Instance methods
### Cumulative function
It returns the probability `P(x <= X)` for an specified X.

```ruby
[64] pry(main)> Distribution::Normal.new(3, 4)
=> #<Statistics::Distribution::Normal:0x0000000001b774c8 @mean=3.0, @standard_deviation=4.0, @variance=16.0>
[65] pry(main)> Distribution::Normal.new(3, 4).cumulative_function(9)
=> 0.9331927987311419
```

### Probability density function
It returns the density for the specified value.
```ruby
[44] pry(main)> normal_dist = Distribution::Normal.new(0, 0.447)
=> #<Statistics::Distribution::Normal:0x007fdfcbe9ff40 @mean=0.0, @standard_deviation=0.447, @variance=0.19980900000000001>
[45] pry(main)> result = (-5..5).map do |number|
[45] pry(main)*   normal_dist.density_function(number)
[45] pry(main)* end  
=> [6.042973541185679e-28,
 3.649365471962887e-18,
 1.477868786619915e-10,
 4.013342708303908e-05,
 0.07308503658363669,
 0.8924883230457107,
 0.07308503658363669,
 4.013342708303908e-05,
 1.477868786619915e-10,
 3.649365471962887e-18,
 6.042973541185679e-28]
```

### Variance
It returns the expected variance for the normal distribution. It is the standard deviation to the second power.
```ruby
[56] pry(main)> normal_dist.variance
=> 0.19980900000000001
```

### Mode
It is an alias method to the mean accessor.
```ruby
[57] pry(main)> normal_dist.mode
=> 0.0
```

# Standard Normal Distribution
This distribution is a normal distribution with `mean = 0` and `standard_deviation = 1`. It is defined as a class that inherits from Normal distribution. It contains the same methods as the Normal distribution. The Probability Density function is an override method with the generalization of the normal PDF.