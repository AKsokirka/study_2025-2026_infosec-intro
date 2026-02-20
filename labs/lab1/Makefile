
all: pdf html docx

pdf:
	quarto render report.qmd --to pdf

html:
	quarto render report.qmd --to html

docx:
	quarto render report.qmd --to docx

clean:
	rm -f report.pdf report.html report.docx report.md

.PHONY: all pdf html docx clean
