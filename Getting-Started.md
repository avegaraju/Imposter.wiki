Imposter can be installed from Nuget or Myget. Configure either Nuget or MyGet as your package source and install the package.

```
Install-Package Appify.FluentImposter.AspnetCore
```

Currently, the package supports AspnetCore projects only.

As a first step, Create a .Net Core console application build the WebHost.

```
static void Main(string[] args)
{
    var host =  WebHost.CreateDefaultBuilder(args)
           .UseUrls("http://localhost:5000")
           .UseKestrel()
           .UseStartup<Startup>()
           .Build();

    host.Start();

    Console.ReadLine();
}
```

This will create a base Url for the imposters. Next step is to configure Imposters in the ```Startup``` file.