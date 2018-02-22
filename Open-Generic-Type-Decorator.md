```csharp
var services = new ServiceCollection()
    .AddDecorator(typeof(IWriter<>))
        .Add(typeof(StringWriter<>), typeof(TypeNameWriter<>), typeof(DatetimeWriter<>))
    .Services;

var provider = servives.BuildServiceProvider();
var writer = provider.GetService<IDecorator<IWriter<TextWriter>>>().Value;

```
如果您的裝飾類別存在其他參數，請記得將參數一併注入DI容器中