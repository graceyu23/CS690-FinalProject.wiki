**Customer Management System – Development Document**

This is a simple C# console app for managing customer data.

To run it, you need:
.NET SDK installed.
The source code (clone via Git).

## Files

Program.cs – Runs the menu and handles user input.

CustomerManager.cs – Stores data and does the work.


## Customer Class (in CustomerManager.cs)

Properties: Id, Name, Phone, Email, Balance.

## CustomerManager Methods
AddCustomer(...) – Adds a new customer.
DisplayAllCustomers() – Prints all customers.
DisplayCustomerById(id) – Prints one customer.
UpdateCustomerBalance(id, newBalance) – Updates balance.
Program.cs (Main)

## Program.cs 
Shows a menu in a loop.
Calls the right method based on user input (1–5).
Exit = option 5.

## Data Storage
Stored in memory (List<Customer>). Data is lost when the program closes.

## How to Run
`dotnet run`