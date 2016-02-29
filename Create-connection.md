### Create a new token and list available companies
```cs
    var token = await VismaNet.GetTokenAsyncTask("test@visma.com", "superMegaSecret!");
    var contexts = await VismaNet.GetContextsForToken(token);
    foreach (var ctx in contexts)
    {
        Console.WriteLine($"{ctx.name}: {ctx.id}");
    }
```