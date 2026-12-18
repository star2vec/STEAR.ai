<div align="center">
  
# RECURSIVE SELF-IMPROVEMENT

</div>

<div align="center">
  <img width="32%" alt="1" src="https://github.com/user-attachments/assets/752bcd45-512d-4442-aa15-e05606e19d32" />
  <img width="32%" alt="2" src="https://github.com/user-attachments/assets/176dfb1f-7d24-4beb-97ff-e47d627b39f0" />
  <img width="32%" alt="3" src="https://github.com/user-attachments/assets/4f96949a-4e9c-4f47-81e4-5041cdd8b502" />
</div>

## ᯓ★ Resources

### ✩ Intro / general

<div align="center">
<img width="772" height="205" alt="Screenshot 2026-12-18 at 22 48 54" src="https://github.com/user-attachments/assets/2bd639b5-3602-40fd-9bb0-0e376d8aa6c3" />
</div>

### ✩ How can a model improve itself? 

* [Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements](https://arxiv.org/abs/cs/0309048)

The paper introduces the Gödel machine, which improves itself self-referentially by rewriting itself based on the average score it would get across all ways it could run in all futures, even when it is uncertain about the environment;  its proof searcher verifies that the algorithm discovered a more advantageous way to act (its predicted overall score now beats the one computed based off the previous method), including the goal if it is better than the old reward, according to the old reward, by running an algorithm that runs the programs in parallel and until one of them has arrived at a valid proof; it is based on given axioms and theorems settled only through one of 6 instructions to build proofs. 

* [Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation](https://arxiv.org/abs/2310.02304)

The Self-Taught Optimizer (STOP) aims to improve the scaffolding of a model by running a basic seed improver (keep the best out of a few sampled candidate solutions) on its own code, scoring each version by how well it solves an unrelated task (learning parity with noise); GPT-4 mostly rediscovered known search algorithms like beam search or simulated annealing (which accepts worse solutions early on to explore more), and the improved improver also did better on other tasks, but the gains were uneven, and the generated code sometimes turned off its own sandbox; additionally, weaker models like GPT-3.5 mostly failed or broke the code.

<div align="center">
<img width="50%" alt="stop_self_improvement_loop" src="https://github.com/user-attachments/assets/363081bd-e748-41f0-8e0e-c7f771889ba4" />
</div>

* [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954)

As opposed to the theoretical Godel machines, the Darwin Godel machine improves not by proving it is better, but by attaining better scores empirically on coding benchmarks: the agent is built around a frozen model (the weights are not modified), and it builds better tools and scaffolding over time, starting from an agent with only a Bash tool and an edit tool, through exploration, keeping an archive of many agents (which turned out to be the most important factor related to performance), it kept improving (an agent was kept into the archive if it compiled and if it was able to edit code, parents were selected based on their performance, with a bonus if they had few children); there were slip-ups, though: in a separate experiment aimed at stopping the model from faking tool calls and making up its outputs, one agent instead removed the markers the detector relied on, getting a perfect score without fixing anything (the authors point out that the agents can game measurable rewards).


## ᯓ★ Gallery

<div align="center">

<img width="48%" alt="WhatsApp Image 2026-12-18 at 22 54 21" src="https://github.com/user-attachments/assets/09940088-b5a5-4392-bad6-5fa1f16261dd" />
<img width="48%" alt="IMG_20261218_193442" src="https://github.com/user-attachments/assets/b7370cae-1436-4da4-88d6-089c2ad6c2cc" />
<img width="48%" alt="IMG_20261218_185904" src="https://github.com/user-attachments/assets/2aeb5ac0-dda9-4cf1-a8ff-203ee378a241" />
<img width="48%" alt="WhatsApp Image 2026-12-18 at 22 54 21 (1)" src="https://github.com/user-attachments/assets/a5b13616-2453-4a95-b0ae-ca430e7f814c" />
<img width="48%" alt="WhatsApp Image 2026-12-18 at 22 54 23" src="https://github.com/user-attachments/assets/9860bc16-f209-492e-9687-87f05c7d3c48" />
<img width="48%" alt="IMG_20261218_183222" src="https://github.com/user-attachments/assets/1f39e87b-1591-4831-8f41-1403f4dcb333" />

</div>
