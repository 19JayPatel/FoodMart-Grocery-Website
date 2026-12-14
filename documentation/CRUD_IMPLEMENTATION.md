# SQL constructor expressions (admin)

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


