# Using Porolog In a simple batch file

As usual, you need to require the gem
```ruby
require 'porolog'
```
Since this is a simple batch file, there is no harm in including Porolog
```ruby
include Porolog
```
Now you can use and define Porolog methods globally.

All the builtin predicates are available and can be declared using `builtin` to create a global method to access the builtin predicate.  See [available builtin predicates in v1.0.0](./Builtin-Predicates).
```ruby
builtin :member
```
