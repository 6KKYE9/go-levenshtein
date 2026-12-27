# go-levenshtein

两个词长得像不像、差了几个字符，凭感觉说不清，得有个数。

## 用法

```bash
go-levenshtein kitten sitting   # 输出 3
```

输出把第一个字符串变成第二个最少需要改的字符数（增 / 删 / 替各算 1）。
库函数 `Distance(a, b string) int` 可直接调用。
