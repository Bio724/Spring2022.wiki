

### Can you write to a file within an Awk script?

It turns out the syntax is very simple -- Awk has [redirection operators](https://www.gnu.org/software/gawk/manual/html_node/Redirection.html) just like the shell.  An example follows where I illustrate this as well as some other useful Awk constructs like [next](https://www.tecmint.com/use-next-command-with-awk-in-linux/)

```awk
# process GFF file looking for short and long genes
# sending respective feature records to one of two files

BEGIN {FS = "\t"}

NF != 9 { next }  # if the line has less than 9 fields move 
                  # move to the next line

$3 == "gene" {
  if (($5 - $4 + 1) <= 300) 
    print $0 > "short_genes.gff"
  else
    print $0 > "long_genes.gff"
}
```

### Bash operators for testing whether a file exists

One of the example pipelines in the lecture notes includes a test for the existence of a directory.  The link below is an article that covers this topic in greater detail:

* [How to Check if a File or Directory Exists in Bash](https://linuxize.com/post/bash-check-if-file-exists/)

  