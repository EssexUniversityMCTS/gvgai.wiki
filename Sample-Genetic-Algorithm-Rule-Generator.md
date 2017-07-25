This is a basic genetic algorithm based rule generator. The main idea is to begin with an initialized population of rulesets, perform fitness tests on them, then generate a new population using the strongest fitnesses.  Of particular note, this generator uses an FI2-population format, meaning that there are two populations: an infeasible population and a feasible population.

1. **Get First Population**: The generator begins by initializing a population of **Chromosomes**, a type which contains an interaction ruleset, a termination ruleset, and a fitness. The first population is made of a hybrid of 40% randomly generated rulesets, 40% constructively generated rulesets, and 20% constructively generated rulesets that underwent several rounds of random mutation.

2. 