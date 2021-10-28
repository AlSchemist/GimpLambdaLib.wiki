Welcome to the GimpLambdaLib wiki!

[[images/iconGimpLambdaLib.webp]]

Introducing the free Gimp lambda library code-named GimpλLib 1.0 powered by AlSchemist. This library offers more than five thousand lines of [Script-Fu](https://docs.gimp.org/2.10/en/gimp-concepts-script-fu.html) code for [Gimp](https://www.gimp.org/) 2.10.28, an open source image editing and retouching tool. Moreover, the Greek letter λ of the λLib symbolizes the Lisp lambda-calculus in its interpreted and untyped dialect [TinyScheme](http://tinyscheme.sourceforge.net/home.html).

In addition, AlSchemist develops, tests and optimizes the λLib for the Gimp 2.10.28 Script-Fu console on Microsoft Windows 10:

* On Linux, do not use `writeCrLf` in `0ts-stdio.scm` but use the Unix-based primitive `file-glob` to search files according to a joker *;
* On Windows, use [`writeCrLf`](https://github.com/AlSchemist/GimpLambdaLib/blob/084b214706f5d7e6ad7d29dd188fcd636b2c5894/scripts/0ts-stdio.scm#L1380-L1392) and prefer [`file-global`](https://github.com/AlSchemist/GimpLambdaLib/blob/084b214706f5d7e6ad7d29dd188fcd636b2c5894/scripts/0ts-stdio.scm#L1524-L1552) in 0ts-stdio.scm

# 1. Download the Gimp lambda library

Thus, AlSchemist delivers the free open source GimpλLib library in [zipped `.scm`](https://github.com/AlSchemist/GimpLambdaLib/releases/tag/v1.0.0) (Scheme TinyScheme Script-Fu) source code.