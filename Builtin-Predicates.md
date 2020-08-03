# Porolog Builtin Predicates

* [write(*args)](#writeargs)
* [writenl(*args)](#writenlargs)
* [nl(goal, block)](#nlgoal-block)
* [is(variable, *args, &is_block)](#isvariable-args-is_block)
* [var(variable)](#varvariable)
* [nonvar(variable)](#nonvarvariable)
* [atom(variable)](#atomvariable)
* [atomic(variable)](#atomicvariable)
* [integer(variable)](#integervariable)
* [eq(x, y)](#eqx-y)
* [is_eq(x, y)](#is_eqx-y)
* [ruby(*args, &ruby_block)](#rubyargs-ruby_block)
* [noteq(x, y)](#noteqx-y)
* [is_noteq(variable, all_values, *exclusions)](#is_noteqvariable-all_values-exclusions)
* [less(x, y)](#lessx-y)
* [gtr(x, y)](#gtrx-y)
* [lesseq(x, y)](#lesseqx-y)
* [gtreq(x, y)](#gtreqx-y)
* [length(list, length)](#lengthlist-length)
* [between(variable, lower, upper)](#betweenvariable-lower-upper)
* [member(element, list, limit = 100)](#memberelement-list-limit--100)
* [append(front, back, front_back)](#appendfront-back-front_back)
* [permutation(list1, list2)](#permutationlist1-list2)
* [reverse(list1, list2)](#reverselist1-list2)

## write(*args)

Outputs all arguments with two conversions:
* Symbols are replaced by their instantiated value or their name if uninstantiated, and
* Arrays are output using `inspect`

Calls `$stdout.print`.

## writenl(*args)

Functions like `write` except a new line is added.

Calls `$stdout.puts`.

## nl(goal, block)

Outputs a new line.

Calls `$stdout.puts`.

## is(variable, *args, &is_block)

Instantiates, if possible, the variable to the result of the provided block.  The block is passed the values of the arguments.
For example, if you want to instantiate `Y` to the value of `X` plus one
```ruby
  is(:Y, :X) {|x| x + 1 }
```
If `X` is instantiated, then `x` will be its value.
If `X` is uninstantiated, then `x + 1` will raise an exception.  To guard against this, you can either ensure `X` is instantiated
by logic or check it is instantiated in Ruby code in the block.
In logic, you could simply use:
```ruby
  nonvar(:X),
  is(:Y, :X) {|x| x + 1 }
```
In Ruby, you can test if it is a variable
```ruby
  is(:Y, :X) {|x| x.type != :variable && x + 1 }
```
and when the result of the block is `nil` or `false`, the `is` goal will fail, triggering backtracking.

If `Y` is uninstantiated, then it is instantiated with the result of the block, unless it is `nil` or `false`, and the goal succeeds.
If `Y` is already instantiated, then the `is` goal only succeeds if `Y` can be unified with the result of the block.

## var(variable)

Succeeds if the argument is an uninstantiated variable; otherwise it fails.

## nonvar(variable)

Succeeds if the argument is not an uninstantiated variable; otherwise it fails.

## atom(variable)

Succeeds if the argument is a String; otherwise it fails.

## atomic(variable)

Succeeds if the argument is not an uninstantiated variable and not an Array; otherwise it fails.

## integer(variable)

Succeeds if the argument is an Integer; otherwise it fails.

## eq(x, y)
## is_eq(x, y)
## ruby(*args, &ruby_block)
## noteq(x, y)
## is_noteq(variable, all_values, *exclusions)
## less(x, y)
## gtr(x, y)
## lesseq(x, y)
## gtreq(x, y)
## length(list, length)
## between(variable, lower, upper)
## member(element, list, limit = 100)
## append(front, back, front_back)
## permutation(list1, list2)
## reverse(list1, list2)