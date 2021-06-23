## Description
EssentialHelpMVC library extend the functionalities on the string type.

***
## Extensions
### RemoveBlankSpaces

Clean text strings that contain more than one space between words or spaces at the beginning or end.

```
var string = "Lorem   ipsum    dolor      sit       amet".RemoveBlankSpaces();

/// output result string: Lorem ipsum dolor sit amet
```
### ToTitleCase

Convert the first letter of each word to uppercase.

```
var string = "Lorem   ipsum    dolor      sit       amet".ToTitleCase();

/// output result string: Lorem   Ipsum    Dolor      Sit       Amet
```

### RemoveFirstCharacteres

Remove the first characters indicated, within the text string.

```
var string = "Lorem   ipsum    dolor      sit       amet".RemoveFirstCharacteres(5);

/// output result string:    ipsum    dolor      sit       amet
```

### RemoveLastCharacteres

Remove the last characters indicated, within the text string.

```
var string = "Lorem   ipsum    dolor      sit       amet".RemoveLastCharacteres(4);

/// output result string: Lorem   ipsum    dolor      sit       
```

### FormatPersonName

Formats a person's name, removing more than one space between words and making the first letter of each word capital.

```
var string = "Lorem   ipsum    dolor      sit       amet".FormatPersonName();

/// output result string: Lorem Ipsum Dolor Sit Amet     
```



***
