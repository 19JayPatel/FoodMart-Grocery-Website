# Exact method declarations 

## Admin/Admin.Master.cs

- `protected void Page_Load(object sender, EventArgs e)`

## Admin/AdminDashboard.aspx.cs

- `void getcon()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogout_Click(object sender, EventArgs e)`

## Admin/ManageCustomers.aspx.cs

- `void getcon()`
- `void fillgrid()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void GridView1_RowCommand(object sender, GridViewCommandEventArgs e)`

## Admin/ManageOrders.aspx.cs

- `void getcon()`
- `void fillgrid()`
- `void fillOrderItems(int orderId)`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void GridView1_RowCommand(object sender, GridViewCommandEventArgs e)`

## Admin/ManageProducts.aspx.cs

- `void getcon()`
- `void fillcategory()`
- `void clear()`
- `void imgupload()`
- `void fillgrid()`
- `void select()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnAddCategory_Click(object sender, EventArgs e)`
- `protected void btnAddProduct_Click(object sender, EventArgs e)`
- `protected void GridView1_RowCommand(object sender, GridViewCommandEventArgs e)`
- `protected void btnReport_Click(object sender, EventArgs e)`

## Admin/adminlogin.aspx.cs

- `void getcon()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogin_Click(object sender, EventArgs e)`



## User/About.aspx.cs

- `void getcon()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogout_Click(object sender, EventArgs e)`
- `private void SendEmail(string to, string subject, string body)`
- `protected void btnSubmit_Click(object sender, EventArgs e)`

## User/Cart.aspx.cs

- `protected void Page_Load(object sender, EventArgs e)`
- `void getcon()`
- `void fill_grid()`
- `void total()`
- `protected void btnupdate_Click(object sender, EventArgs e)`
- `protected void btnremove_Click(object sender, EventArgs e)`

## User/Checkout.aspx.cs

- `protected void Page_Load(object sender, EventArgs e)`
- `void getcon()`
- `void fillgrid()`
- `void total()`
- `void generateCrystalReport(int orderId)`
- `protected void GridViewCheckout_RowCommand(object sender, GridViewCommandEventArgs e)`
- `protected void btnPlaceOrder_Click(object sender, EventArgs e)`

## User/Contact.aspx.cs

- `void getcon()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogout_Click(object sender, EventArgs e)`
- `protected void btnSend_Click(object sender, EventArgs e)`
- `private void SendEmail(string to, string subject, string body)`

## User/DisplayProduct.aspx.cs

- `void getcon()`
- `void filldatalist()`
- `protected void lnkPrev_Click(object sender, EventArgs e)`
- `protected void lnkNext_Click(object sender, EventArgs e)`
- `protected void dlProducts_ItemCommand(object source, DataListCommandEventArgs e)`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogout_Click(object sender, EventArgs e)`

## User/ProductDetails.aspx.cs

- `void getcon()`
- `void filldatalist()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogout_Click(object sender, EventArgs e)`

## User/Signup.aspx.cs

- `void getcon()`
- `void clear()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnSignUp_Click(object sender, EventArgs e)`

## User/index.aspx.cs

- `void getcon()`
- `void filldatalist()`
- `protected void dlProducts_ItemCommand(object source, DataListCommandEventArgs e)`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogout_Click(object sender, EventArgs e)`
- `private void SendEmail(string to, string subject, string body)`
- `protected void btnSubmit_Click(object sender, EventArgs e)`

## User/login.aspx.cs

- `void getcon()`
- `protected void Page_Load(object sender, EventArgs e)`
- `protected void btnLogin_Click(object sender, EventArgs e)`

## User/User.Master.cs

- `protected void Page_Load(object sender, EventArgs e)`

## Custom JavaScript
initPreloader(), initChocolat(), initSwiper(), initProductQty(), initJarallax(), changeImage(el), toggleLike().
