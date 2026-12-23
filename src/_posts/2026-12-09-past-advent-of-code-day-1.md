---
title: AoC Day 1 in Ruby
subtitle: solving all past years of Advent of Code
description: Join me as I solve all past years of Advent of Code in Ruby, taking one day across the years at a time, noting surprises and lessons learned along the way.
---

- [Shortest solution](#shortest-solution)
- [Most elegant solution](#most-elegant-solution)
- [Hackiest solution](#hackiest-solution)
- [Most Ruby solution](#most-ruby-solution)
- [Longest solution](#longest-solution)

Confession: I'm afraid to do Advent of Code in December. I know I'd give up after a few days, so why put myself under that pressure to get as far as I can? Much better to leisurely solve past years' puzzles.

Which is what I'm now setting out to do. Rather than working through one year at a time, I'll solve each *day* from across all years together, starting with all of the "Day 1's." This *looks* ambitious and original, but is in fact a cleverly-concocted ruse designed to alleviate my aforementioned fear: if I do quit after Day 5, for instance, I will nonetheless have solved 60 puzzles and earned a whopping 120 stars. Pretty good for a quitter.

But my hope is that I'll gain enough momentum that by then my quitting instinct will have turned to steely resolve, and after the literal years that it'll take me to finish all the puzzles, I'll have become a god of coding challenges.

Even gods (or demigods, at any rate) start with baby steps, though, and the Day 1 puzzles are fairly straightforward input processing: usually, finding certain characters and either counting their occurrences, or doing arithmetic on them, or comparing them.

In each post in this series, I'll merely point out a few interesting problems or solutions. I imagine at some point I'll start dedicating entire posts to individual puzzles as they become more difficult, but for now it'll be one post per set of days.

## Shortest solution

2018 Day 1 Part 1:

```ruby
File.new("input.txt").map(&:to_i).sum
```

Or as a command:

```shell
cat input.txt | ruby -e 'puts STDIN.map(&:to_i).sum'
```

## Most elegant solution

2021 Day 1 Part 2:

```ruby
File.new("input.txt")
  .map(&:to_i)
  .each_cons(4).count { |a, *, b| b > a }
```

([Enumerable#each_cons](https://docs.ruby-lang.org/en/master/Enumerable.html#method-i-each_cons) is one of those handy collections methods that makes Ruby so convenient.)

This solution avoids summing the middle elements of the two sliding windows, because they cancel out:

```
199  A
200  A B <-- A and B cancel out
208  A B <-- A and B cancel out
210    B
```

My original solution took the longer approach that sums the middle elements too:

```ruby
File.new("input.txt")
  .map(&:to_i)
  .each_cons(3)
  .map(&:sum)
  .each_cons(2)
  .count { _2 > _1 }
```

## Hackiest solution

In 2017 Day 1 Part 1, instead of a circular linked list, you can append an array's first character to itself:

```ruby
captcha = File.read("input.txt").chomp.chars.map(&:to_i)
captcha << captcha.first # simulates a circular list

captcha
  .chunk_while { _1 == _2 }
  .map { it.drop(1) }
  .flatten
  .sum
```

## Most Ruby solution

2024 Day 1 Part 1:

```ruby
File.new("input.txt")
  .map { it.split.map(&:to_i) }
  .transpose
  .map(&:sort)
  .transpose
  .map { (_1 - _2).abs }
  .sum
```

[Array#transpose](https://docs.ruby-lang.org/en/master/Array.html#method-i-transpose) is another one of Ruby's collections methods that I absolutely love.

## Longest solution

[My 2016 Day 1](https://codeberg.org/fpsvogel/advent-of-code-ruby/src/branch/main/src/2016/01.rb) is 71 lines long. (And it's not just because of my `Vector` class: that solution was the longest even in [an earlier version](https://codeberg.org/fpsvogel/advent-of-code-ruby/src/commit/b704fc129327a22da1d02b73da5fd597cb1760b0/src/2016/01.rb) where I got a `Vector` implementation from a gem.)
