# Lunar Lander Neuroevolution

An evolutionary controller for the continuous-action
[Gymnasium LunarLander](https://gymnasium.farama.org/environments/box2d/lunar_lander/)
environment. The project evolves the weights of a small neural network with a
genetic algorithm instead of using gradient-based reinforcement learning.

The goal is to learn how to steer a lander onto the pad while controlling
horizontal position, velocity, angle, angular velocity, and leg contact. The
default environment includes wind and turbulence, making the controller work
against a changing disturbance rather than only gravity.

## How It Works

The controller is a fully connected network with shape `(8, 12, 2)`:

- 8 inputs: the LunarLander observation
- 12 hidden neurons with `tanh` activation
- 2 continuous outputs used as the main and lateral engine controls

Each individual in the population is a flat list of network weights. The
genetic algorithm performs:

- Tournament parent selection with tournaments of 5 individuals
- Gene-by-gene uniform crossover
- Fitness-dependent Gaussian mutation
- Fitness-based survival selection with one elite individual
- Parallel episode evaluation using multiprocessing

Fitness is calculated from the final observation. It rewards proximity to the
landing pad, low velocity, stable orientation, and leg contact; hard landings
receive a strong penalty and successful landings receive a bonus. Gymnasium's
environment reward is not used directly by the optimizer.

## Requirements

Use Python 3. The environment dependencies are:

- `numpy`
- `gymnasium[box2d]`
- `pygame`
- `swig`

Example setup:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install numpy "gymnasium[box2d]" pygame swig
```

## Usage

Run the script from the repository root.

### Train

Mode `0` trains the controller. Training runs five fixed random seeds and
writes the best individual from each generation to `log0.txt` through
`log4.txt`.

```bash
python3 NE-LunarLander-alunos.py 0
```

The default configuration uses a population of 100 individuals for 100
generations, with network shape `(8, 12, 2)` and wind enabled.

### Evaluate

Mode `1` loads the final individual from a saved log and evaluates it over
1,000 episodes:

```bash
python3 NE-LunarLander-alunos.py 1 path/to/log4.txt
```

If no path is supplied, the script uses its built-in fallback log path. The
script prints the average fitness and success rate. Mode `2` is labelled as
visual playback in the source, but currently also uses `render_mode = None`.

## Repository Structure

| Path | Description |
| --- | --- |
| `NE-LunarLander-alunos.py` | Training, evaluation, neural network, and genetic algorithm implementation |
| `LunarLander_Report.pdf` | Project report |
| `analise_experimentos.md` | Experiment comparison and analysis |
| `analise_success_rate.md` | Success-rate analysis |
| `success_rate_results.csv` | Recorded experiment results |
| `success_rate_wind_best_meta1.csv` | Wind-condition success-rate results |
| `LICENSE` | MIT license |

Generated logs, experiment directories, virtual environments, and Python
caches are intentionally excluded from version control. This keeps the public
repository focused on the implementation and documented results.

## Reproducibility Notes

Training is stochastic despite the five configured top-level seeds because
episode evaluation uses multiprocessing and environment randomness. Results
can therefore vary between machines and runs. The current implementation also
depends on the installed Gymnasium and Box2D versions.

## License

This project is released under the [MIT License](LICENSE).
