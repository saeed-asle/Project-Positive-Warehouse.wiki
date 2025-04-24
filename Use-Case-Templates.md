## **Use Case Name: Login** ## 
**Brief Description:** 
Display a prompt for the manager to input his password and username. Display an error message if the input is wrong. Access the management interface if the input is correct.

**Actors:** 
Manager, DataBase

**Pre-conditions:** 
The Manager has navigated to the login display.

**Basic Flow:** 
1. A page is displayed with a prompt requesting an input for the manager username and password.
2. The manager inputs the password, username and clicks the login button
3. The login request is then sent to the server for authentication.
4. Manager login confirmed.
5. Page gets transferred to management interface page.

**Alternate Flows:** X

**Exception Flows:**  
Incorrect username or password.
a. Prompt the manager with a message saying the password or the username are incorrect.
b. Return to step 1 in the basic flow

**Post Conditions:** 
The manager is logged in and is viewing the management interface home page.


## Use Case Name: View Orders ## 

**Brief Description:** 
Allows the manager to view the orders associated with the warehouse.

**Actors:** 
Manager, DataBase

**Pre-conditions:** 
The Manager is logged into the system.

**Basic Flow:** 
1. The manager navigates to the "View Orders" section of the management interface.
2. The system retrieves the current orders data from the database.
3. The system displays the borrow orders in chronological order, showing relevant details such as order ID, products & quantity, client's information, order date, and status.
4. The manager may search for a specific order by entering order details such as order ID, product name, client's information, status or order date.

**Alternate Flows:** X

**Exception Flows:** 
If there are no orders available: 
The system displays a message indicating that there are no orders currently.

**Post Conditions:** 
The manager has successfully viewed the orders.



## Use Case Name: View Inventory ## 

**Brief Description:** 
Allows the manager to view the current inventory about each product.

**Actors:**
Manager, Database

**Pre-conditions:** 
The manager is logged into the system.

**Basic Flow:**  
1. The manager navigates to the "View Inventory" section of the management interface.
2. a. The system retrieves the current inventory data from the database.
   b. The system displays the inventory products along with relevant details such as product name, quantity, category.
3. The manager may choose to:
   i. View more information about a specific inventory product such as a description and photos.
   ii. Search for a particular product in the inventory.


**Alternate Flows:** X

**Exception Flows:**
If there are no inventory products available: The system displays a message indicating that the inventory is currently empty.

**Post Conditions:**
The manager has successfully viewed the inventory.


## Use Case Name: Add Product ## 

**Brief Description:**
This use case describes the process of a manager adding a new product to the system's database.

**Actors:** 
Manager, Database.

**Pre-conditions:**
1. The manager is authenticated, logged-in and has access rights to add products to the system.
2. The system's database is accessible and ready to receive new product information.

**Basic Flow:**
1. The manager accesses the product management interface within the system.
2. The system presents a form or interface for entering product details, including name, description, quantity, category, product picture and any other relevant information.
3. The manager fills out the required fields and provides accurate product information.
4. The manager uploads any associated images or files related to the product, if applicable.
5. The manager submits the product information to the system.
6. The system validates the entered product details to ensure completeness and accuracy.
7. If the product already exists on the site, the system displays an error.
8. If the validation is successful, the system adds the new product to the database and updates all necessary queues.

**Alternate Flows:**  X

**Exception Flows:**
1. If the manager attempts to add a product with incomplete or invalid information:
   a. The system displays error messages indicating the missing or incorrect fields.
   b. The manager is prompted to correct the errors and resubmit the product information.
2. The system displays error when the product already exists in the system.
3. Display message when the product has been successfully added.

**Post Conditions:**
The new product has been successfully added to the system's database & the inventory is updated.


## Use Case Name: Remove Product ## 

**Brief Description:** This use case describes the process of a manager removing a product from the system's database.

**Actors:** Manager, Database.

**Pre-conditions:** 
1. The manager is authenticated, logged-in and has access rights to add products to the system.
2. The system's database is accessible.
3. The product exists in the system.

**Basic Flow:**
1. The manager accesses the product management interface within the system.
2. The system displays a list of products available for management.
3. The manager selects the option to remove a specific product.
4. The system prompts the manager to confirm the removal of the selected product.
5. The manager confirms the removal of the product.
6. The system updates the database to remove the selected product.
7. Any associated data or references to the removed product are also deleted as necessary.

**Alternate Flows:** X

**Exception Flows:**
1. If the manager attempts to remove a product that does not exist in the system:
The system displays an error message indicating that the product doesn’t exist.
2. display message when the product has been successfully removed.

**Post Conditions:**
1. The selected product has been successfully removed from the system's database.
2. Any associated data or references to the removed product have been appropriately deleted.


## Use Case Name: Edit Product ## 

**Brief Description:** This use case describes the process of updating the inventory of products in the system's database.

**Actors:** Manager, Database.

**Pre-conditions:**
1. The manager is authenticated, logged in, and has access rights to manage inventory.
2. The system's database is accessible and contains the products whose inventory needs to be updated.
3. The product that needs to be updated exists in the system.

**Basic Flow:**
1. The manager accesses the inventory management interface within the system.
2. The system displays a list of products available for inventory management.
3. The manager selects a product from the list to update its inventory.
4. The system presents a form or interface for the manager to enter the updated inventory count for the selected product.
5. The manager enters the new inventory count for the product.
6. The manager submits the updated inventory information to the system.
7. The system validates the entered inventory count to ensure it is valid and within acceptable limits.
8. If the validation is successful, the system updates the inventory count for the selected product in the database.
9. Any associated data or references to the updated inventory are also updated as necessary.

**Alternate Flows:** X

**Exception Flows:**
1. If the manager enters an invalid inventory count (e.g., negative value, non-numeric characters):
   a. The system displays an error message indicating the issue with the entered inventory count.
   b. The manager is prompted to correct the error and resubmit the inventory information.
2. If there are connectivity issues or database errors during the inventory update process:
   a. The system displays an error message indicating the issue.
   b. The manager may be prompted to try again later or contact technical support for assistance.

**Post Conditions:**
1. The inventory of the selected product has been successfully updated in the system's database.
2. Any associated data or references to the updated inventory have been appropriately updated.
3. The system database reflects the changes to the inventory, and it is now up-to-date.


## Use Case Name: Search Product ## 

**Brief Description:** This use case describes the process of a client searching a product, including verifying the product's availability.

**Actors:** Manager, Client, Database

**Pre-conditions:** product has to be exists.

**Basic Flow:** 
1. client searches for a product by entering keywords or selecting categories.
2. System displays a list of products matching the search criteria.
3. client selects a product from the list.
4. System verifies the availability of the selected product:
5. If the product is available, the flow continues.
6. If the product is not available, the system notifies the client.
7. System displays details of the selected product, including available quantity, description, and any additional information.

**Alternate Flows:** X

**Exception Flows:** If the selected product is not available, the system notifies the client.

**Post Conditions:** client has found a product.



## Use Case Name: View Product ## 

**Brief Description:** Describes the process of a client viewing details about a product in the system.

**Actors:** Manager, Client, Database

**Pre-conditions:** The product exists in the system's database.

**Basic Flow:**
1. The client navigates to the product viewing page.
2. The system retrieves the details of the product from the database.
3. The system displays the product details to the client, including its name, description, availability, and any other relevant information.
4. The client reviews the product details.

**Alternate Flows:** X

**Exception Flows:** X

**Post Conditions:** The client has successfully viewed the details of the product.



## Use Case Name: Create Order ## 

**Brief Description:** This use case describes the process of a client creating a new order to place, including providing valid data and borrowing for a maximum of two days.

**Actors:** Manager, Client, Database

**Pre-conditions:**
The client has navigated to the create order section. 

**Basic Flow:**
1. client specifies the borrowing date and time, ensuring that the return date is within two days from the borrowing date.
2. System validates borrowing date and time:
3. If any of the data is invalid, the system notifies the client.
4. If the return date is more than two days from the selected date, the system notifies the client.

**Alternate Flows:** X

**Exception Flows:** Data Validation Failure:
1. If any of the data provided by the client is invalid, the system notifies the client.
2. If the return date is more than two days from the selected date, the system notifies the client.

**Post Conditions:** Order is created successfully.


## Use Case Name: Add Product To Order ## 

**Brief Description:** This use case describes the process of a client adding a product to their order, including displaying the available quantity in stock and ensuring the product quantity is available for the selected date.

**Actors:** Manager, Client, Database

**Pre-conditions:** Client has started creating an order.

**Basic Flow:**
1. Client views the available products for borrowing.
2. Client selects a product.
3. System displays the available information + quantity of the selected product.
4. Client specifies the amount to borrow.
5. System checks if the specified quantity is available for the selected date:
6. If the specified quantity is not available for the selected date, system notifies the client.
7. If the specified quantity is available.
8. Client adding the product to the order.

**Alternate Flows:** X

**Exception Flows:** 
Quantity Not Available for Selected Date: If the specified quantity of the product is not available for the selected date, the system notifies.
Not enough Quantity from the selected product: If the specified quantity of the product is not available, the system notifies.

**Post Conditions:**
Product is added to the order.


## Use Case Name: Remove Product From Order ## 

**Brief Description:** This use case describes the process of a client removing a product from their order before confirming it.

**Actors:** Manager, Client, Database

**Pre-conditions:** client has started creating an order & client has products in their order.

**Basic Flow:**
1. Client views his current order.
2. Client selects a product to remove and its quantity.
3. System validates the product selection:
4. If legal quantity, the flows continue.
5. If not, the system notifies the client.

**Alternate Flows:** X

**Exception Flows:** If the client selected an illegal quantity to remove, the system notifies the client .

**Post Conditions:** Product is removed from the order.



## Use Case Name: Place Order ## 

**Brief Description:** This use case describes the process of a client placing an order from the storage site, including providing personal details.

**Actors:** Manager, Client, Database

**Pre-conditions:** Client has started creating an order & client has products in their order.

**Basic Flow:**
1. Client fills/provides personal details including name, phone number, address, mail and notes(when come to pick up the products he ordered).
2. Client confirms the order.
3. System validates the order and personal details.
4. If the product is a projector or Bidurit, the system initiates a payment of 50 shekels (each) - move to the payment page.
5. System updates the orders queue and inventory for the specified product type and amount.
6. System sends a mail confirmation to the client with borrowing details and return date.

**Alternate Flows:** X

**Exception Flows:**
Personal Details Validation Failure: If the personal details provided by the client are invalid, the system notifies the client and prompts for correct details.
Mail Notification Failure: If the mail notification fails to send, the system logs the failure and continues processing the order.
Display message when the order is placed successfully.

**Post Conditions:**
1. Order is placed successfully.
2. Orders queue and inventory are updated for the specified product type and amount.
3. Mail confirmation is sent to the client .




## Use Case Name: Edit Order ## 

**Brief Description:** This use case describes the process of the manager editing a client's order, including sending mail information to the client, updating the orders queue, and updating the inventory.

**Actors:** Manager, Client, Database

**Pre-conditions:**
1. Manager is authenticated and logged in.
2. Client has placed an order.

**Basic Flow:**
1. Manager accesses the list of orders.
2. Manager selects a client's order to edit.
3. System validates the order details:
4. If the order is valid and can be edited, the flow continues.
5. If the order cannot be edited (e.g., product is already taken at the specified date, not enough stock, product type does not exist) or order has already been picked up by the client, system notifies the Manager.
6. Manager edits the order details (e.g., changes product type, amount, or borrowing date).
7. System updates the orders queue and inventory for the edited order.
8. System sends an mail confirmation to the client with the updated borrowing details.

**Alternate Flows:** X

**Exception Flows:** 
Order Validation Failure: If the order cannot be edited due to invalid details or product is already taken on this date, the system notifies the manager.
display error if order doesn’t exist.
If the order cannot be edited due to a lack of product in stock or order has already been picked up by the client, the system notifies the manager.

**Post Conditions:**
1. Order is edited successfully.
2. Orders queue and inventory are updated for the edited order.
3. Mail confirmation is sent to the client.




## Use Case Name: Cancel Order ## 

**Brief Description:** This use case describes the process of a client canceling his order after placing it.

**Actors:** Manager, Client, Database

**Pre-conditions:** 
1. The order to be canceled exists in the system's database.
2. Manager logged into the system.
3. The client placed the order.

**Basic Flow:**
1. The manager navigates to the orders queue and finds the client’s order.
2. The system retrieves the details of the order from the database.
3. The system displays the order details to the client, including products, dates, and any relevant information.
4. The manager selects the option to cancel the order.
5. The system updates the database to mark the order as canceled.
6. The system updates inventory and order queue information.
7. The system sends a confirmation mail to the client that the order has been successfully canceled.

**Alternate Flows:** X

**Exception Flows:**
1. If the order does not exist in the database: The system displays an error message indicating that the order cannot be found.
2. Order has been successfully canceled.

**Post Conditions:**
1. The client’s order has successfully been canceled.
2. The system database reflects the canceled status of the order.
3. Any relevant inventory or queue information is updated accordingly.
4. The client gets an mail for canceling his order.


## Use Case Name: Payment With PayBox ## 

**Brief Description:** This use case describes the process of a client making a payment through PayBox.

**Actors:** Manager, Client, Database, PayBox DB

**Pre-conditions:** 
The client added a projector/bidurit to his order.
The client has initiated a payment process.
The system is integrated with PayBox for payment processing.

**Basic Flow:**
1. The client selects the products they wish to purchase and proceeds to checkout.
2. The system calculates the total amount to be paid.
3. The client scan the PayBox QR.
4. The system generates a payment request containing the total amount and sends it to PayBox.
5. PayBox processes the payment request securely using the client's chosen payment method (credit/debit card, PayPal, etc.).
6. PayBox communicates the payment status (success or failure) back to the system.
7. The system updates the order status in the database based on the payment status received from PayBox.
8. If the payment is successful, the system generates an invoice for the client's records.
9. The system sends a confirmation mail to the client with details of the transaction and the purchased products.

**Alternate Flows:** X

**Exception Flows:**
1. Payment Failure:
   a. If the payment fails (e.g., insufficient funds, declined transaction), PayBox communicates the failure status to the system.
   b. The system displays an error message to the client indicating the payment failure and prompts the client to try again or use a different payment method.
2. If the payment is successful, a mail will be send to the client.

**Post Conditions:**
1. The client has successfully completed the payment process through PayBox.
2. The order status and payment details are updated in the system's database.
3. If the payment is successful, the client receives a confirmation email with transaction details.



## Use Case Name: Donate ## 

**Brief Description:** This use case describes the process of a client making a donation through PayBox QR.

**Actors:** Manager, Client, Database, PayBox DB

**Pre-conditions:**
1. The QR code appears on the site.
2. The client has access to the donation feature within the system.
3. The system is integrated with PayBox QR for donation processing.

**Basic Flow:**
1. The client navigates to the donation section of the system.
2. The system presents the client with options to select the donation amount or enter a custom amount.
3. The client selects the desired donation amount or enters a custom amount.
4. The system displays a PayBox QR code containing the donation information, including the amount and donation recipient.
5. The client scans the PayBox QR code using their mobile device.
6. The PayBox app or web page opens, displaying the donation details.
7. The client confirms the donation within the PayBox interface.
8. PayBox processes the donation transaction securely.
9. The system receives confirmation of the donation transaction from PayBox.
10. The system updates the database to record the donation, including the amount, client details, and transaction ID.
11. The system sends a confirmation message to the client & manager acknowledging the successful donation.

**Alternate Flows:** X

**Exception Flows:** X

**Post Conditions:**
1. The client has successfully made a donation through PayBox QR.
2. The system database reflects the recorded donation transaction.
3. A confirmation message is sent to the client acknowledging the donation.







