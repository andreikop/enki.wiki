# Markdown preview templates

Template is text, which is **pre**pended to source file before processing it with Markdown engine. Text from template is **not saved** to Markdown  (.md) file.

There are 2 (known) cases, when templates are useful:

1. Include custom JS

    ```
        <script type="text/javascript"
            src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML">
        </script>
    ```
    
    This example includes MathJax processor. Remember, that Markdown allows to include to the source HTML tags.
    
2. Tune CSS styles


    ```html
        <style type="text/css">
            body {color: white; background: black;}
        </style>
    ```

## Your own templates
Currently Enki includes only 2 templates as an examples:

* White on black text style
* MathJax script included

To create your own templates, just put text you want to be prepended to your Markdown to a file and save the file to directory `~/.enki/markdown-templates`. Name of file will be name of your template.

Default templates are located in directory ``/usr/lib/python2.7/dist-packages/enki/plugins/preview/templates``. (Enki installation directory may varry depending on your system)

If you've created useful template, share it with the team, and it might be included to Enki default set.