### Get commandline arguments when the R session was invoked

```r
# Mac OS X
commandArgs()
[1] "R"                 "--no-save"         "--no-restore-data" "--gui=cocoa"
# Ubuntu
commandArgs()
[1] "/usr/lib64/R/bin/exec/R"
```

### Check if you are running 32-bit or 64-bit

```r
# 32-bit
.Machine$sizeof.pointer
[1] 4
>
# 64-bit
.Machine$sizeof.pointer
[1] 8
```

### System commands

```r
system2("whoami")
gota

system2("echo" , "$PATH")
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games
Sys.which('make')
           make 
"/usr/bin/make"

a <- system("whoami", intern=TRUE)
a
[1] "gota"

?Sys.chmod
?Sys.file
```

### Environment variables

```r
Sys.getenv('R_HOME')
[1] "/usr/lib64/R"
Sys.getenv('R_LIBS')
[1] "~/lib64/R/Rlib:"
Sys.getenv("LANGUAGE")
[1] "en_US:en"
?'environment variables'
```

### Read manuals

```r
RShowDoc("R-exts")
RShowDoc("R-intro")
RShowDoc("KEYWORDS ")
?RShowDoc
```

### Check capabilities

```r
capabilities()
    jpeg      png     tiff    tcltk      X11     aqua http/ftp  sockets 
    TRUE     TRUE    FALSE     TRUE     TRUE    FALSE     TRUE     TRUE 
  libxml     fifo   cledit    iconv      NLS  profmem    cairo 
    TRUE     TRUE     TRUE     TRUE     TRUE     TRUE     TRUE 
```

### Display path to a file

```r
file.path(R.home(), "bin", "R")
```

### Get a home directory

```r
normalizePath("~")
[1] "/home/gota"
```

### Platform information

```r
.Platform
```
