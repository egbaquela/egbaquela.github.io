+++
title = "¿Como convertir un archivo markdown a PDF en _Fedora Linux_?"
hascode = true
date = Date(2026, 1, 20)
rss = "¿Como convertir un archivo markdown a PDF en _Fedora Linux_?"

tags = ["fedora", "linux", "markdown", "pdf"]

description = "¿Como convertir un archivo markdown a PDF en _Fedora Linux_?"
lang = "es"
site_prefix = ""
es_url = "/posts/20260120_pandoc/"
en_url = "/en/posts/"
page_class = "page-default"
+++

# ¿Como convertir un archivo markdown a PDF en _Fedora Linux_?

Vamos a utilizar [_pandoc_](https://pandoc.org/). Para ello, en la terminal, lo instalamos con el siguiente comando:

```
sudo dnf install pandoc texlive pdflatex
```

Y luego hacemos:

```
pandoc input.md -o output.pdf
```

Pandoc admite mas comandos, como personalizar los márgenes y el tipo de letra:

```
pandoc input.md -o output.pdf -V documentclass=extarticle -V fontsize=14pt -V geometry:margin=1.5cm
```

Además de esto, pandoc no solo convierte a PDF, sino que tenemos varios formatos de salida, como HTML por ejemplo.

