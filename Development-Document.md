
This is a simple C# console app for managing customer data and service offerings.

To run it, you need:
.NET SDK installed.
The source code (clone via Git).

## Files

Program.cs – Serves as the application entry point, managing the console menu and directing user input to the appropriate managers.

CustomerManager.cs – Handles all customer-related operations, including adding, displaying, and updating customer balances.

ServiceOfferings.cs – Defines the Service data model with key attributes such as ServiceId, ServiceName, Duration, Price, and 
ProductsRequired.


## Customer Class (in CustomerManager.cs)

Properties: Id, Name, Phone, Email, Balance.

## CustomerManager Methods

AddCustomer(...) – Adds a new customer.

DisplayAllCustomers() – Prints all customers.

DisplayCustomerById(id) – Prints one customer.

UpdateCustomerBalance(id, newBalance) – Updates balance.

Program.cs (Main)

## Service Class (ServiceOffering.cs)

Propterties: Id, Name, Duration, Price, Products Required.

## ServiceManager Methods

AddService(name, duration, price, products) - Adds a new service and returns the created Service object.

RemoveService(id) – Deletes a service by its ServiceId.

UpdateServiceDetails(id, newName, newDuration, newPrice, newProducts) – Updates an existing service’s details.

DisplayAllServices() – Prints all services in a formatted list.


## Program.cs 
Shows a menu in a loop.
Calls the right method based on user input (1–6).
Exit = option 9.

## Data Storage
Stored in memory and data is lost when the program closes.

## How to Run
`dotnet run`