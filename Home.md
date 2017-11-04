Why this application uses .NET Framework but not .NET Core?

Because I observed [the issue](https://redd.it/4b9r2u) only in Windows 10, which has pre-installed .NET Framework 4.6, so supporting only Windows is enough at this moment. Also, in .NET Core, a window-less application requires
 - the application to be self-contained application, which has large size. For this application, self-contained application has approximately 70 MB, whereas .NET Framework application has 170 KB.
 - a tricky post build process. (See [c# - Is it possible to run .NET Core console application silently (hide console window)? - Stack Overflow](https://stackoverflow.com/questions/38776695/is-it-possible-to-run-net-core-console-application-silently-hide-console-windo)). On the other hand, in .NET Framework, just specifying "Window Application" in "Output type:" in the project's Property is enough.

I hope that these problems will be resolved in the future.