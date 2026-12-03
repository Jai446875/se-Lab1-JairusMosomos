# AI Usage Log

## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat (Agent mode, free plan) in VS Code
- What I asked: I asked Copilot to "Write a Python function average(grades) that returns the average of a list of numbers."
- What it gave me: A Python function named `average(grades)` that computes the average of the numbers in a list. I saved it in `grades.py` without changing it.
- What was wrong or missing: Nothing failed. The function passed all three of my tests on the first run, including the empty-list rule (an empty list returns 0). My tests did not cover invalid input such as non-numeric values, so I cannot say how the function behaves there.
- How I checked it: I typed three tests by hand in `test_grades.py` (normal list, single grade, empty list) and ran `python -m pytest`. All three passed. I also read through the function line by line to make sure I could explain it.
- What I changed: I did not modify the AI's function. I added one test of my own, `test_decimal_result`, which checks that `average([85, 90])` returns 87.5. It passed, so all 4 tests pass.

## AI disclosure
I also used Claude (Anthropic) during this lab for setup help (Codespaces, Git configuration, VS Code interpreter and terminal errors) and for wording my README goal and project idea. Claude also helped word this log entry from the facts of what I did.

- Also asked: "Explain what git commit does in one sentence." Copilot answered that git commit records the staged changes as a new snapshot in the repository's history.