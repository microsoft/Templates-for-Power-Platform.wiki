### Why do we use the `processCanvasApps` flag used when downloading the latest changes?

GIT tracks changes to text-based files. Performing a diff on an `.msapp` file is not supported, therefore we unpack those files using the [pac cli](https://github.com/MicrosoftDocs/power-platform/blob/main/power-platform/developer/cli/introduction.md) so that all changes are tracked and easily viewable on GitHub.

