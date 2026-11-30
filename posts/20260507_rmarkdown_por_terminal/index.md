+++
title = "¿Como convertir un archivo rmarkdown a HTML por línea de comandos en _Fedora Linux_?"
hascode = true
date = Date(2026, 5, 7)
rss = "¿Como convertir un archivo rmarkdown a HTML por línea de comandos en _Fedora Linux_?"

tags = ["fedora", "linux", "markdown", "r", "html", "rmarkdown"]

description = "¿Como convertir un archivo rmarkdown a HTML por línea de comandos en _Fedora Linux_?"
lang = "es"
site_prefix = ""
es_url = "/posts/20260507_rmarkdown_por_terminal/"
en_url = "/en/posts/"
page_class = "page-default"
+++

# ¿Como convertir un archivo rmarkdown a HTML por línea de comandos en _Fedora Linux_?

Estuve desarrollando unos apuntes en [RMarkdown](https://rmarkdown.rstudio.com/) y, la verdad, no quería abrir R para convertirlos uno por uno, quería hacerlo por terminal. Por suerte, tenemos RScript y podemos hacer

```
Rscript -e "rmarkdown::render('input.Rmd')"

```

¡y listo!
