# Biological Modeling (M178)

Python simulations of cell signaling and gene regulation from UCLA PhySci/MiMG/CaSB M178, Fall 2026. The models are ordinary differential equations solved with SciPy.

## Models

Folders follow the course order. Each holds `simulation.ipynb` (the code and figures) and `report.pdf` (the write-up).

| # | Folder | What it models |
| --- | --- | --- |
| 1 | [Phosphorylation cycles and kinase cascades](01-phosphorylation-cycles-and-kinase-cascades/) | Post-translational modification cycles and signaling cascades |
| 2 | [Scaffold signaling and multisite phosphorylation](02-scaffold-signaling-and-multisite-phosphorylation/) | Unordered and ordered scaffold binding, the prozone effect, multisite phosphorylation |
| 3 | [Caspase activation and apoptosis thresholds](03-caspase-activation-and-apoptosis-thresholds/) | Saturating caspase activation, feedback, and FLIP inhibition |
| 4 | [Bacterial chemotaxis and perfect adaptation](04-bacterial-chemotaxis-and-perfect-adaptation/) | Two-component chemotaxis, perfect adaptation, transient responses |
| 5 | [NF-κB signaling dynamics](05-nfkb-signaling-dynamics/) | NF-κB responses to IKK duration and amplitude |
| 6 | [Gene expression and transcriptional logic](06-gene-expression-and-transcriptional-logic/) | Simple expression, OR and AND gates, sequential activation |
| 7 | [Immune signaling and feedback](07-immune-signaling-and-feedback/) | NF-κB/p50 and interferon models with signaling history |
| 8 | [Caspase parameter sensitivity](08-caspase-parameter-sensitivity/) | Cell fate when caspase model parameters vary across a population |

## Running the notebooks

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run each notebook from the top; the first cell loads its packages.

## Notes

- The notebooks and reports build on templates and questions supplied by the course. Check the course's sharing rules before making this repository public.
- The scaffold signaling report was group work. Email addresses in it are redacted.
- In the caspase parameter sensitivity notebook, rerun the default parameter cell before each part, because each part overwrites those values. The sampling is random and unseeded, so results vary slightly between runs.
- The caspase activation report discusses solver warnings at extreme binding parameters, so read those results as exploratory.
