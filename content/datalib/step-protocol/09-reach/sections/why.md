Chapter 1's pipeline runs each program with everything the person who started the runner can reach. Two situations call for less, or for exactly one thing more:

1. **`activity/weekly` only reads a file.** It reads `commits.tsv` and writes `weekly.tsv`. Nothing it does needs the network, and a library it imports should not be able to send anything either.
2. **A new step calls an HTTP API that needs a token.** The token should stay out of `config.toml`, which is a plain text file inside the library.

This chapter covers both:

- the `network` key, which holds a step off the network;
- the rules that decide which environment variables reach a step, and how to hand it one more.
