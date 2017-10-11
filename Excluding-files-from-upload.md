# ddsignore files limit what is uploaded from a folder
Users can limit what is uploaded from a folder by creating a file named `.ddsignore`.
This file contains a list of file/folder patterns that should be excluded.

Each line in a `ddsignore` file specifies a pattern. 
These patterns follow the [Python fnmatch](https://docs.python.org/2/library/fnmatch.html) Unix shell-style wildcards.

Special characters used in shell-style wildcards:
```
Pattern	Meaning
*	matches everything
?	matches any single character
[seq]	matches any character in seq
[!seq]	matches any character not in seq
```

