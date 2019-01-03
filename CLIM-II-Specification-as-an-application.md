Moved from https://github.com/robert-strandh/McCLIM/issues/43.

But until that glorious day (req: cl-html-parse)
```common-lisp
;;; Download clim spec 
;;; ============================================================================
;;; 1. (use-package 'puri cl-ppcre)

(in-package cl-user)

(ql:quickload '(puri cl-ppcre cl-html-parse drakma))

(use-package 'puri)
(use-package 'cl-ppcre)

(defun take (n l)
  (subseq l 0 (if (< (length l) n) (if (> n (1- (length l))) (length l) (1- (length l))) n)))

(defun walk-tree (fun tree)
  (subst-if t (constantly nil) tree :key fun))

(defun collect-nodes-matching (tree predicate)
  (let* ((out))
    (walk-tree (lambda (node) (when (funcall predicate node)
                                (push node out)))
           tree)
    (nreverse out)))

(defun link? (o)
  (and (listp o) (equal '(:a :href) (take 2 o))
       (stringp (third o))
       (not (or (scan "edit" (third o))
                (scan "anno?" (third o))))))

(defun link-sans-anchor (link-string)
  (aif (position #\# link-string :from-end t)
       (subseq link-string 0 it)
       link-string))

(defun link-fragment? (link-string)
  (not (scan "bauhh.dyndns.org:8000/clim-spec/" link-string)))

(defun clean-link (link-string)
  (if (link-fragment? link-string)
      (clean-link (puri:render-uri (puri::merge-uris link-string clim-spec-base-uri) nil))
      (link-sans-anchor link-string)))

(defun page-links (parse-tree)
  (distinct (mapcar 'clean-link
          (mapcar 'third (collect-nodes-matching parse-tree 'link?)))
            :test 'string=))

(defun clim-spec-url-name (s) 
  (subseq s (1+ (position #\/ s :from-end t)) (length s)))

(defun ensure-dir (dir)
  (unless (probe-file dir)
    (uiop:run-program (format nil "mkdir -p ~A" dir)))
  (probe-file dir))

(defun download-clim-spec ()    
  (loop with processed-pages = nil 
        with to-process = (page-links (html-parse:parse-html (drakma:http-request
                                                   "http://bauhh.dyndns.org:8000/clim-spec/index.html")))
        with clim-spec-download-location = (ensure-dir #P"/root/quicklisp/local-projects/masamune/documentation/clim-spec/")
        with clim-spec-base-uri = "http://bauhh.dyndns.org:8000/clim-spec/"
        while to-process 
        for next-url = (car to-process)
        for parse-tree = (html-parse:parse-html (drakma:http-request next-url))
        do (let* ((PAGE-links (page-links parse-tree))
                  (new-links (remove-if (lambda (page) (or (member page processed-pages :test 'string=)
                                                           (member page to-process :test 'string=)))
                                        page-links)))    
             (setf to-process (remove next-url (append to-process new-links) :test 'string=))
             (download-url next-url
                           (merge-pathnames clim-spec-download-location 
                                            (clim-spec-url-name next-url)))             
             (push next-url processed-pages))))
```
https://drive.google.com/file/d/0Bznn0f9Mk3KAT2FZSHZMeVhVNzA/view?usp=sharing
