### Create a new token and list available companies
```cs
var token = await VismaNet.GetTokenAsyncTask("test@visma.com", "superMegaSecret!");
var contexts = await VismaNet.GetContextsForToken(token);
foreach (var ctx in contexts)
{
    Console.WriteLine($"{ctx.name}: {ctx.id}");
}
```

### Create a new connection with a known token and context
```cs
var companyId = 100000;
var token = "2d576ad3-5fbe-b7e6-1ce2-0fb41c530187";
var vismaNet = new VismaNet(companyId, token);
```

### Create a new connection with a known context, email and password
Note that this will call GetTokenAsyncTask under the covers, so it's better that you create a token to pass inn 
```cs
var companyId = 100000;
var email = "test@visma.com";
var pwd = "superMegaSecret!";
var vismaNet = new VismaNet(companyId, email, pwd);
```