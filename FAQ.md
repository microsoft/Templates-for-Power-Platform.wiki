### Why do we use the `processCanvasApps` flag used when downloading the latest changes?

GIT tracks changes to text-based files. Performing a diff on an `.msapp` file is not supported, therefore we unpack those files using the [PAC CLI](https://github.com/MicrosoftDocs/power-platform/blob/main/power-platform/developer/cli/introduction.md) so that all changes are tracked and easily viewable on GitHub.


### Connection references entities missing during import of unmanaged solution.

Look at the flow that depends on that `connectionreference`'s overview page. 
Click on Owners > Edit. 
Scroll down to `Embedded connection references` and remove all items under the `Other connection references` section. 

These connection references are not being used by your flow. 

### Seeing old dependencies when importing a solution?

The exported solution will contain the "live" version of your app. To promote your latest changes, you will need to go into the Solution Explorer > Select your app > Click the Ellipses > Details > Versions > Select the version you want to go along with the export.

### Dropdown Values or RFC Function Parameter Caching?

Power Platform will sometimes cache the results of a query to your SAP system. This can causes subsucent requests to not include the changes you've made in SAP. We have found turning the flow off and then back on forces a cache refresh.

----------------------------
Be cautious performing any of these actions.
