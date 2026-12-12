# Optimizer - a claude code skill and prompt for Reducing latency and Computer Operations.


Developed by Erez Yahalomi 


The `optimizer` makes changes only in the software code, **cut latency and computational operations** without changing the software features and frontend.                                                     For cloud dependent software it can save cloud costs. For AI software **it can save tokens**. 

It works with any language and any layer: kernel, CPU, GPU, algorithms, frontend, backend, APIs, databases, I/O, concurrency, OS,       Data centers and Machine learning inference.

## Requirements:

Claude code, the optimizer works with claude code, it is recommended to use one of the best version available to the user. Claude code required only during the optimization process. The optimized software doesn't use claude code. Unless it is a feature of the initial software version.
## Install and Excecute

Option 1: For use in any of your projects,

a. Put both files: 1. prompt.md 2. SKILL.md in a folder named `optimize,` inside your Claude Code skills folder: ~/.claude/skills/optimize/. The skill runs only when you call it. Claude never starts it on its own.

b. Set claude code environment to the folder contains the software you want to optimize. The  optimizer will optimize the files in this folder.  

C. To run it write in claude code desktop: `/optimize`

Option 2: For use in a single project.

a. Put the folder optimize, that contain the files 1. prompt.md 2. SKILL.md inside the folder that contains the software you want to optimize.

b. Set claude code environment to the folder contains the software you want to optimize. The optimizer will optimize the files in this folder.

C. To run it, write in claude code window: run the optimize folder

 

The entire folder – optimize, can be downloaded from this GitHub repository in it’s zip version, optimize.zip


##  How it works

1. **Setup.** 

- Claude code Optimizer checks which tools are installed. It asks before installing anything. Then it runs the tests (including test it built) once on the unchanged code. It asks you a short list of questions, **you can write there which parts of the software need to be optimized** for latency or number of operations and the optimizer make them high priority for optimization. If you leave a question blank, it uses a default. You can confirm the result in optimization_env.md before any code changes.

- It asked the user to choose if the code optimization will be built in git or not.  Choosing git will give one optimization per commit, so the user can review the changes in the code or undo each one on its own. If you don't allow git the optimized code will be in the folder. The baseline code is placed in a new folder next to it.

2. **Run.** 

  - **Baseline:** it measures the workloads that cover about 80% of the time. It runs the baseline twice to find the noise level.

  - **Tiers:** remove unnecessary work → cut I/O and round trips → remove blocking → reuse results and cache → low-level tuning → AI/LLM cost.

  - **Correctness check:** each change must pass the tests and an old-versus-new output comparison. The optimizer estimate trade off keeping the most significant modifications.

## Output

- `OPTIMIZATION_ENV.md`: tools, build and test commands, baseline results and your answers.

- `OPTIMIZATION_REPORT.md`: progress after each tier, before/after tables, trade-offs and rejected ideas.

- `PERFORMANCE_PLAYBOOK.md`:  A final before/after table: latency, operations, and tokens where they apply.  What to do when load or data grows, or other conditions change

## Safety

Use this optimizer only on a copy of your software, never on the original or on a live production system. Run claude code in an isolated environment.


פותח על ידי ארז-יהלומי
