<table>
  <thead>
    <tr>
      <th>Test ID</th>
      <th>Test description</th>
      <th>Pre Condition</th>
      <th>Test Steps</th>
      <th>Test Data (inputs)</th>
      <th>Expected Results</th>
      <th>Actual results</th>
      <th>Pass / Fail</th>
    </tr>
  </thead>
  <tbody>
    <!-- Test Case 1 -->
    <tr>
      <td>1</td>
      <td>Login with correct details</td>
      <td>Manager has navigated to login page</td>
      <td>1. Enter username and password<br>2. Click login button</td>
      <td>Username: admin<br>Password: admin123</td>
      <td>Manager is redirected to management interface</td>
      <td>Manager logged-in and redirected to management interface</td>
      <td>Pass</td>
    </tr>
    <!-- Test Case 2 -->
   <tr>
      <td>2</td>
      <td>Edit product</td>
      <td>Manager is logged in</td>
      <td>1. Navigate to inventory management interface<br>2. Select product to edit<br>3. Update inventory details<br>4. Submit changes</td>
      <td>Product Name: <br>New Quantity: <br>New Description: <br> New Image: <br> Is need to be paid: </td>
      <td>Product details are updated in the inventory and database is updated</td>
      <td></td>
      <td>Pass </td>
    </tr>
    <!-- Test Case 3 -->
    <tr>
      <td>3</td>
      <td>View orders in system</td>
      <td>Manager is logged-in</td>
      <td>1. Navigate to "View Orders" interface</td>
      <td>No data</td>
      <td>Orders are displayed in chronological order according to their placed date</td>
      <td></td>
      <td>Pass </td>
    </tr>
    <!-- Test Case 4 -->
    <tr>
      <td>4</td>
      <td>View inventory</td>
      <td>Manager is logged-in</td>
      <td>1. Navigate to "View Inventory" interface</td>
      <td>No data</td>
      <td>Inventory products are displayed with details (name, quantity, description, catagory, image, Is_payed_product)</td>
      <td></td>
      <td>Pass </td>
    </tr>
    <!-- Test Case 5 -->
    <tr>
      <td>5</td>
      <td>Add new product to the system</td>
      <td>Manager is logged in</td>
      <td>1. click on "Add product" button and navigate to the add product interface<br>2. Fill in the product details<br>3. click on "Add"</td>
      <td>Product Name: <br>Description: <br>Quantity: <br>Category: <br>Image: <br>Is_payed_product: </td>
      <td>Product is added to the inventory and database is updated</td>
      <td></td>
      <td>Pass</td>
    </tr>
    <!-- Test Case 6 -->
    <tr>
      <td>6</td>
      <td>Remove product from the system</td>
      <td>Manager is logged-in</td>
      <td>1. Navigate to "View Inventory" interface<br>2. Select product to remove<br>3. Confirm removal</td>
      <td>No data</td>
      <td>Product is removed from the inventory and database is updated</td>
      <td></td>
      <td>Pass</td>
    </tr>
    <!-- Test Case 7 -->
    <tr>
      <td>7</td>
      <td>Create order</td>
      <td>Client has clicked on "Create order" button</td>
      <td>1. Enter the date you want to borrow/get the items <br>2. Submit order creation</td>
      <td>1. Borrowing Date: </td>
      <td>Order is created and the client can start adding products to his order</td>
      <td></td>
      <td>Pass </td>
    </tr>
    <!-- Test Case 8 -->
    <tr>
      <td>8</td>
      <td>Place order</td>
      <td>Client has created an order</td>
      <td>1. Select & add products (and quantity of each) to order<br>2. Go to checkout when finished<br>3. Fill personal details for the order<br>4. Submit order</td>
      <td> Client's Name:<br> Client's address: <br> E-mail: <br>Phone number: <br> Notes: </td>
      <td>Order is placed and added to orders queue</td>
      <td></td>
      <td>Pass </td>
    </tr>
    <!-- Test Case 9 -->
    <tr>
      <td>9</td>
      <td>Search product</td>
      <td>Product exists in the database</td>
      <td>1. Click on search bar<br>2. Enter product name or keywords <br>3. click on "Search" button<br> 4. Show search results</td>
      <td>Product Name: </td>
      <td>Display product search results</td>
      <td></td>
      <td>Pass </td>
    </tr>
    <!-- Test Case 10 -->
    <tr>
      <td>10</td>
      <td>Donate with PayBox</td>
      <td>Client has opened the website</td>
      <td>1. Navigate to donate interface<br>2. Scan the paybox QR code<br> 3. Redirect to paybox <br> 4. Enter amount to donate<br>5. Submit donation</td>
      <td>Amount to donate: </td>
      <td>Payment is processed and donation is confirmed, client got a mail confirmation</td>
      <td></td>
      <td>Pass</td>
    </tr>
  </tbody>
</table>