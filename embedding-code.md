# Notebook

[← Back to home](README.md)


**[Open the example notebook →](notebook/notebooks/index.html?path=met_provenance_data.ipynb)**


<iframe src="notebook/notebooks/index.html?path=met_provenance_data.ipynb" width="100%" height="600" style="border: 1px solid #ccc;"></iframe>

*This is the my notebook for this project*


### Adding Your Own Notebook

1. Put your `.ipynb` file, and any data files it reads, in the `notebook/` folder.
2. Link to it from any page. Replace `YOUR-NOTEBOOK.ipynb` with your file's name:

   ```markdown
   [Open my notebook](notebook/notebooks/index.html?path=YOUR-NOTEBOOK.ipynb)
   ```

   To embed it in a page instead, paste this HTML into your Markdown file:

   ```html
   <iframe src="notebook/notebooks/index.html?path=YOUR-NOTEBOOK.ipynb" width="100%" height="600"></iframe>
   ```

3. Commit and push. The **Actions** tab on GitHub will show the build process.

There are two interfaces to choose from:

| URL | Opens |
| --- | --- |
| `notebook/notebooks/index.html?path=FILE.ipynb` | One notebook, in the simple Jupyter Notebook view |
| `notebook/lab/index.html?path=FILE.ipynb` | The full JupyterLab interface, with a file browser |

### Installing Packages

In JupyterLite, many common packages load automatically when you `import` them, including `pandas`, `numpy`, `matplotlib`, and `wordcloud`. Other Python packages can be installed with `%pip`. Add a cell like this at the top of your notebook:

```python
# Running in the browser (JupyterLite)? Install the packages that aren't
# built into Pyodide first. On a regular Jupyter install this cell does nothing.
import sys

if "pyodide" in sys.modules:
    %pip install plotly nbformat pydeck
```

Because of the `if` check, the same notebook still works in regular Jupyter on your own computer. Plotly charts also need `nbformat` installed, as shown above.

### Things to Know

- **Changes are saved in the visitor's browser only.** If a visitor edits your notebook, their changes stay in their own browser storage. They never change the files in your repo. To get back to the original, they can clear the site's data in their browser.
- **Loading data from other websites may be blocked.** Browsers only let pages load data from other sites that allow it. A best practice is to put your data files directly in the `notebook/` folder.

---

Previous: [← About the Project](about.md)
