# ai-agents-learning-journey
Documenting my journey of learning and building AI agents from scratch — concepts, setups, and experiments.

Python is language the the computer understands and hence Python tells the computer what to do. But Python alone cannpt do everything. Hence, we need some extra tools made by other programmers. These tools are called packages. Let's take Python to be like a phone. By default our phone has only basic apps. But if we want to use some special abilities for some purpose, we will install apps in addition to those basic apps.

| Package            | What it helps with |
| ------------------ | ------------------ |
| numpy              | math calculations  |
| pandas             | data analysis      |
| pygame             | games              |
| openai / langchain | AI agents          |

These are called Python packages.
But who installs these packages? -> pip.
pip is the installer here. 
We can compare pip to the Play Store on our Android mobile that installs apps for us. 
Syntax wise, we can install any package using pip using "pip install numpy".
What happens when we write, "pip install numpy":
1. The pip goes to the Python Package Index (PyPI)
2. Downloads the package.
3. Installs it on our computer.
   Hence pip can be called as a package installer for Python.

Let's talk about a big problem that the developers faced now that this came into picture:

Suppose you build two projects.
Project A needs -> numpy version 1.24
Project B needs -> numpy version 2.0

But the computer can have only one version globally. Hence, both the projects break. This was a huge problem.

The solution: VIRTUAL ENVIRONMENTS
Think of it like a small private Python world for each project. Hence, each project will have its own:
1. packages
2. versions
3. settings
   These don't interfere with each other.
   
Imagine a hostel building, each room has different students:

1. Room A:
Python
numpy 1.24
pandas

2. Room B
Python
numpy 2.0
tensorflow

They live seperately and don't interfere with each other. Each room is a VIRTUAL ENVIRONMENT. 

Now coming to, venv: The tool that creates this world. Python has a built-in tool called "venv". It creates a virtual environment. 

Command used:
python -m venv .venv

Interpretation: 
python -> run python
-m -> run module
venv -> create environment
.venv -> folder name

Hence a new folder appears called: .venv
Inside it has: its own Python, its own pip and its own packages.

Next command: Activating the Environment. Before using the environment, we need to activate it.

We write, 
.venv\Scripts\activate

Now the terminal will show:
(.venv)
Which indicates that you are inside that private Python world.

