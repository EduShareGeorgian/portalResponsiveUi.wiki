The nuget packages are not checked into the repository. As some of the packages we use have content that is required for testing and deployment, the 1st time you clone the repository you need to update those packages so the content is installed on the developer's machine.

1. Update-Package –reinstall AngularJS.core
1. Update-Package –reinstall jQuery
1. Update-Package -reinstall OfficeUIFabric
