# Student's T test
### Basic One/Two sample test.
It Performs a T-Test for one or two samples. It can be one-tailored or two-tailored test.
* For one-tailored test, specify `:one_tail` as second parameter.
* For two-tailored test, specify `:two_tail` as second parameter.

In the following example, the test suggest to accept the null hypothesis and reject the alternative one.

```ruby
# One sample test.
[138] pry(main)> StatisticalTest::TTest.perform(alpha = 0.05, tail = :two_tail, comparison_mean = 3, group_to_compare = [1, 2, 3])
=> {:probability=>0.062013531328789395, :p_value=>1.8759729373424212, :alpha=>0.05, :null=>true, :alternative=>false, :confidence_level=>0.95}
```

In the following example, the test suggest to accept the null hypothesis and reject the alternative one.

```ruby
# Two samples test
[139] pry(main)> StatisticalTest::TTest.perform(alpha = 0.05, tail = :one_tail, group_one = [1, 2, 3], group_two = [4, 5, 6])
=> {:probability=>0.005411275231304116, :p_value=>0.9945887247686959, :alpha=>0.05, :null=>true, :alternative=>false, :confidence_level=>0.95}
```