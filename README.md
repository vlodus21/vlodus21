# Hi, I’m Vlodus

I like puzzles where a better solution can be measured in a single instruction.

### What I’m working on

I’m exploring how to generate short arithmetic programs for a calculator with limited memory. My Python tools build candidate programs, replay every instruction and count the steps needed to reach all the target numbers.

### A small example

Starting with **2** and **3**, how many operations does it take to produce **5, 10, 15, 25 and 50**?

```python
a = 2 + 3    # 5
b = a * 2    # 10
c = a * 3    # 15
d = b + c    # 25
e = d * 2    # 50
```

Five steps is optimal here. Each operation creates just one number, and all five targets are missing at the start.

The cases I find most interesting are the ones where spending an extra step on an intermediate value saves several steps later.
