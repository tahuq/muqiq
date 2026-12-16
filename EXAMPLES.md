# muqiq examples

Worked examples for muqiq: each one shows a small input with a ns prefix scan problem and the exact report it produces.

## Example 1

```
$ muqiq sample1.txt
muqiq: element 1: warn (ns prefix scan)
```

Exit status: 1.

## Example 2

```
$ muqiq sample2.txt
muqiq: element 2: ok (ns prefix scan)
```

Exit status: 0.

## Example 3

```
$ muqiq sample3.txt
muqiq: element 3: fix (ns prefix scan)
```

Exit status: 1.

