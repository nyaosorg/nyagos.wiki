On bash:

```
$ gawk '{ printf "%d: %s\n",NR,$0 }' readme.md
```

On CMD.exe:

```
gawk "{ printf \"%d: %s\n\",NR,$0 }" readme.md
```

On nyagos:

```
$ gawk "{ printf ""%d: %s\n"",NR,$0 }" readme.md
```