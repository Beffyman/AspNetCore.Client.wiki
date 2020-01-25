# First Time Setup
**(This guide assumes you already have an AspNetCore WebApi project that you want to generate clients for)**

Create a .Net Standard library project inside the same solution as your AspNetCore project named like so: [ServerProjectName].Client  (not enforced).

Add *Beffyman.AspNetCore.Client.Generator* and *Beffyman.AspNetCore.Client* to your new clients project.

(Optionally may add *Beffyman.AspNetCore.Server* to the service project for attributes which effect generation)

(version may be different, please use the latest version)

``` xml
<ItemGroup>
	<PackageReference Include="Beffyman.AspNetCore.Client" Version="1.0.0" />
	<PackageReference Include="Beffyman.AspNetCore.Client.Generator" Version="1.0.0">
		<PrivateAssets>all</PrivateAssets>
		<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
	</PackageReference>
</ItemGroup>
```

You may also control the generator's output by using the following properties

[Project Properties](https://github.com/Beffyman/AspNetCore.Client/wiki/Project-Properties)

``` xml
<PropertyGroup>
    <GenerateClients>true</GenerateClients>
    <RouteToServiceProjectFolder>../TestWebApp</RouteToServiceProjectFolder>
    <ClientInterfaceName>TestWebAppClient</ClientInterfaceName>
	<RegisterName>TestWebApp</RegisterName>
    <UseValueTask>true</UseValueTask>
    <UseInternalClients>true</UseInternalClients>
    <ClientRouteConstraints>true</ClientRouteConstraints>
	<ErrorOnUnhandledCallback>true</ErrorOnUnhandledCallback>
    <MultipleFiles>false</MultipleFiles>
    <GenerateStaticRoutes>true</GenerateStaticRoutes>
	<GenerateClientRepository>true</GenerateClientRepository>
	<GenerateLazyClientRepository>true</GenerateLazyClientRepository>
    <RoutesNamespace>Routes</RoutesNamespace>
    <ClientNamespace>TestWebApp.Clients</ClientNamespace>
    <HubNamespace>TestWebApp.Hubs</HubNamespace>
    <AllowedNamespaces>$(AllowedNamespaces);TestWebApp.Contracts*;</AllowedNamespaces>
    <ExcludedNamespaces></ExcludedNamespaces>
</PropertyGroup>
```

Make sure that RouteToServiceProjectFolder is a relative route from the clients project into the same folder where the server's csproj is located.

Once you build your client project, you should have a Clients.cs file inside of your clients project.

The generator will look into the Controllers folder of the project and generate clients for the Controllers inside by using Roslyn to parse the files.
This means we pull all of the namespaces as well.

- MyService.csproj
  - Controllers
    - ValuesController.cs

The first thing you should do would be to add any namespaces from your server project that are required by the client project to the AllowedNamespaces property inside the Clients.csproj
This may require you to include projects depending on if you have contract projects that your service depends on.

``` c#
using TestWebApp.Contracts;

	[HttpGet("[action]/{id:int}")]
	[ProducesResponseType(typeof(TestWebApp.Contracts.MyFancyDto), StatusCodes.Status200OK)]
	public IActionResult FancyDtoReturn(int id)
	{
		return Ok(new TestWebApp.Contracts.MyFancyDto
		{
			Id = id,
			Collision = Guid.NewGuid(),
			Description = "Hello There",
			When = DateTime.UtcNow
		});
	}
```


There will also be namespaces that you don't want to include like internals for the Service project, you can exclude these namespaces from the generator with the ExcludedNamespaces property inside the Clients.csproj

``` xml
<ExcludedNamespaces>TestWebApp.Internal*;</ExcludedNamespaces>
```

Once you have made your modifications, you can run the build again to regenerate the Clients.cs



You should have a static method like so inside your Clients.cs

``` c#
public static IServiceCollection AddTestWebClients(this IServiceCollection services, Action<ClientConfiguration> configure)
```

This is used to register the clients and associated required services into your consuming app's IServiceCollection during the ConfigureServices part of your startup.

The registration will look something like this:

``` c#
//Tell the IServiceCollection to register the required services 
services.AddTestWebClients(config =>
{
	//Tells the clients what to use as the base url
	config.WithBaseAddress(Configuration.GetConnectionString("MyBackendApp"));

    //This will not automatically inject an HttpClient for you and assume one is already
    //config.UseExistingHttpClient()
    
    //This will enable the usage of a pooled HttpClient, unless UseExistingHttpClient is used
    //config.UseHttpClientFactory()
    
	//What if you had a protobuf consuming server?  Other serializers supported and an interface is provided!
	//config.WithProtobufBody();
	//config.UseProtobufSerlaizer();
	//config.UseProtobufDeserlaizer();
});
```




Although if you are using Blazor it would look more like this:

``` c#
var serviceProvider = new BrowserServiceProvider(services =>
{
	services.AddTestBlazorClients(config=>
	{
		config.UseJsonClientSerializer()
            .UseJsonClientDeserializer()
            .UseExistingHttpClient();
	});
});
```

Which is due to Blazor already injecting an HttpClient by default so we just need to tell the client config to not inject it's own.


You should be able to inject your Clients now and use them!

``` c#
private readonly IValuesClient _valuesClient;

public MyFancyService(IValuesClient valuesClient)
{
	_valuesClient = valuesClient;

}


public MyFancyDto MyFancyAction(int id)
{
	return _valuesClient.Get(id);
}

public async Task<MyFancyDto> MyFancyActionAsync(int id)
{
	return _valuesClient.GetAsync(id);
}
```