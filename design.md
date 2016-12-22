The first algorithm we'll attempt will be a simple Markov chain. Given a set of words, `W`, the probability of advancing to the next word is assumed to depend on the previous `n` words.

## training

The input text is examined and a histogram array, `H in (W^n x W -> non-negative integers)` is built. Every time a transition from previous words `A in W^n` to next word `b in W` occurs, 