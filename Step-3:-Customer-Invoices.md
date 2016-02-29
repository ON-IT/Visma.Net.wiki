## Get all invoices for a customer

```cs
var invoices = await vismaNet.CustomerInvoices.ForCustomerAsyncTask("10000171");
Console.WriteLine($"Number of invoices: {invoices.Count}");
foreach (var invoice in invoices)
{
    Console.WriteLine($"Order #{invoice.referenceNumber} ({invoice.invoiceLines.Count} lines)");
    foreach (var invoiceLine in invoice.invoiceLines)
    {
        Console.WriteLine("\t{0}x{1} ({2:C})", invoiceLine.quantity, invoiceLine.inventoryNumber, invoiceLine.amount);
    }
}
```

## Create a new customer invoice
```cs
var invoice = new CustomerInvoice
{
    // This customer must exist in Visma.net
    customerNumber = "10000171"
};

// Add an article with article number 1007SP1. Default quantity is 1.
invoice.Add("1007SP1");

// Add a line with more attributes
var invoiceLine = new CustomerInvoiceLine
{
    quantity = 10,
    description = "Example description for 1007SP3",
    unitPriceInCurrency = 250,
    inventoryNumber = "1007SP3"
};

// Set subaccount for the given line. Index equals ID in Visma.net. All IDs have to be set in order for VismaNet to recognize them.
invoiceLine.subaccount[1] = "01";
invoiceLine.subaccount[2] = "100000";
invoiceLine.subaccount[3] = "10000";
invoiceLine.subaccount[4] = "000";
invoice.Add(invoiceLine);

// Send the order to Visma.net and store the created invoice in response.
var response = await vismaNet.CustomerInvoices.AddAsyncTask(invoice);

// response will now contain all the information added to the invoice by Visma.net.
// so we can print the created invoice number to screen
Console.WriteLine($"Created order {response.referenceNumber}");
```