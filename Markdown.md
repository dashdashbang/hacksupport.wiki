# Matze's Markdown compiler

Download markdown_compiler.zip from [this repo](https://github.com/dashdashbang/hacksupport).

It uses Pandoc and PDFLaTeX to turn Markdown files into PDF and HTML format. Make sure you install the required packages to do all this.

This method is a slight modification of the one developed by [Matthias Vogelgesang](https://gist.github.com/4194445).

## Some details

I use `make; make clean` to compile and then remove everything except the Markdown and PDF file. If you want to keep the TEX or HTML files, change Makefile accordingly.

You can simply use LaTeX syntax if you want to do something that is not possible in Markdown. This Markdown compiler will recognize those parts and simply pass them on to PDFLaTeX unchanged.

You can quite easily create figures and tables in Markdown, but I did not provide examples for that.
