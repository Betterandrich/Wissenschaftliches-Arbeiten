Build:
  pdflatex main && bibtex main && pdflatex main && pdflatex main
(oder: latexmk -pdf main)
Benötigt babel-german (ngerman).
