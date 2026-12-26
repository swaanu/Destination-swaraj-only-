# Reaction Kinetics and Plug Flow Reactor Design

**Top 10 · Destination Dr. Reddy’s 2.0 Hackathon** · [Final presentation](report_final_rotated.pdf) · [Analysis notebook](proj1%20%282%29.ipynb)

Which of three reactions is best suited to continuous production? The analysis ranks **Reaction 1 first**, followed by Reaction 3 and Reaction 2. Reaction 1 sustained a high product yield over a broad time window while keeping impurity formation low.

## Comparing the reactions

The experiments track reactant A, desired product B, and impurity I at different temperatures and starting concentrations. The analysis compares the fraction of starting material recovered as product (B/A₀), the impurity fraction (I/A₀), and selectivity (B/I).

| Rank | Reaction | What the time profiles show |
|---|---|---|
| 1 | Reaction 1 | Product fraction reaches 0.90–0.97 in 3–5 hours. Impurity stays near 0.02–0.03. |
| 2 | Reaction 3 | High early selectivity falls as impurity accumulates during longer runs. |
| 3 | Reaction 2 | Product concentration drops sharply with time as impurity builds up. |

## From kinetics to reactor design

The notebook groups measurements by temperature and initial concentration. It uses SciPy to fit parallel pathways for Reaction 1 and solve consecutive reaction models for Reactions 2 and 3. In a consecutive pathway, product B can itself turn into impurity I, so extra reaction time can reduce yield.

For Reaction 1, the team proposed a jacketed tubular plug flow reactor with rapid mixing, inline monitoring, and an exit quench. The proposed **2.5–3 hour residence time** targets the start of the yield plateau. Slides 8–11 explain the design and the changes considered for Reaction 2.

## Run the analysis

Install Jupyter, NumPy, pandas, openpyxl, SciPy, scikit-learn, Matplotlib, and seaborn. Open the notebook from the repository root and replace the three absolute Excel paths in the second cell with these local filenames.

```python
file1 = pd.read_excel("React1.xlsx")
file2 = pd.read_excel("React2.xlsx")
file3 = pd.read_excel("React 3.xlsx")
```
