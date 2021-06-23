> # Description
It offers the function of keeping any type of information available for a specific time, saving use of processing in the web server or database.
 
 
***

> # First Steps
## Configuration
After having downloaded the nuget through Manage Nuget Package or CLI.

You must declare its use within the webconfig.

```
<!--previous code-->     
<section name="EssentialHelperMVC" type="EssentialHelpMVC.Configuration.EssentialConfiguration" />
  </configSections>
  <EssentialHelperMVC>
    <library uniquename="EssentialHelperMVC:Persist" >
      <settings>
        <setting type="Profile" name="PersistByAnHour"  duration="1" durationType ="hours" storageLocation="Server" persistByParam ="ValueFilter" persistByCustom="custom"/>
      </settings>
    </library>
  </EssentialHelperMVC>
```
## Implementation
It is advisable to implement it within methods that return a type of result such as:
* ActionResult
* JsonResult

There are currently two ways to implement Persist.
1. Using the attribute and indicating the parameters directly.
2. Using the attribute and calling a configuration profile from your application's webconfig.

Both ways use the same parameters, the only difference is the flexibility of using parameters from a configuration file.

```
[Persist(name: "PersistByAnHour")]
public JsonResult Ajax_Test()
{
    var list = new string[] { "First", "Second", "Third" };;
    return Json(list, JsonRequestBehavior.AllowGet);
}
```
``` 
[Persist(PersistByParam: "id", duration: 2 , durationType: DurationTypeEnum.Months, storageLocation: PersistLocationEnum.Server)]
public ActionResult Test(int id)
{
  /// Code
  return View ();
}
```
***
## Parameters
 #### Name 

It is the name of the profile that is sent to call from a configuration file.

 #### Type 

Type of configuration supported by EssentiaHelpLibrary.

```
public enum SettingsTypeEnum
{
    Profile
}
```

 #### Duration

Indicates the lifetime that the persistence will have for that specific resource.

 #### DurationType

Indicates the type of duration that the persistence will have for that specific resource.
```
public enum DurationTypeEnum
{
    Seconds,
    Minutes,
    Hours,
    Days,
    Weeks,
    Months,
    Years
}
```
 #### StorageLocation

Indicates the location where the persisted information will be stored.
```
public enum PersistLocationEnum
{
    Any,
    Client,
    Downstream,
    Server,
    None,
    ServerAndClient
}
```
 #### PersistByParam

Persist is capable of storing different information differentiating it by an input parameter.
 
 #### PersistByCustom

Not implemented yet.


## Extras

If you use the name parameter to call a configuration within the configuration file, you can in turn use the PersistByParam parameter that would rewrite the name of the parameter within the webconfig, in order to reuse the profile more than once in the configuration file.

`[Persist(name: "PersistForMonths", PersistByParam: "valueFilter")]`




