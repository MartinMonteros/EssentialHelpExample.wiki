## Description
EssentialHelpMVC library extend the functionalities on the enumerable type.


***

## Extensions
### SplitEnumerable
Separate a list into small pieces as required.

```
void TestSplit()
{
    var list = new List<int>() { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
    var splitedList = list.SplitEnumerable(3);
    foreach (var item in splitedList )
    {
       ///code
    }
}
```

***

