# Bokeh dashboard for accessibility audit

This directory contains assets and artefacts related to Bokeh accessibility audits:

- [A dashboard with commonly used Bokeh plot elements](./dashboard.ipynb).

This dashboard can be accessed at <https://quansight-labs.github.io/bokeh-a11y-audit/>.

## Run the dashboard code locally

1. Clone the repository: `git clone https://github.com/Quansight-Labs/bokeh-a11y-audit.git`

2. [Install `pixi`](https://pixi.prefix.dev/latest/installation/) if needed

3. Navigate to the repository: `cd bokeh-a11y-audit`

4. Start the dashboard: `pixi run dashboard`

The dashboard environment is defined in the top-level [`pixi.toml`](../pixi.toml).

A Jupyter Lab session launches with `dashboard.ipynb`, run the notebook to generate various bokeh plots and the overall dashboard.

## Deploy dashboard with GitHub pages

The final section in `dashboard.ipynb` exports the dashboard as an HTML file (`index.html`) at the root of the repository.
Check the file into git in the `pages` branch, which is served using GitHub pages.
Go to the repo settings to update GitHub pages configurations, if needed.
