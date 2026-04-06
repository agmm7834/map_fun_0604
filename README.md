# Python'da `map()`

`map()` — ro'yxatdagi har bir elementga bitta funksiya qo'llaydi.

```python
map(funksiya, iterable)
```

---

## Oddiy misol

```python
sonlar = [1, 2, 3, 4, 5]

kvadratlar = list(map(lambda x: x**2, sonlar))
print(kvadratlar)
# [1, 4, 9, 16, 25]
```

`map()` o'zi **iterator** qaytaradi — `list()` ga solib ro'yxatga aylantiramiz.

---

## Funksiya bilan ishlatish

```python
def ikkilashtir(x):
    return x * 2

sonlar = [3, 5, 7, 9]
print(list(map(ikkilashtir, sonlar)))
# [6, 10, 14, 18]
```

---

## Satrlar bilan

```python
ismlar = ["ali", "vali", "malika"]
print(list(map(str.upper, ismlar)))
# ['ALI', 'VALI', 'MALIKA']

sonlar_str = ["1", "2", "3", "4"]
print(list(map(int, sonlar_str)))
# [1, 2, 3, 4]
```

---

## Ikki ro'yxat bilan

```python
a = [1, 2, 3]
b = [10, 20, 30]

print(list(map(lambda x, y: x + y, a, b)))
# [11, 22, 33]
```

---

## map() vs list comprehension

Ikkalasi ham bir xil natija beradi — qaysi birini ishlatish sizga bog'liq:

```python
sonlar = [1, 2, 3, 4, 5]

# map bilan
natija1 = list(map(lambda x: x**2, sonlar))

# list comprehension bilan
natija2 = [x**2 for x in sonlar]

print(natija1)  # [1, 4, 9, 16, 25]
print(natija2)  # [1, 4, 9, 16, 25]
```

Odatda `lambda` kerak bo'lsa — **list comprehension** o'qishga qulay. Tayyor funksiya bo'lsa — **map()** qisqaroq.
