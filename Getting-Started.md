Imposter can be installed from Nuget or Myget. Configure either Nuget or MyGet as your package source and install the package.

```
Install-Package Appify.FluentImposter.AspnetCore
```

Currently, the package supports AspnetCore projects only.

As a first step, Create a .Net Core console application and build the WebHost.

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

This will create a base Url for the imposters. 

### Create your first Imposter

Creating an Imposter is easy. Just create a class and implement ```IImposter``` interface.

For example, below imposter would stub the REST resource which creates a user.

```
 public class UserIdentityImposter: IImposter
 {
     public Imposter Build()
     {
         return new ImposterDefinition("CreateUserStub")
                 .StubsResource("users", HttpMethod.Post)
                 .When(r => r.Content.Contains("abc@xyz.com"))
                 .Then(new DummyResponseCreator())
                 .Build();
     }
 }
```

The Fluent Api helps to build an imposter easily. In this case, an imposter with name ```CreateUserStub``` is being built, which stubs a REST resource ```http://localhost:5000/users``` and accepts ```Post``` requests. 

You can define conditions when this imposter should be invoked. In this case, when the request body contains an email address ```abc@xyz.com``` then this imposter will be invoked and will respond with a fake response.

#### Creating fake response.

Fake responses are easy to create. Just Create a class and implement ```IResponseCreator``` interface as shown below.

```
internal class DummyResponseCreator : IResponseCreator
{
    public Response CreateResponse()
    {
        var userCreatedResponse = new DummyUserCreatedResponse()
                                  {
                                      Message = "User created successfully.",
                                      UserId = new Random().Next(Int32.MaxValue)
                                  };

         return new ResponseBuilder()
                .WithContent(userCreatedResponse, new JsonContentSerializer())
                .WithStatusCode(HttpStatusCode.Created)
                .Build();
     }
}
```

(Document is W.I.P)....
