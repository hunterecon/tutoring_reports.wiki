Welcome to the tutoring_reports wiki!

Things that can go wrong in report generation:

the template to suppress output should be in the jupyter templates directory or in the same directory as the notebook to convert, but you may need to first modify the config file:
https://github.com/ipython/ipython/issues/8868


> The command line option --TemplateExporter.template_path can be used to add paths for finding templates on the command line. For example:

> jupyter nbconvert --execute \
>             --to markdown README.ipynb \
>             --template=hidecode.tpl \
>             '--TemplateExporter.template_path=["."]'
> (A list of all options can be obtained by jupyter nbconvert --help-all.)

> To add "." permanently, I edited jupyter_nbconvert_config.json and added "." to the template_path list, e.g. like

> "template_path": [ ".", "/Users/<username>/Library/Jupyter/templates"]