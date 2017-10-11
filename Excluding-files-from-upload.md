# `.ddsignore` files limit what is uploaded
Users can limit what is uploaded from a folder by creating a file named `.ddsignore`.
This file contains a list of file/folder patterns that should be excluded.

Each line in a `.ddsignore` file specifies a pattern. 
These patterns follow the [Python fnmatch](https://docs.python.org/2/library/fnmatch.html) Unix shell-style wildcards.

Special characters used in shell-style wildcards:
```
Pattern	Meaning
*	matches everything
?	matches any single character
[seq]	matches any character in seq
[!seq]	matches any character not in seq
```

# Examples

## Skip files that end in .log
Given a project with this layout:
```
project1/data
project1/data/file1.log
project1/data/file2.zip
project1/data/file3.bam
```

Uploaded with a command like this:
```
ddsclient upload -p MyProject1 project1/
```

Create a file at `project1/.ddsignore` with the following contents:
```
*.log
```

In this example a file could also be created at `project1/data/.ddsignore` and have the same effect.
