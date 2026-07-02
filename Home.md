Welcome to the CS690-FinalProject wiki!

# Project Scenario
## A Day in the Life of Mia
**MORNING**

Mia opens a small hair salon. A customer calls asking for a haircut and color appointment, but Mia is not sure which stylists are available for a long service. “Appointments need to match stylist availability and service duration,” she thinks.

**LATE MORNING**

A stylist tells Mia they can do haircuts but not color treatments. Mia realizes she needs to match customers with stylists based on service skills. “Not every stylist should be assigned to every service,” she says.

**LUNCH**

A customer arrives for highlights, but the salon is almost out of toner. Mia checks the supply cabinet and finds the inventory list is outdated. “Supplies should be checked before confirming color services,” she thinks.

**AFTERNOON**

A customer asks whether they still have a prepaid package for three blowouts. Mia searches through old notes and cannot find a clear answer. “Prepaid service balances need to be tracked,” she says.

**EVENING**

Before closing, Mia reviews the day. Stylist availability was unclear, one service needed special skills, toner inventory was low, and a prepaid balance was hard to find. “We need a simple way to manage appointments, stylists, services, supplies, and prepaid packages,” she thinks.
 


# Business Requirement
This project creates a simple, centralized system for Mia to manage appointments, stylists, services, supplies, and prepaid packages at her hair salon. This will help improve efficiency of the team, customer experience and the business development of the salon.

# Use Cases

## UC1: Book an Appointment
Mia books a service appointment for a customer, matching stylist availability, skills, and service duration.

**Functional Requirements**

[*  **FR1:** Check stylist availability.](https://github.com/graceyu23/CS690-FinalProject/issues/1#issue-4769399443)

[*  **FR2:** Confirm or suggest appointment time.](https://github.com/graceyu23/CS690-FinalProject/issues/2#issue-4769429003)

[*  **FR3:** Add the appointment and update the salon's schedule.](https://github.com/graceyu23/CS690-FinalProject/issues/3#issue-4769704832)

[*  **FR4:** Remove an appointment.](https://github.com/graceyu23/CS690-FinalProject/issues/4#issue-4769722674)

[*  **FR5:** Change appointment details, including time and service types.](https://github.com/graceyu23/CS690-FinalProject/issues/5#issue-4769733055)

[*  **FR6:** Display customer information and prepaid package balance.](https://github.com/graceyu23/CS690-FinalProject/issues/6#issue-4769741225)

**Non-Functional Requirements:**

[* **NFR1:** Authorized access only](https://github.com/graceyu23/CS690-FinalProject/issues/7#issue-4773412128)

## UC2: Manage Stylists
Mia adds, removes, updates, and views stylist information to ensure accurate scheduling and skill-based appointment matching.


**Functional Requirements**

[* **FR1:** Add stylist information](https://github.com/graceyu23/CS690-FinalProject/issues/8#issue-4773422436)

[* **FR2:** Set a stylist as inactive.](https://github.com/graceyu23/CS690-FinalProject/issues/9#issue-4773454986)

[* **FR3:** Change stylist information.](https://github.com/graceyu23/CS690-FinalProject/issues/10#issue-4773461063)

[* **FR4:** Display stylist information.](https://github.com/graceyu23/CS690-FinalProject/issues/11#issue-4773466987)

**Non-Functional Requirements:**

[* **NFR1:** Support up to 20 stylist profiles.](https://github.com/graceyu23/CS690-FinalProject/issues/12#issue-4773471636)


## UC3: Manage Inventory

Mia views current stock levels, receives low-stock warnings, and updates inventory when new supplies, such as toners, shampoos and conditioners, arrive to ensure service needs. 

**Functional Requirements:**

[* **FR1:** Display current inventory.](https://github.com/graceyu23/CS690-FinalProject/issues/13#issue-4773478202)

[* **FR2:** Send low-stock reminders.](https://github.com/graceyu23/CS690-FinalProject/issues/14#issue-4773480690)

[* **FR3:** Update inventory when new supplies are added.](https://github.com/graceyu23/CS690-FinalProject/issues/15#issue-4773483834)

[* **FR4:** Add a new type of supply.](https://github.com/graceyu23/CS690-FinalProject/issues/18#issue-4773541261)

**Non-Functional Requirements:**

[* **NFR1:** Set custom low-stock thresholds.](https://github.com/graceyu23/CS690-FinalProject/issues/16#issue-4773503225)

## UC4: Manage Prepaid Packages
Mia adds customer information, views customer details, updates prepaid balances after each appointment, and receives reminders when a customer's balance falls below $50 to encourage renewals and improve customer retention.

**Functional Requirements:**

[* **FR1:** Add customer information.](https://github.com/graceyu23/CS690-FinalProject/issues/17#issue-4773531610)

[* **FR2:** Display customer information.](https://github.com/graceyu23/CS690-FinalProject/issues/19#issue-4773546659)

[* **FR3:** Update customer balance.](https://github.com/graceyu23/CS690-FinalProject/issues/20#issue-4773552015)

[* **FR4:** Save each update.](https://github.com/graceyu23/CS690-FinalProject/issues/21#issue-4773557612)

[* **FR5:** Send a low balance reminder.](https://github.com/graceyu23/CS690-FinalProject/issues/22#issue-4773561366)

**Non-Functional Requirements:**

[* **NFR1:** Set a custom low-balance threshold.](https://github.com/graceyu23/CS690-FinalProject/issues/23#issue-4773571549)
[* **NFR2:** Display a customer's prepaid balance during appointment booking.](https://github.com/graceyu23/CS690-FinalProject/issues/24#issue-4773580015)

## UC5: Manage Service Offerings
Mia manages the salon's service menu, including service names, descriptions, durations, prices, and required stylist skill levels to ensure accurate appointment scheduling and pricing.

**Functional Requirements:**

* [FR1: Add a new service to the service menu.](https://github.com/graceyu23/CS690-FinalProject/issues/25#issue-4781845348)

* [FR2: Remove a service from the service menu.](https://github.com/graceyu23/CS690-FinalProject/issues/26#issue-4781849301)

* [FR3: Update service details (name, description, duration, price, required skill level).](https://github.com/graceyu23/CS690-FinalProject/issues/27#issue-4781851483)

* [FR4: Display all available services.](https://github.com/graceyu23/CS690-FinalProject/issues/28#issue-4781857087)

* [FR5: Display services filtered by stylist skill level.](https://github.com/graceyu23/CS690-FinalProject/issues/29#issue-4781860633)

* [FR6: Associate required supplies with each service.](link)

**Non-Functional Requirements:**
* [NFR1: Service duration and pricing changes must be reflected in future appointments only.](https://github.com/graceyu23/CS690-FinalProject/issues/30#issue-4781867884)

# Constraints

User Interface: The UI will be console-based (Command Line Interface).
The project must be built using the latest version of .NET (currently .NET 10).

# Prototype
<img width="1429" height="622" alt="image" src="https://github.com/user-attachments/assets/5b7a6d48-ae40-447c-84a3-c6771ceae86a" />

# Prioritization

## High Priority  
These features enable the salon's primary revenue-generating activities (booking appointments), manage the core business entities (stylists, services, customers), and ensure critical operational visibility (inventory). Without these, the system cannot function as intended.

UC1 - Book an Appointment:
FR1: Check stylist availability.
FR2: Confirm or suggest appointment time.
FR3: Add the appointment and update the salon's schedule.
FR4: Remove an appointment.
FR5: Change appointment details, including time and service types.
NFR1: Authorized access only.

UC2 - Manage Stylists:
FR1: Add stylist information.
FR2: Set a stylist as inactive.
FR3: Change stylist information.

UC3 Manage Inventory:
FR1: Display current inventory.
FR2: Send low-stock reminders.
FR3: Update inventory when new supplies are added.

UC4 Manage Prepaid Packages:
FR1: Add customer information.
FR2: Display customer information.
FR3: Update customer prepaid balance.
FR4: Save each update.

UC5 Manage Service Offerings:
FR1: Add a new service to the service menu.
FR2: Remove a service from the service menu.
FR4: Display all available services.
FR5: Display services filtered by stylist skill level.
NFR1: Service duration and pricing changes must be reflected in future appointments only.

## Medium Priority 
These features add polish, improve user experience, and handle edge cases. While they are important for a complete system, the core business operations can continue without them initially They are the next layer of development after the high-priority items are stable.

UC1 - Book an Appointment:
FR6: Display customer information and prepaid package balance.

UC2 - Manage Stylists:
FR4: Display stylist information.
NFR1: Support up to 20 stylist profiles.

UC3 - Manage Inventory:
FR4: Add a new type of supply.
NFR1: Set custom low-stock thresholds.

UC4 - Manage Prepaid Packages:
FR5: Send a low balance reminder.
NFR1: Set a custom low-balance threshold.
NFR2: Display a customer's prepaid balance during appointment booking.

UC5 - Manage Service Offerings:
FR3: Update service details (name, description, duration, price, required skill level).
FR6: Associate required supplies with each service.

[# Domain Model](https://github.com/graceyu23/CS690-FinalProject/wiki/Domain-Model)

[# Activity Diagram](https://github.com/graceyu23/CS690-FinalProject/wiki/Activity-Diagram)

[# UI Design](https://github.com/graceyu23/CS690-FinalProject/wiki/UI-Design)

[# Architecture Design](https://github.com/graceyu23/CS690-FinalProject/wiki/Architecture-Design)
