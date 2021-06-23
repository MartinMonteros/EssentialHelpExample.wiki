## Description
EssentialHelpMVC library extends functionality on how to manage time in a simpler way.

***
## Extensions
### CompareDates

Compare two dates and calculate the time between the dates.

````
var tomorrow = DateTime.Now.AddDays(1);
var dateSpan = DateTimeSpan.CompareDates(DateTime.Now, tomorrow);
Console.WriteLine("Years: " + dateSpan.Years);
Console.WriteLine("Months: " + dateSpan.Months);
````