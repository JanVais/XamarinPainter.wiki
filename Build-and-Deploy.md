In order to create a new version you must first build the project locally with Visual Studio. After the build has succeeded you can run `nuget pack XamarinPainter.nuspec` and `nuget pack XamarinPainter.Forms.nuspec` to create the two packages that can be used in your project

In case you don't have nuget installed you can download it from here https://docs.microsoft.com/en-us/nuget/install-nuget-client-tools

Deployment can be done by simply uploading a new build on https://nuget.org/