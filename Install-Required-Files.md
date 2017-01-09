The angular, jQuery and OfficeUI fabric files aren't checked into the Git repository. When you clone the repository, these files won’t be included in the project. 

When the project is compiled, it only downloads/restores these  files to the “packages” folder and won’t add them to your project. More information on this issue can be found [here](nuget pacakge manager in visual studio 2015 doesn't restore javascript files) . 

The work-around is to update the packages from Package Manager console in Visual Studio. 

1. **Update-Package –reinstall AngularJS.core**
1. **Update-Package –reinstall jQuery**
1. **Update-Package -reinstall OfficeUIFabric**

This will add the required javascript and css files to the project.
