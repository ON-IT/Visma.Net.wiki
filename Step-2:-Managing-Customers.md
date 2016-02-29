## List all customers 

You can fetch all customers by using the `AllAsyncTask` method. This will download all the customers using a buffer and return them when they are all downloaded.

```cs
var allCustomers = await vismaNet.Customers.AllAsyncTask()
foreach(var customer in allCustomers){
  Console.WriteLine("{0}: {1}", customer.customerCd, customer.name);
}
```

Alternatively you can use the function `GetEnumerable` which will stream the results as soon as it starts receiving it. Note that this function is not async.

```cs
var customers = vismaNet.Customers.GetEnumerable();
foreach (var customer in customers)
{
    Console.WriteLine($"{customer.number}: {customer.name}");
}
```

## Get a specific customer
```cs
var customer = await vismaNet.Customers.GetAsyncTask("10000171");
Console.WriteLine($"Customer name: {customer.name}");
```

## Create a new customer
```cs
var newCustomer = new Customer { name = "John Smith" };
var createdCustomer = await vismaNet.Customers.AddAsyncTask(newCustomer);
Console.WriteLine($"New customer created with number: {createdCustomer.number}");
```

## Update an existing customer

```cs
var customer = await vismaNet.Customers.GetAsyncTask("10000171");
customer.name = "Name is updated";
customer.accountReference = "New account reference here";
await vismaNet.Customers.UpdateAsyncTask(customer);
```

[Continue to Customer Invoices](CustomerInvoices)