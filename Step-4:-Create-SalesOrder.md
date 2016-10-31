```c#
var order = new SalesOrder
{
    customer = "10001"
};
order.Add(new SalesOrderLine
{
    inventory = "2",
    quantity = 5,
    lineDescription = "Beskrivelse på linjenivå",
    unitPrice = 500
});
                    
await vismaNet.SalesOrder.AddAsyncTask(order);
```