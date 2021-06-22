> # Description
It offers the function of keeping any type of information available for a specific time, saving use of processing in the web server or database.
 
 
***

> # First Steps
## Configuration
After having downloaded the nuget through Manage Nuget Package or CLI.
You must declare its use within the webconfig.

```
<!--previous code-->     
<section name="EssentialHelper" type="EssentialHelpMVC.Configuration.EssentialConfiguration" />
  </configSections>
  <EssentialHelper>
    <library uniquename="EssentialHelper:Persist" >
      <settings>
        <setting type="Profile" name="PersistByAnHour"  duration="1" durationType ="hours" storageLocation="Server" persistByParam ="ValueFilter" persistByCustom="custom"/>
      </settings>
    </library>
  </EssentialHelper>
```
## Implementation
```
[Persist(name: "PersistByAnHour")]
public JsonResult Ajax_Test()
{
    var list = new string[] { "First", "Second", "Third" };;
    return Json(list, JsonRequestBehavior.AllowGet);
}
```
``` 
[Persist(name:"PersistByAnHour", PersistByParam: "id")]
public ActionResult Test(int id)
{
  /// Code
  return View ();
}
```
***

