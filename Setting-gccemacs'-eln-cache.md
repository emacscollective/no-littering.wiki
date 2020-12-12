This has to be dealt with before `no-littering` is loaded. I recommend doing like this:

```elisp
;;; early-init.el --- earliest birds               -*- lexical-binding: t -*-

(when (boundp 'comp-eln-load-path)
  (setcar comp-eln-load-path
          (expand-file-name (convert-standard-filename "var/eln-cache/")
                            user-emacs-directory)))

...

;; Local Variables:
;; no-byte-compile: t
;; indent-tabs-mode: nil
;; End:
;;; early-init.el ends here
```

Discuss at [#148](https://github.com/emacscollective/no-littering/issues/148).