The first algorithm we'll attempt will be a simple Markov chain. Given a set of words, `W`, the probability of advancing to the next word is assumed to depend on the previous `n` words.

### training

The input text is examined and a histogram array, `H: W^n x W -> non-negative integers` is built. H is initialized to zero. Every time a transition from previous words `A in W^n` to next word `b in W` occurs, `H(A, b)` is incremented. A starter array, `S: W^n -> non-negative integers` is also created and initialised to zero. It is used to initialise the Markov chain. On every transition, as well as incrementing `H(A, b)`, `S(A)` is also incremented.

### mimicking

The first `n` random starting words `A` are chosen from `S` in proportion to the final count, `S(A)`. Then, the next word `b` is chosen randomly in proportion to `H(A, b)`.