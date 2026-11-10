# Jingtian Ji — CV build
# ---------------------------------------------------------------------------
#   make            build cv.pdf
#   make publish    build, then copy to ../public/cv.pdf (the CV the site serves)
#   make apply      build Jingtian_Ji_CV.pdf for applications (phone from the
#                   git-ignored private.tex; copy private.tex.example to start)
#   make watch      auto-rebuild on every save (Ctrl-C to stop)
#   make clean      remove LaTeX aux files (keeps cv.pdf)
#   make distclean  also remove cv.pdf
# ---------------------------------------------------------------------------
MAIN   = cv
APPLY  = Jingtian_Ji_CV
PUBLIC = ../public/cv.pdf
LATEXMK = latexmk -pdf -halt-on-error -interaction=nonstopmode

.PHONY: all publish apply watch clean distclean

all: $(MAIN).pdf

$(MAIN).pdf: $(MAIN).tex
	$(LATEXMK) $(MAIN).tex

publish: all
	cp $(MAIN).pdf $(PUBLIC)
	@echo "→ published $(MAIN).pdf to $(PUBLIC)"

apply: $(MAIN).tex private.tex
	$(LATEXMK) -jobname=$(APPLY) -usepretex -pretex='\def\cvapply{}' $(MAIN).tex
	@echo "→ built $(APPLY).pdf (application copy, not for the website)"

watch:
	latexmk -pdf -pvc $(MAIN).tex

clean:
	latexmk -c $(MAIN).tex
	latexmk -c -jobname=$(APPLY) $(MAIN).tex
	rm -f $(MAIN).run.xml $(MAIN).bbl $(MAIN).blg

distclean: clean
	rm -f $(MAIN).pdf
