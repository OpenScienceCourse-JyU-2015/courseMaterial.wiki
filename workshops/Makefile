licenses.pdf: licenses.org
	# http://stackoverflow.com/questions/22072773/batch-export-of-org-mode-files-from-the-command-line
	emacs licenses.org --batch -f org-beamer-export-to-pdf --kill
	rm -f licenses.tex~
