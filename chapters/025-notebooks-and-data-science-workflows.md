# Chapter 025: Notebooks and Data Science Workflows

## Learning goals

Jupyter notebooks combine executable code, formatted explanation, and output in one document. VS Code can open and edit `.ipynb` notebooks through the Jupyter extension. This chapter explains kernels, cells, execution order, data inspection, plots, notebook debugging, sharing, and common environment problems. Notebook support depends on an installed Python environment and the extensions configured for your project.

## 1. What is a notebook?

A notebook is a sequence of cells. Code cells run in a kernel, which is a process that keeps variables and imports in memory. Markdown cells contain headings, explanatory text, links, and formulas. Outputs may include text, tables, images, or charts. This format is useful for exploration and teaching because code and its explanation stay together.

An `.ipynb` file stores notebook structure and may also store outputs from previous runs. It is not simply a Python file with headings. Two notebooks with identical visible code can behave differently if cells ran in a different order or if one kernel has old values in memory.

## 2. Set up the environment and kernel

Install the VS Code Python and Jupyter extensions as needed for your workflow, and install Python. A local Jupyter kernel requires a Python environment with `ipykernel`. Use a project-specific environment where possible so dependencies are reproducible.

Create a notebook with **Create: New Jupyter Notebook** from the Command Palette or create a `.ipynb` file. Select a kernel from the picker in the notebook's upper-right area. The selected kernel is the environment that runs the cells; it may differ from another Python interpreter selected elsewhere in the editor. Confirm the environment and dependencies before running code.

Notebook files can execute arbitrary code and access files available to the kernel. Open only notebooks you trust. Workspace Trust can restrict notebook execution in untrusted folders.

## 3. Add and run cells

Add code and Markdown cells using the notebook toolbar or cell controls. A code cell may contain:

```python
prices = [12.50, 8.25, 3.00]
sum(prices)
```

The last expression's value is displayed as output. You can also use `print(...)`. Run one cell with its play control or `Ctrl+Enter`; `Shift+Enter` runs the selected cell and moves to the next cell, typically creating one at the end when needed. Use **Run All**, **Run All Above**, or **Run All Below** for a sequence.

Markdown cells can hold a report outline:

```markdown
# Sales exploration

## Question
Which product has the highest total sales?

## Method
Group the sample records by product and sum the amounts.
```

Switch a cell between Markdown and code using its cell-type menu. In command mode, `M` selects Markdown and `Y` selects code in common notebook keymaps; use the visible controls if those keys are remapped.

## 4. Execution order and kernel state

Cells can run out of order. If cell 5 uses a variable created in cell 2, cell 2 must have run in the current kernel since it was last restarted. The execution count shown on a cell helps reveal order. A notebook that only works after running cells in a particular hidden sequence is hard to reproduce.

Before sharing or committing an analysis, restart the kernel and run all cells from top to bottom. This catches missing setup and order dependencies. Review output to ensure it corresponds to the current code. Clear output when it is huge, sensitive, misleading, or unnecessary for the repository. Keep useful educational output when it helps readers understand the result.

## 5. Inspect variables and tabular data

The Variable Explorer can show variables currently in the kernel. The Data Viewer can present supported tabular values in a grid, making it easier to inspect rows and columns than printing an entire dataset. These features depend on the Python/Jupyter extension and kernel.

Example with pandas:

```python
import pandas as pd

sales = pd.DataFrame({
    "product": ["tea", "coffee", "tea"],
    "amount": [12.50, 18.00, 7.50],
})
sales.groupby("product")["amount"].sum()
```

The result groups the sample rows and sums the amounts by product. Small, synthetic examples are easier to share than real customer data. Check dataset licensing, privacy, and workspace policy before loading external data.

## 6. Charts and rich output

A notebook can display charts inline. For example, using matplotlib:

```python
import matplotlib.pyplot as plt

products = ["tea", "coffee"]
totals = [20.00, 18.00]
plt.bar(products, totals)
plt.ylabel("Sales amount")
plt.title("Sample sales by product")
plt.show()
```

Label axes and explain the data in Markdown. A plot without units or context can be misleading. Make sure charts remain understandable when exported or viewed on another platform, and do not rely on color alone to distinguish important categories.

## 7. Debug and inspect notebook code

You can run a cell by line or use the full VS Code debugger when supported by the kernel and `ipykernel` version. Set a breakpoint in a cell and choose its debug action, or use Run by Line to advance through statements. A notebook debug session may not use the workspace's `launch.json`; follow the notebook debugger's documented controls.

Debugging is most useful when a cell has a wrong intermediate value. Inspect the variable before and after the relevant line, verify the selected kernel, and restart/re-run in order if state could be stale. Avoid using the kernel's prior state as evidence that the notebook can reproduce its own result.

## 8. Search, export, and version control

Search notebooks for Markdown source, code input, rendered Markdown, or cell output. Save with `Ctrl+S`. The notebook toolbar can export to formats such as Python or HTML; PDF export may require additional software. Inspect the exported artifact because interactive widgets, images, or rich outputs may not carry over exactly.

Notebook diffs can be noisy when outputs or metadata change. Review the input cells and outputs intentionally. Clear generated output before committing if it obscures the code change. Avoid committing notebooks containing private data, API keys, local paths, or large accidental outputs. Prefer a small sample dataset and document how to obtain the real data securely.

## 9. Connect to a remote Jupyter server

VS Code can connect a notebook to an existing Jupyter server through the kernel picker. In that case, code executes on the remote machine, while the editor is local. Filesystem paths and installed packages refer to the server environment, not necessarily the computer running VS Code. Confirm the server URL and authorization process through trusted instructions; never paste a private server token into a notebook or commit it to Git.

## Troubleshooting

### No kernel is available

Check Python installation, extension status, and the selected environment. Install `ipykernel` into the intended environment if required, then refresh the kernel picker. Confirm that the environment is not merely a terminal interpreter with no notebook kernel support.

### `ModuleNotFoundError`

The package is missing from the selected kernel environment. Install it into that environment using project instructions, then restart the kernel. Installing into a different Python can leave the notebook unchanged.

### A variable has an unexpected value

A cell may have run earlier than its displayed position or the kernel may retain old state. Restart the kernel and run all cells from top to bottom. Check the execution counts and inspect the cell that assigns the value.

### Notebook output is stale or too large

Re-run the relevant cells or restart and run all. Clear outputs using notebook commands when appropriate, then review the diff before committing.

## Exercises

1. Create a notebook with one Markdown title cell and two code cells. Define a list in the first and calculate its average in the second.
2. Run the second cell before the first, observe the result, then restart and run all cells in order.
3. Create a small pandas table and group it by one column.
4. Make a labeled chart from a small synthetic dataset.
5. Clear notebook outputs and inspect how the file changes in Git.

## Exercise answers

1. Example: `values = [2, 4, 8]`, then `sum(values) / len(values)`. The average is approximately `4.67`.
2. The second cell may raise `NameError` because the variable does not yet exist in the current kernel. Restarting clears state; running in order defines it first.
3. Use `pd.DataFrame(...)` and `groupby(...).sum()` or another aggregation. Verify the group labels and totals match the sample rows.
4. Use a plotting library such as matplotlib, label the axes, and add a title that describes the sample data. Exact visual styling may vary.
5. Use the notebook toolbar's clear output action, save, and review the diff. Decide whether outputs should be retained for this project's documentation goals.

## Challenge: make a reproducible mini-report

Create a notebook that analyzes a tiny synthetic dataset. Include a Markdown question, code that creates the data, a summary calculation, one labeled chart, and a brief conclusion. Restart the kernel and run all cells top to bottom. Clear unnecessary outputs, inspect the diff, and ensure no secrets or private data are present.

### Challenge solution checklist

- The notebook works from a fresh kernel and selected environment.
- Cells run in a clear, top-to-bottom order with no hidden state.
- The data is synthetic or appropriately licensed and sanitized.
- The calculation and chart labels match the data.
- Markdown explains the question and conclusion in plain language.
- The saved notebook has no credentials, private paths, or unintended large output.

## Key takeaways

- A notebook has code cells, Markdown cells, outputs, and a stateful kernel.
- Select the intended kernel and restart/run all to check reproducibility.
- Rich outputs are useful but can be stale, large, or sensitive.
- Remote kernels execute against remote files and packages.
- Review notebook diffs and data privacy before committing.

## References

- [Jupyter Notebooks in VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
- [Manage Jupyter kernels](https://code.visualstudio.com/docs/datascience/jupyter-kernel-management)
- [Data Science in VS Code](https://code.visualstudio.com/docs/datascience/overview)
- [Jupyter documentation](https://docs.jupyter.org/)
