Welcome to the rl-portfolio wiki!

# Installation
_Include some stuff here about installing the gym and adding agent paths to a Jupyter Notebook_

# Project Contents
The project can be broken into two components: 
1. OpenAI gym environments 
2. Reinforcement Learning Agents

## Environments
The following environments are included:

### Simulated-v0
This environment generates a simulated marketplace of N assets with constant moments. As such the optimal action is to hold the Markowitz portfolio using Merton leverage.

### Simulated-v1
This environment generates a simulated market which includes both N assets (again with constant moments) as well as M economic factors, which the agent may use to improve its portfolio beyond the mean variance portfolio.

### Historical-v0
This environment facilitates training the agents using historical market data of N assets and M economic factors, as well as validating their performance out of sample.

Full documentation of each environment may be found on its page.

## Agents
The project also includes both Q Learning and Policy Gradient agents designed to solve the problem of portfolio management