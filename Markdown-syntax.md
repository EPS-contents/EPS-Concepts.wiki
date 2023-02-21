- Latex equations: inline -> inside `$` / math block -> inside `$$`
- bullet list: `- ` at start of each line
- document title (chapter name): first line of the file, followed by multiple `=` in the next line
- headlines (section name): `## ` at start of the line
- new line: double `Enter`
- link: `[display text](url)`
- images:
````
```{figure} ./path/to/figure.jpg
:height:

caption
```
````
- example:
````
```{admonition} Title
:class: tip
text
```
````
- note:
````
```{admonition} Title
:class: note
text
```
````
- warning:
````
```{admonition} Title
:class: warning
text
```
````

[Further reading](https://jupyterbook.org/en/stable/reference/cheatsheet.html)