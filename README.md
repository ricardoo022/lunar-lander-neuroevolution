# LunarLander

Artificial Intelligence Fundamentals project using Neuroevolution for the LunarLander environment.

## Implemented Methods

### objective_function
- Evaluates the final observation of an episode and computes fitness.
- Penalizes distance from the landing zone, unsafe velocity, and unstable orientation.
- Adds a strong penalty for hard landings.
- Rewards soft leg contact and gives a bonus for successful landings.
- Applies an extra penalty for unnecessary movement after touchdown.

### parent_selection
- Uses tournament selection with 5 randomly sampled individuals.
- Returns a deep copy of the best individual in the tournament.

### crossover
- Combines two parent genotypes gene-by-gene.
- For each gene, randomly picks the value from parent 1 or parent 2.
- Produces a new child individual with fitness not yet evaluated.

### mutation
- Applies Gaussian mutation to genotype values.
- Adapts mutation probability and noise strength based on fitness.
- Uses stronger mutation for weak individuals and lighter mutation for stronger ones.
