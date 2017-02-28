## phase 0: markov chain

The first algorithm we'll attempt will be a simple Markov chain. Given a set of words, `W`, the probability of advancing to the next word is assumed to depend on the previous `n` words.

### training

The input text is examined and a histogram array, `H: W^n x W -> non-negative integers` is built. H is initialized to zero. Every time a transition from previous words `A in W^n` to next word `b in W` occurs, `H(A, b)` is incremented. A starter array, `S: W^n -> non-negative integers` is also created and initialised to zero. It is used to initialise the Markov chain. On every transition, as well as incrementing `H(A, b)`, `S(A)` is also incremented.

### mimicking

The first `n` random starting words `A` are chosen from `S` in proportion to the final count, `S(A)`. Then, the next word `b` is chosen randomly in proportion to `H(A, b)`.

## phase 1: deep convolutional generative adversarial network

We will adapt [Radford et al](https://arxiv.org/abs/1511.06434)'s work to natural language processing using [pre-existing ideas](http://www.wildml.com/2015/11/understanding-convolutional-neural-networks-for-nlp/) of how to use CNNs on natural language problems.

## phase 2: causal convolutional neural network

Very much like a classifying CNN except the output is not yes or no—the output is an object with the same dimensions as the input. A challenge goes in and a mimicking response goes out.