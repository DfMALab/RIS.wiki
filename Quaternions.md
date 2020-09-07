# [[Quaternions][Quaternions]]

```
q = 1 + ai + bj + ck
p = xi . yj . zk . ijk 
q**-1 = 1 + (-a)i + (-b)j + (-c)k

f(p) = q . p . q**-1
```
```
q = cos(α) + sin(α) (1 + ai + bj + ck)
p = i . j . k . ijk 
q**-1 = cos(β) + sin(β) (1 + (-a)i + (-b)j + (-c)k)

f(p) = q . p . q**-1
```
```
(1 + ai + bj + ck)(xi + yj + zk)(1 + (-a)i + (-b)j + (-c)k) // q . 3D Point . q**-1
```
[Quaternions]: https://en.wikipedia.org/wiki/Quaternion