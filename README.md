# Interactive Data Dashboard

**Project:** interactive-dashboard  
**Tech:** Python, Pandas, Plotly, ipywidgets, ipyvuetify, Voila

## Setup (VS Code)

1. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # macOS / Linux
   .\.venv\Scripts\activate    # Windows (PowerShell)
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Enable Jupyter widgets (if needed):
   ```bash
   jupyter nbextension enable --py widgetsnbextension
   jupyter nbextension enable --py --sys-prefix ipyvuetify
   ```

4. Open `dashboard.ipynb` in VS Code (Command Palette: "Jupyter: Open Notebook").

5. Run cells to use the dashboard.  
   The notebook contains:
   - CSV upload (or use `sample_data.csv`)
   - Dynamic filters (dropdowns, sliders, checkboxes)
   - Plotly interactive charts
   - Theme toggle (Light / Dark)

6. Optional: serve as a standalone web app using Voila:
   ```bash
   voila dashboard.ipynb
   ```

## Files
- `dashboard.ipynb` - main interactive notebook
- `sample_data.csv` - sample dataset
- `requirements.txt` - Python dependencies
- `assets/` - optional assets

Enjoy! 🚀