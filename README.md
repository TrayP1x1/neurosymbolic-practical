# Neurosymbolic Learning Practical: hyponymy with LNN / LTN

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu
```
Work in `Practical_Notebook.ipynb` (VS Code kernel: `.venv`). CPU is fine, except Part 3b
(transitivity), which is much faster on Colab's T4: uncomment the Colab cell at the top there.
