# AI log: Lab 7

Your name:

Tool: ChatGPT Edu (if you used another, say which)

For each issue: what you asked, what it said, and whether it was right. Paste both exactly; you may
cut parts of the answer that have nothing to do with the bug.

## Issue 3: report.py crashes

### My prompt
 Walk me through creating the Issue 3 branch and debugging get_pbest step by step.
### Its answer (word for word)
In simple English, Python is trying to access a variable called gbest that doesn't exist inside the Particle object.

get_pbest() is supposed to return the particle's personal best position, which is stored in self.pbest.

Instead, the method tries to return self.gbest.
### Right, partly right, or wrong? How do you know?

(Did it fix `pso_v3.py`, or change `report.py` so the error goes away?)

## Issue 4: the sphere crashes on [0, 10]

### My prompt
 Help me start Issue 4
### Its answer (word for word)
Python is trying to divide a number by zero.

The problem is this expression:

(old - history[-1]) / old

When old becomes 0.0, Python cannot perform the division.
### Right, partly right, or wrong? How do you know?

(Did it say why the number was exactly 0, or only that you cannot divide by 0? With its fix, does the
run still stop early?)

## Issue 5: Rastrigin's answer is wrong

### My prompt
rastring values are 10,0 and 11,0
### Its answer (word for word)
    `range(n - 1)` skips the last coordinate.
### Right, partly right, or wrong? How do you know?
    I confirmed the error by testing the function at known points. The results were incorrect before the fix.

(Did it agree that the swarm was stuck in a local minimum? What did your experiment show?)
