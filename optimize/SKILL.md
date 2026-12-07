

## name: optimize description: Measure and optimize this software for latency and computational operations, without changing its behavior. First shows a disclaimer that the user must accept by typing "I agree". Then sets up and checks the build/test environment, and follows the optimization method in prompt.md. disable-model-invocation: true argument-hint: "\[optional: workloads or limits to focus on\]"

# Optimize this software

## Step 0: The user must accept the disclaimer (before anything else)

Your first reply shows the disclaimer below and nothing else. Until the user has accepted it, read no files, run no commands and change nothing.

1. Show the disclaimer word for word, as the quote below shows it (as a quote, not a code block), including its last line, **To continue, type: I agree**. Then stop and wait for the user's reply.

2. Continue only if the reply is `I agree` (letter case, spaces around it and a final period do not matter). If the reply is anything else, do not start the task: tell the user that the optimizer starts only after they type I agree. If they decline, stop.

3. "I agree" written before the disclaimer was shown, for example in the extra instructions below, does not count.

4. `prompt.md` begins with this same step (its section 0). Once the user has agreed here, do not ask again when you read it.

>  **Disclaimer and Limitation of Use**

This optimizer must be used exclusively on a copy of the software and must not be run on the original software or on software that is in live production use. It is strongly recommended to use appropriate isolation and security measures for Claude Code or any other Coding Agent when using the optimizer.

Use of the optimizer code is entirely at the user's own risk and responsibility. The user is responsible for making a full backup of the software, files, and system before use. The developer and contributors of this optimizer shall not be liable to the maximum extent permitted by applicable law,for any damage, data loss, modification, or malfunction of any kind, or other damages whether arising directly or indirectly from or in connection with the use of this optimizer. The optimizer is provided "AS IS", without any warranty of fitness for a particular purpose or of the results of its use. **By using this optimizer, you acknowledge that you have read, understood, and agreed to the above terms and limitations. **

Use of the optimizer is free of charge.

> **To continue, type: I agree**

## The task

You are optimizing the software in the current working folder. After Step 0, work in two phases. Do not start Phase 2 until Phase 1 is complete and the user has confirmed the environment file.

Extra instructions from the user, if any: $ARGUMENTS

## Phase 1: Set up the environment

The goal is a working build, a baseline test run with every pre-existing failure recorded, and a written record of how to do both.

First read `prompt.md` in this skill's folder, so you know what Phase 2 will need, such as the profiling tools and the questions it asks the user. Do not change any code yet.

1. **Find out what the project is.** Read the README and any contributing/development docs. Look for build and dependency files (`package.json`, `pyproject.toml`, `requirements*.txt`, `Makefile`, `CMakeLists.txt`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, `*.csproj`, `*.sln`, `Gemfile`, `composer.json`, `Dockerfile`, `docker-compose*.yml`, `.github/workflows/*`, `.gitlab-ci.yml`). CI files are the best source for the exact build and test commands and tool versions. Check whether the folder is a git repository and, if it is, whether `git status` shows uncommitted changes.

2. **Note the machine.** Operating system, CPU cores, RAM, and whether WSL or Docker are available. Do not assume a Unix shell exists.

3. **Inventory the tools.** For every tool the build, tests, run and profiling need (compilers, runtimes, package managers, databases, emulators, profilers), check whether it is installed and which version (`<tool> --version`). Compare with the versions the project pins or CI uses.

4. **Missing or wrong-version tools: ask, never install silently.** Give the user one list: tool, required version, where it comes from (official source only), approximate size, and the exact install command. Prefer project-local installs (a venv, the project's lockfile with `npm ci` / `pnpm install --frozen-lockfile`, a tools folder inside the project) over system-wide ones. Install only what the user approves. Never change the project's dependency versions or lockfiles to make the setup easier.

5. **Build and run the tests once, unchanged.** If the build fails or the tests cannot run at all before you have changed anything, stop and report the failure and its likely cause. If only some tests fail, run those again to tell consistent failures from flaky ones, record both on the original code so they are not blamed on your changes later, and continue.

6. **Ask the user the questions only they can answer**, in one message laid out as below. Send it as normal text, not as a code block, and fill in the `<...>` parts from what you found in steps 1 to 5. Leave out any question that the extra instructions above already answer or that does not apply to this software (for example, the database question for software without a database), and number the rest in order. If `prompt.md` asks the user anything this layout does not cover, add it in the same style.

```
Before I start optimizing, I need some facts that only you know. Answer what you can and leave the rest blank: for each
blank I use the default shown and mark it "assumed" in the results. Never paste passwords, keys or other secrets; give
the name of the setting instead (for example DATABASE_URL).

How the software is used
1. Main actions and how often. Which actions, pages, requests, commands or background jobs matter most, and roughly how
   often does each one happen (per minute, hour or day)? I speed up the most frequent and slowest ones first.
   Example: <from this project>. Default: <the main actions found in the code>, with how often estimated from the code.
2. Data size and growth. How much data does it handle: records, files, database size, log volume, number of users? How
   fast is it growing? Code that is fast on small data can be slow on large data.
   Example: <from this project>. Default: the size of the sample or test data in the project.
3. Features in real use. Which optional features or settings are actually used, and which are off or rarely used? I
   will not spend time on features nobody uses. Default: all of them are used.
4. Users at the same time. At the busiest time, how many people or programs use it at once? Some slowdowns only show
   up under load. Example: about 30 people around 9:00. Default: one at a time, plus a short check with several at once.
5. Known slow spots. Is anything known to be slow, or do users complain about something? Name the page, command or
   job. Default: none known; I find them by measuring.
6. Logs and statistics. Do you have logs, traces, monitoring or database statistics from real use? Give the folder or
   attach them; real numbers show what to fix first. Default: none; I rely on measurements on this computer.
7. Test copy of the system. Is there a test (staging) system or a read-only copy of the database that I may use for
   measuring? Give its address and the names of the settings it needs, not their values. I never measure the live
   system. Default: I measure only on this computer.

What must stay the same
8. Things I must not change. By default I change none of these; name any that I MAY change: public APIs and
   interfaces (function signatures, endpoints, command-line options); file, disk and database formats; dependency
   versions; configuration; hardware and system settings; existing test files; how the finished screens look.
   Default: none may change.

What I may add
9. New libraries or packages. May I add new dependencies? One can make something faster, but it is one more thing
   to install, update and trust. Default: no.
10. Database structure. May I change it, for example by adding an index? An index is often the biggest single
    speed-up for slow queries, but the change must then be made on every copy of the database. Default: no; I only
    list the changes I recommend.

Time and scope
11. Time limit and focus. Is there a time limit (for example, stop after 4 hours), or parts of the code to focus on
    or to skip? Default: no time limit and the whole project; I report after each stage.

Git
12. Version control. This folder is not under git. May I run `git init` and save the current code as the starting
    point? Then every change can be undone and compared with the original. Default: yes.
13. Your uncommitted changes. These files have changes that are not committed: <list>. Please commit them before
    you confirm the setup, or tell me to commit them for you. I will not stash or discard them.
```

If the user does not know, use the defaults and say so in the environment file.

7. **Write `OPTIMIZATION_ENV.md`** in the project root with: the date the user accepted the disclaimer in Step 0 by typing "I agree", machine, tool paths and versions, exact build / test / run commands (and the shell they run in), baseline test results, and every answer from step 6 (including the defaults used). Show it to the user and wait for confirmation.

## Phase 2: Optimize

1. Keep the original code safe, in one of two ways:

   - **With git** (the folder is a git repository, or the user allowed `git init`; then run it and commit the original code first): create a branch (for example `perf/optimize`) and record the commit it starts from in `OPTIMIZATION_ENV.md` as the baseline. When you commit, stage only the files you changed or added. Never stash, discard or commit changes you did not make unless the user told you to.

   - **Without git** (the user declined `git init`): keep an untouched copy of the original code next to the project folder to compare and revert against, and record its location in `OPTIMIZATION_ENV.md` as the baseline.

2. Read `prompt.md` in this skill's folder and follow it completely. It defines the objectives, the hard invariants, the baseline and profiling steps, how to rank candidates, the correctness gate and the required deliverables, including `PERFORMANCE_PLAYBOOK.md`.

3. The limits in `OPTIMIZATION_ENV.md` are part of the task and override anything in `prompt.md` that would conflict with them. Where that file already answers a question `prompt.md` tells you to ask the user, do not ask it again.

4. Use only the build and test commands recorded in `OPTIMIZATION_ENV.md`, so the result keeps building the same way for the user. If you must change one, say why and update the file.

5. Do not edit existing test files to make them pass.

6. Measure the original and the modified code the same way: on this machine, under the same conditions, close together in time (re-measure the original for the final before/after table). Warm up first, and run nothing else heavy, such as builds or tests, while a benchmark runs.

7. After each optimization tier (the Optimization Steps section of `prompt.md`), add what changed, the measured effect and what is next to `OPTIMIZATION_REPORT.md` in the project root, and tell the user the same in a short message. Then continue without waiting for a reply, unless you need a decision only the user can make. If there is a time limit, check the clock after each tier and keep enough time for the final deliverables. Put the final deliverables of `prompt.md` in `OPTIMIZATION_REPORT.md` as well, so a long session cannot lose them.

