Welcome to the CS690-FinalProject wiki!

# Business Requirement
This project creates a simple, centralized system for Mia to manage appointments, stylists, services, supplies, and prepaid packages at her hair salon.

# Use Cases

## UC1: Book an Appointment
Mia books a service appointment for a customer, matching stylist availability, skills, and service duration.

**Functional Requirements**
[- **FR1:** Check stylist availability.](https://github.com/graceyu23/CS690-FinalProject/issues/1#issue-4769399443)

[- **FR2:** Confirm or suggest appointment time.](https://github.com/graceyu23/CS690-FinalProject/issues/2#issue-4769429003)

[- **FR3:** Add the appointment and update the salon's schedule.](https://github.com/graceyu23/CS690-FinalProject/issues/3#issue-4769704832)

[- **FR4:** Remove an appointment.](https://github.com/graceyu23/CS690-FinalProject/issues/4#issue-4769722674)

[- **FR5:** Change appointment details, including time and service types.](https://github.com/graceyu23/CS690-FinalProject/issues/5#issue-4769733055)

[- **FR6:** Display customer information and prepaid package balance(if any)]()

**Non-Functional Requirements:**
- **FR1:** Authorized access only

## UC2: Manage Stylists
Mia adds, removes, updates, and views stylist information to ensure accurate scheduling and skill-based appointment matching.

**Functional Requirements**
- **FR1:** Add stylist information, including name, staff ID, working hours/days, and skills.
- **FR2:** Remove a stylist.
- **FR3:** Change stylist information.
- **FR4:** Display stylist information.

**Non-Functional Requirements:**
- **FR1:** The system shall support up to 20 stylist profiles, including full-time and part-time ones


## UC3: Manage Inventory
Mia views current stock levels, receives low-stock warnings, and updates inventory when new supplies, such as toners, shampoos and conditioners, arrive to ensure service needs. 

**Functional Requirements:**
- **FR1:** Display current inventory.
- **FR2:** Send a reminder about low-stock supplies after each appointment is made.
- **FR3:** Update inventory when new supplies are added.

**Non-Functional Requirements:**
- **FR1:** The system shall allow Mia to set custom low-stock thresholds for each supply item.

## UC4: Manage Prepaid Packages
Mia adds customer information, views customer details, updates prepaid balances after each appointment, and receives reminders when a customer's balance falls below $50 to encourage renewals and improve customer retention.

**Functional Requirements:**
- **FR1:** Add customer information, including name and contact details.
- **FR2:** Display customer information.
- **FR4:** Update customer prepaid balance after each appointment.
- **FR5:** Save each update to a file under each customer's name
- **FR6:** Send a reminder when the customer's prepaid balance falls below a certain amount.

**Non-Functional Requirements:**
- **FR1:** The system shall allow Mia to set a custom low-balance threshold per customer or globally.
- **FR2:** The system shall display a customer's prepaid balance prominently during appointment booking so Mia can offer to deduct from it.

