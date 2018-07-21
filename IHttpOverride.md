# HttpOverride

- Implementing a different IHttpOverride will allow you to potentially intercept requests before they go out to the service.
- A possible use for this is response caching



```c#
config.UseHttpOverride<MyHttpOverride>();
```