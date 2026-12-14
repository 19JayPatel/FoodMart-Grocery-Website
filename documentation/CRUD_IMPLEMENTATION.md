# SQL constructor expressions 

Source expressions, not runtime values.

## Admin/Admin.Master.cs

No direct SQL constructor.

## Admin/AdminDashboard.aspx.cs

No direct SQL constructor.

## Admin/ManageCustomers.aspx.cs

```csharp
new SqlDataAdapter("SELECT Id, FullName, Email, PNumber FROM User_tbl ORDER BY Id DESC", conn);
new SqlCommand("DELETE FROM User_tbl WHERE Id=" + id, conn);
```

## Admin/ManageOrders.aspx.cs

```csharp
new SqlDataAdapter("SELECT Order_Id, User_Id, Order_Date, Total_Amount, Order_Status, Payment_Method, Shipping_Address FROM Order_tbl ORDER BY Order_Id DESC", conn);
new SqlDataAdapter("SELECT Product_Name, Product_Price, Product_Quantity, Product_Image FROM OrderItems_tbl WHERE Order_Id='" + orderId + "'", conn);
new SqlCommand("DELETE FROM Order_tbl WHERE Order_Id='" + id + "'", conn);
```

## Admin/ManageProducts.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM Categories", conn);
new SqlDataAdapter("SELECT * FROM Products_tbl", conn);
new SqlDataAdapter("SELECT * FROM Products_tbl WHERE ProductID='" + ViewState["id"] + "'", conn);
new SqlCommand("INSERT INTO Categories(CategoryName) VALUES ('" + txtCategoryName.Text + "')", conn);
new SqlCommand("INSERT INTO Products_tbl(ProductName, Weight, Price, About, CategoryID, CategoryName, ProductImage) " + "VALUES('" + txtProductName.Text + "', '" + txtWeight.Text + "', '" + txtPrice.Text + "', '" + txtAboutProduct.Text + "', '" + ddlCategory.SelectedValue + "', '" + ddlCategory.SelectedItem.Text + "', '" + fnm + "')", conn);
new SqlCommand("UPDATE Products_tbl SET ProductName='" + txtProductName.Text + "', Weight='" + txtWeight.Text + "', Price='" + txtPrice.Text + "',CategoryName='" + ddlCategory.SelectedItem.Text + "', About='" + txtAboutProduct.Text + "' WHERE ProductID='" + ViewState["id"] + "'", conn);
new SqlCommand("DELETE FROM Products_tbl WHERE ProductID='" + id + "'", conn);
new SqlDataAdapter("SELECT ProductID, ProductName, Weight, Price, CategoryName, About, ProductImage FROM Products_tbl", conn);
```

## Admin/adminlogin.aspx.cs

```csharp
new SqlCommand("SELECT COUNT(*) FROM Admin_tbl WHERE Username='" + txtUsername.Text + "' AND Password='" + txtPassword.Text + "'", conn);
```



## User/About.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
```

## User/Cart.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
new SqlDataAdapter("SELECT * FROM Cart_tbl WHERE User_id = '" + uid + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
new SqlDataAdapter("SELECT *, (Product_price * Product_quantity) as TOTAL FROM Cart_tbl WHERE User_id='" + uid + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
new SqlCommand("UPDATE Cart_tbl SET Product_quantity = '" + quantity + "' WHERE User_id='" + uid + "' AND Id='" + cartId + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
new SqlCommand("DELETE FROM Cart_tbl WHERE User_id='" + uid + "' AND Id='" + cartId + "'", conn);
```

## User/Checkout.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
new SqlDataAdapter("SELECT * FROM Cart_tbl WHERE User_id = '" + uid + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
new SqlDataAdapter("SELECT *, (Product_price * Product_quantity) as TOTAL FROM Cart_tbl WHERE User_id='" + uid + "'", conn);
new SqlDataAdapter("SELECT * FROM Order_tbl WHERE Order_Id='" + orderId + "'", conn);
new SqlDataAdapter("SELECT * FROM OrderItems_tbl WHERE Order_Id='" + orderId + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email='" + Session["User"].ToString() + "'", conn);
new SqlCommand("DELETE FROM Cart_tbl WHERE User_id='" + uid + "' AND Id='" + cartId + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email='" + Session["User"].ToString() + "'", conn);
new SqlDataAdapter("SELECT *, (Product_price * Product_quantity) as TOTAL FROM Cart_tbl WHERE User_id='" + userId + "'", conn);
new SqlCommand("INSERT INTO Order_tbl (User_Id, Order_Date, Total_Amount, Order_Status, Shipping_Address, Payment_Method) " +
                                 "VALUES ('" + userId + "','" + DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss") + "','" + totalAmount + "','Pending','" + shippingAddress + "','" + paymentMethod + "');
new SqlCommand("INSERT INTO OrderItems_tbl (Order_Id, Product_Name, Product_Price, Product_Quantity, Product_Image) " +
                                     "VALUES ('" + orderId + "','" + dr["Product_name"] + "','" + dr["Product_price"] + "','" + dr["Product_quantity"] + "','" + dr["Product_image"] + "')", conn);
new SqlCommand("DELETE FROM Cart_tbl WHERE User_id='" + userId + "'", conn);
```

## User/Contact.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
```

## User/DisplayProduct.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM Products_tbl ORDER BY ProductID DESC", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email ='" + Session["User"] + "'", conn);
new SqlDataAdapter("SELECT * FROM Products_tbl WHERE ProductID = '" + prodid + "'", conn);
new SqlCommand("INSERT INTO Cart_tbl (User_id, Product_id, Product_name, Product_price, Product_quantity, Product_image) values ('" + userid + "','" + prodid + "', '" + prod_name + "','" + prod_price + "','" + quantity + "','" + img + "')", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
```

## User/ProductDetails.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM Products_tbl WHERE ProductID='" + Request.QueryString["id"] + "'", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
```

## User/Signup.aspx.cs

```csharp
new SqlCommand(
                    "INSERT INTO User_tbl (FullName, Email, PNumber, Password) VALUES ('" +
                    txtFullName.Text + "','" +
                    txtEmail.Text + "','" +
                    txtPhone.Text + "','" +
                    txtPassword.Text + "')", conn);
```

## User/index.aspx.cs

```csharp
new SqlDataAdapter("SELECT * FROM Products_tbl", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email ='" + Session["User"] + "'", conn);
new SqlDataAdapter("SELECT * FROM Products_tbl WHERE ProductID = '" + prodid + "'", conn);
new SqlCommand("INSERT INTO Cart_tbl (User_id, Product_id, Product_name, Product_price, Product_quantity, Product_image) values ('" + userid + "','" + prodid + "', '" + prod_name + "','" + prod_price + "','" + quantity + "','" + img + "')", conn);
new SqlDataAdapter("SELECT * FROM User_tbl WHERE Email = '" + Session["User"].ToString() + "'", conn);
```

## User/login.aspx.cs

```csharp
new SqlCommand("SELECT COUNT(*) FROM User_tbl WHERE Email='" + txtEmail.Text + "' AND Password='" + txtPassword.Text + "'", conn);
```

## User/User.Master.cs

No direct SQL constructor.
