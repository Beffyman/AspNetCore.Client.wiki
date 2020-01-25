# Project Properties

Example:

TestWebApp.Clients.csproj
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


## GenerateClients
  - Whether or not the generator should run on build.
  - Keeps the Clients.cs file from changing due to changes to the ServiceProject



## RouteToServiceProjectFolder
  - Path to the Asp.Net.Core project folder from the clients project's folder

- MyService
  - MyService.csproj
- MyService.Clients
  - MyService.Clients.csproj

RouteToServiceProjectFolder would be ../MyService in this case



## ClientInterfaceName
  - Name used for the base interface of all clients generated
  - Name used for the wrapper class of the HttpClient
  - Not important unless you are using the interface for reflection

``` c#
	public interface ITestWebAppClient : IClient

	public interface IValuesClient : ITestWebAppClient

	public class ValuesClient : IValuesClient
	{
		protected readonly ITestWebAppClientWrapper Client;
		protected readonly IHttpOverride HttpOverride;
		protected readonly IHttpSerializer Serializer;
		protected readonly IHttpRequestModifier Modifier;
		public ValuesClient(ITestWebAppClientWrapper param_client, Func<ITestWebAppClient, IHttpOverride> param_httpoverride, Func<ITestWebAppClient, IHttpSerializer> param_serializer, Func<ITestWebAppClient, IHttpRequestModifier> param_modifier)
		{
			Client = param_client;
			HttpOverride = param_httpoverride(this);
			Serializer = param_serializer(this);
			Modifier = param_modifier(this);
		}
	}
```



## RegisterName
- Controls the name of the method that will be used to register the clients into your DI framework

```c#
public static IServiceCollection AddTestWebClients(this IServiceCollection services, Action<ClientConfiguration> configure)
```




## RegisterName
- Name used for the generated IServiceCollection extension method
  - Add[TestWeb]Clients, where TestWeb is RegisterName



## [UseValueTask](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/async-return-types#generalized-async-return-types-and-valuetaskt)
  - Use ValueTask`<T>` instead of Task`<T>`, only applies to tasks that have a return type.

``` c#
ValueTask<string> GetAsync(...);
```
vs 
``` c#
Task<string> GetAsync(...);
```



## UseInternalClients
Generates the client implementations with internal instead of public.  Makes sure people aren't manually instantiating them instead of using DI with the interfaces.



## ClientRouteConstraint
Generates simple checks inside the client to verify that the parameters meet the route constraints before making an http call.



## ErrorOnUnhandledCallback
Generates a boolean that will keep track if any Callback was used, if not it will throw an InvalidOperationException before the method returns.  This is used to make sure that you are handling the request in some way and not letting potential errors slip through.



## MultipleFiles
Generates multiple files for the different sections of the clients file.  Not very good at separating individual clients yet though (WIP).



## GenerateStaticRoutes
- Generates a static class which contains methods which can be used to generate the routes for client endpoints.
- Use cases for these can be if you can't inject the clients for whatever reason and can hit them by using these routes


## GenerateClientRepository
- Enables generation of a injectable interface that contains all clients within it's version/namespace.
- This will segment versioned controllers, the V1 repository will only contain V1 controllers/endpoints


## GenerateLazyClientRepository
- This switches the client injections for the repositories to a lazy pattern where it puts less overhead on the Dependency Injection of the repository if you aren't using all the clients it provides.


## RoutesNamespace
- Namespace to be used for the generated static API routes inside Clients.cs



## ClientNamespace
- Namespace to be used for the generated API Controller clients inside Clients.cs



## HubNamespace
- Namespace to be used for the generated SignalR Hubs inside Clients.cs



## AllowedNamespaces
  - Separated by Colons
  - Namespaces allowed to be pulled from Controllers that the generator is pulling the data from.
  - Allows wildcards


The following allows for `TestWebApp.Contracts*` to be included inside the Clients.cs
``` xml
<AllowedNamespaces>$(AllowedNamespaces);TestWebApp.Contracts*;</AllowedNamespaces>
```



## ExcludedNamespaces
  - Separated by Colons
  - Namespaces that will NOT be pulled from Controllers
  - Allows wildcards


The following removes `TestWebApp.Internal*` from the Clients.cs
``` xml
<ExcludedNamespaces>TestWebApp.Internal*;</ExcludedNamespaces>
```
