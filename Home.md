Explanation
-----------
By default, all headers with class `unlisted` will not be present in the table of contents in LaTeX.

Its' also possible to change the classes in the metadata block:

~~~
pandoc-latex-unlisted: [class1, [class2, class3]]
~~~

The metadata block above is used to not list the headers with the class `class1` and the headers with the classes `class2` and `class3`.

Example
-------

Demonstration: Using [pandoc-latex-unlisted-sample.txt] as input (with `-N` option) gives output file in [pdf].

[pandoc-latex-unlisted-sample.txt]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-unlisted/images/pandoc-latex-unlisted-sample.txt
[pdf]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-unlisted/images/pandoc-latex-unlisted-sample.pdf
