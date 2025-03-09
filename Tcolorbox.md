# Externalization shield

How to prevent memoization of a `tcolorbox` while allowing memoization inside the box contents, e.g. automatically memoizing `tikzpicture`s as if they were not inside a `tcolorbox`?

Tcolorbox provides a mechanism which does this for TikZ external library, see section 4.24 of tcolorbox manual. The mechanism is activated by executing key `shield externalize`:

```latex
\tcbset{shield externalize}
```

The following code hacks this key to provide the same service to Memoize: because tcolorbox executes `\tcb@shield@@externalize` after processing the box contents but before typeseting the box, `\memoizefalse` (which disables memoization) is in effect only during the latter process.  

```latex
\makeatletter
\csappto{tcb@shield@@externalize}{\ifdefined\memoizefalse\memoizefalse\fi}
\makeatother
```

Due to `\ifdefined\memoizefalse`, this code is safe to use even when Memoize is not loaded.

To disable memoization of _all_ `tcolorbox` environments (while allowing it for any `tikzpicture`s inside them, for example),
```latex
\makeatletter
\csappto{tcb@shield@@externalize}{\ifdefined\memoizefalse\memoizefalse\fi}
\tcbset{shield externalize}
\makeatother
```