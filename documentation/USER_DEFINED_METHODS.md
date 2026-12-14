# Method reference
All page handlers return void. Page_Load(object sender, EventArgs e) and button click handlers use the standard event signature. GridView row handlers use (object sender, GridViewCommandEventArgs e); DataList command handlers use (object source, DataListCommandEventArgs e).

- ManageProduct: getcon(), fillcategory(), clear(), imgupload(), fillgrid(), select(), Page_Load, btnAddCategory_Click, btnAddProduct_Click, GridView1_RowCommand, btnReport_Click.
- ManageOrders: getcon(), fillgrid(), fillOrderItems(int orderId), Page_Load, GridView1_RowCommand.
- ManageCustomers: getcon(), fillgrid(), Page_Load, GridView1_RowCommand.
- adminlogin: getcon(), Page_Load, btnLogin_Click. dashboard: getcon(), Page_Load, btnLogout_Click. Both masters: Page_Load.
- Signup: getcon(), clear(), Page_Load, btnSignUp_Click. login: getcon(), Page_Load, btnLogin_Click.
- Cart: getcon(), Page_Load, fill_grid(), total(), btnupdate_Click, btnremove_Click.
- Checkout: getcon(), Page_Load, fillgrid(), total(), generateCrystalReport(int orderId), GridViewCheckout_RowCommand, btnPlaceOrder_Click.
- DisplayProduct: getcon(), filldatalist(), lnkPrev_Click, lnkNext_Click, dlProducts_ItemCommand, Page_Load, btnLogout_Click.
- ProductDetails: getcon(), filldatalist(), Page_Load, btnLogout_Click.
- index: getcon(), filldatalist(), dlProducts_ItemCommand, Page_Load, btnLogout_Click, SendEmail(string to,string subject,string body), btnSubmit_Click.
- About: getcon(), Page_Load, btnLogout_Click, SendEmail(string to,string subject,string body), btnSubmit_Click.
- Contact: getcon(), Page_Load, btnLogout_Click, btnSend_Click, SendEmail.
- JS: initPreloader(), initChocolat(), initSwiper(), initProductQty(), initJarallax(), changeImage(el), toggleLike().
