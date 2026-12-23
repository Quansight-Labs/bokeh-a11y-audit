# Contributing

Thanks for contributing to this repository.

You can open [issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue) to report problems and discuss new updates to the audit, and open [pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) to contribute to the project.

## Contribute to audit documentation

The audit findings are organized and presented with [Sphinx](https://www.sphinx-doc.org/en/master/)-based documentation website, using the [PyData Sphinx Theme](https://pydata-sphinx-theme.readthedocs.io/en/stable/). The documentation files are written in [MyST Markdown](https://mystmd.org/guide/quickstart-myst-markdown).

## Notes for authoring markdown

- Ensure every page follows the heading hierarchy: H1, H2, and so on.
- Use the following syntax for embedding images:

  ````md
  ```{figure} relative_path_to_image.png
      :width: 100%
      :alt: Alt-text for the image

      A scatter plot is shown. A plotting tool button is toggled active on the right. The contrast checking score is shown on the bottom left corner (fails).
  ```
  ````

- Add meaningful alt-text to images.
- Use the following syntax for embedding videos:

  ````md
  ```{video} relative_path_to_video.mp4
  :width: 100%
  :playsinline:
  ```
  ````

### Build documentation locally (optional)

For major updates to the documentation website, it's useful to test your contributions with a local live development of the website. You can build it with the following instructions.

1. Fork and clone the repository:

   ```sh
   git clone https://github.com/<your_username>/bokeh-a11y-audit.git
   ```

2. [Install `pixi`](https://pixi.prefix.dev/latest/installation/) if needed.
   All environments and tasks for this repository are defined in the top-level [`pixi.toml`](pixi.toml).
   Pixi creates the required environments automatically the first time you run a task.

3. Install pre-commit hooks (for linting and formatting):

   ```sh
   pixi run lint-install
   ```

   You can also run all the hooks manually with `pixi run lint`.

4. Start a live deployment of the documentation website:

   ```sh
   pixi run docs-serve
   ```

   Your local website will be available at [localhost:8000](http://127.0.0.1:8000).
   This site is re-built when you save local changes.

   To build the website once, without the live server, run `pixi run docs-build`.
   The output is written to `build/html`.

Run `pixi task list` to see all the available tasks.

## Contribute to the dashboard

The audit was performed on a Bokeh dashboard containing some primary components.

Read the [`dashboard/README`](dashboard/README.md) for more details about the dashboard source, local execution, and deployment.
