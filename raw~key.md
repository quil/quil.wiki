##raw-key 

**Category**

[[Input]]

**Subcategory**

[[Keyboard]]

**Arguments**

`[]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`key`

**Docstring**

```text
Contains the value of the most recent key on the keyboard that was
  used (either pressed or released).

  For non-ASCII keys, use the keyCode variable. The keys included in
  the ASCII specification (BACKSPACE, TAB, ENTER, RETURN, ESC, and
  DELETE) do not require checking to see if they key is coded, and you
  should simply use the key variable instead of keyCode If you're
  making cross-platform projects, note that the ENTER key is commonly
  used on PCs and Unix and the RETURN key is used instead on
  Macintosh. Check for both ENTER and RETURN to make sure your program
  will work for all platforms.
```


