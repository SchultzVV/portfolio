# Compila o CV com XeLaTeX (a classe usa fontspec).
TEXDIR  := tex
CLSDIR  := tex/Vitor_Vaz_Schultz_Senior_ML_Engineer
MAIN    := last

export TEXINPUTS := .:$(CURDIR)/$(CLSDIR):

.PHONY: all clean
all:
	cd $(TEXDIR) && xelatex -interaction=nonstopmode -halt-on-error $(MAIN).tex

clean:
	cd $(TEXDIR) && rm -f $(MAIN).aux $(MAIN).log $(MAIN).out $(MAIN).fls $(MAIN).fdb_latexmk
