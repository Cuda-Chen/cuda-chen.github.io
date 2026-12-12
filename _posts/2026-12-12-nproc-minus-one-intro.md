---
layout: post
title: "nproc-minus-one: A Skill Lets Agents Not to Crash Your Computer"
category: [Programming]
tags: [Open Source Contribution, C, C++, GNUMake, AgentSkills]
---

I usually develop C/C++ projects utilizing GNU Make.
As nowadays, I develop my programs using AI agents. When the
agents starts to build my programs, they often lag or even
crash my computer because they run build with `make -j<all-of-cpu-cores>`.

As a rule of thumb, I always use `make -j<number-of-cores-minus-one>`
so that I enjoy the build speed and I leave one core intentionally
for responsing events of other running programs, including SSH
and web browsers. Consequently, I open-source a skill called [nproc-minus-one](https://github.com/Cuda-Chen/nproc-minus-one)
so that you and AI agents can set the number of cores 
(at most number of cores minus one) when building.

## How to Install

You can install with [`npx skills`](https://www.skills.sh/):

```
npx skills add Cuda-Chen/nproc-minus-one
```

For more installation methods, check [project's README](https://github.com/Cuda-Chen/nproc-minus-one/blob/main/README.md).

## Usage

You can trigger the skilss with:

```
/nproc-minus-one <max(1, number of cores minus one)>
```

For AI agents, it will select this skill if agents thinks
it is necessary.

Feel free to write your thoughts of using this skill!
