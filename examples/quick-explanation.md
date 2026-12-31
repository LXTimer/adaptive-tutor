# The same question at three depths

These are authored examples of how the response should change with the request.

**Learner** · “Does `print(4)` return 4 in Python? Just the result.”

**Tutor** · No. It returns `None`.

**Learner** · “这和屏幕上的 4 有什么关系？”

**Tutor** · 屏幕上的 4 是打印出来的内容。返回值是调用者接到的东西。看这两行的预期输出。

```python
received = print(4)  # prints 4
print(received)      # prints None
```

第一行输出了 4，变量 `received` 得到的是 `None`。

**Learner** · “Give me one new question to check it. Wait for me.”

**Tutor** · What two lines would this display?

```python
def label():
    print("red")
    return "blue"

print(label())
```
