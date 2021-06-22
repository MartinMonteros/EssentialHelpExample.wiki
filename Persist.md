It offers the function of keeping any type of information available for a specific time, saving use of processing in the web server or database.


`...
    <section name="EssentialHelper" type="EssentialHelpMVC.Configuration.EssentialConfiguration" />
  </configSections>
  <EssentialHelper>
    <library uniquename="EssentialHelper:Persist" >
      <settings>
        <setting type="Profile" name="PersistByAnHour"  duration="1" durationType ="years" storageLocation="Server" persistByParam ="ValueFilter" persistByCustom="custom"/>
      </settings>
    </library>
  </EssentialHelper>`