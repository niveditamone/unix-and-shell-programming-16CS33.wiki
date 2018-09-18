**welcome to unix-and-shell-programming-16CS33 wiki!**
**NAME**
       mktemp = create  a temporary file or directory 
**SYNOPSIS**
       mktemp [OPTION]... [TEMPLATE]
**DESCRIPTION**
      create a temporary file or directory,safely and print its name. TEMPLATE must contain at least 3 consecutive 'X's in last component. If TEMPLATE is not specified, use tmp.XXXXXXXXX, and --tmpdir is implied. Files are created u+rw,and directories u+rwx,minus umask restrictions.
      **-q, --quite**
              suppress diagnostics about file/dir-creation failure
       ** --suffix=SUFF**
              append SUFF to TEMPLATE; SUFF must not contain a slash. this option is implied if TEMPLATE does not end            in X
       ** -p DIR, --tmpdir[=DIR]**
              interpret TEMPLATE relative to DIR; if DIR is not specified,use $TEPDIR if set,else/tmp. With this    option, TMPLATE must not be an absolute name; unlike with -t, TEMPLATE may contain slashes,but mktemp creates only the final component
         **-t ** interpret TEMPLATE as a single file name component, relative to a directory: $TMPDIR, if set; else the directory specified via -p;else /tmp[deprecated]
![screenshot from 2018-09-18 04-53-25](https://user-images.githubusercontent.com/43130192/45680900-c36d3e00-bb59-11e8-86a0-98c4608cff81.png)

***
Out put explaination


1.mktemp creates the file abc.rIH
2.-q this option suppress diagnostics about file failure
3.--suffix append HTM to abc-XXX

***



