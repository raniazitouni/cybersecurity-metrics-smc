# Cybersecurity metrics with a stochastic model (SMC)

A Python implementation of the SMC model (Stochastic Model for Cybersecurity), which uses Markov chains and attack graphs to estimate how likely each part of a system is to fail because of an attack.

It is applied to the cloud computing example of the [reference paper](#reference): 9 components and 14 threats.

![Attack graph](docs/attack_graph.png)

Project for the FAS module (queueing and simulation), 4th year at ESI Algiers (2CS SIQ1), 2025-2026.

**Team:** Sarah Hasnaoui, Rania Zitouni

## The model

```
MFS = IM x PT
```

- **PT**: probability of each threat, per hour
- **IM**: probability that a component fails if a threat happens
- **MFS** (Mean Failure Security): probability that each component fails, per hour

PT and IM come from the paper.

## What the notebook does

The notebook is in French.

1. Enters the data of the paper
2. Computes MFS and compares it with the paper
3. Ranks the components and the threats by risk
4. Simulates one year, hour by hour (Monte Carlo), with repairs that take 4 hours on average
5. Draws the attack graph, with an architecture we chose
6. Computes the long-term availability of each component with a 2-state Markov chain
7. Compares three protection scenarios
8. Compares the ranking with published incident reports

## Results

| Component | Failure probability per hour | Long-term availability |
|-----------|------------------------------|------------------------|
| Storage server | 1.2213e-3 | 99.51% |
| Router / firewall | 1.0356e-3 | 99.59% |
| Application server | 7.6403e-4 | 99.70% |
| Proxy server | 6.4021e-4 | 99.75% |
| Database server | 6.1587e-4 | 99.75% |
| Backup server | 5.8926e-4 | 99.76% |
| Web server | 5.4035e-4 | 99.78% |
| Load balancer | 5.2768e-4 | 99.79% |
| Browser | 2.2672e-4 | 99.91% |

The 9 failure probabilities match the paper. For the "no failure" case we get 96.92% and the paper gives 97.11%.

![Effect of the protection scenarios](docs/countermeasures.png)

### Comparison with real incidents

The model and our reference ranking have the same 3 components at the top (in a different order), and 4 of the top 5 in common. The rank correlation (Spearman) is 0.90.

This is only an indication. The reports do not give a frequency for each component, so we estimated the reference values ourselves from IBM X-Force 2022, CSA 2022, Verizon DBIR 2023 and CrowdStrike 2023, and the result depends on these estimates.

## Run it

```bash
git clone https://github.com/sxrx99/cybersecurity-metrics-smc.git
cd cybersecurity-metrics-smc
pip install -r requirements.txt
jupyter notebook notebook_SMC.ipynb
```

## Reference

A. Ben Aissa, I. Abdalla, L. F. Hussein, A. Elhadad, *A Novel Stochastic Model For Cybersecurity Metric Inspired By Markov Chain Model And Attack Graphs*, International Journal of Scientific & Technology Research, vol. 9, issue 03, March 2020. The PDF is in `Reference paper/`.
