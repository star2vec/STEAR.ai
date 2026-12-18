<div align="center">
  
# RECURSIVE SELF-IMPROVEMENT

</div>

<div align="center">
  <img width="32%" alt="1" src="https://github.com/user-attachments/assets/752bcd45-512d-4442-aa15-e05606e19d32" />
  <img width="32%" alt="2" src="https://github.com/user-attachments/assets/176dfb1f-7d24-4beb-97ff-e47d627b39f0" />
  <img width="32%" alt="3" src="https://github.com/user-attachments/assets/4f96949a-4e9c-4f47-81e4-5041cdd8b502" />
</div>

## Resources

* [Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation](https://arxiv.org/abs/2310.02304)

The Self-Taught Optimizer (STOP) aims to improve the scaffolding of a model by running a basic seed improver (keep the best out of a few sampled candidate solutions) on its own code, scoring each version by how well it solves an unrelated task (learning parity with noise); GPT-4 mostly rediscovered known search algorithms like beam search or simulated annealing (which accepts worse solutions early on to explore more), and the improved improver also did better on other tasks, but the gains were uneven, and the generated code sometimes turned off its own sandbox; additionally, weaker models like GPT-3.5 mostly failed or broke the code.

<div align="center">
<img width="50%" alt="stop_self_improvement_loop" src="https://github.com/user-attachments/assets/363081bd-e748-41f0-8e0e-c7f771889ba4" />
</div>


## Gallery
