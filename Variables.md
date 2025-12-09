Variables are defined by adding `int name = value;` to your code.

There are quite a few operators already added, here is the full list
* Adding `int a = b + c;`
* Subtracting `int a = b - c;`
* Multiplying `int a = b * c;`
* Dividing (no decimals for now, estimated by flooring the number) `int a = b / c;`
* Shifting left, right and arithmetically right `int a = b << c;`, `int a = b >> c;`, `int a = b >>> c;`
Note that there will be more added soon

Variables are also already able to be changed by just doing `variable = newValue`

If the registers are full, all variables will be stored to ram. You can also manually change the threshold when the registers should be cleared by adding `saveRamThreshold(value)` to your code.

A simple example of all this in action here:

```py
saveRamThreshold(5)
int a = 10
int b = a / 5
int c = b * 10 << 1
```