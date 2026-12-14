# Database evidence
README DDL (not live schema):

```sql
CREATE TABLE [dbo].[Admin_tbl] (
    [AdminID]  INT           IDENTITY (1, 1) NOT NULL,
    [Username] VARCHAR (MAX) NOT NULL,
    [Password] VARCHAR (MAX) NOT NULL
);

CREATE TABLE [dbo].[Categories] (
    [CategoryID]   INT            IDENTITY (1, 1) NOT NULL,
    [CategoryName] NVARCHAR (MAX) NOT NULL
);

CREATE TABLE [dbo].[Products_tbl] (
    [ProductID]    INT            IDENTITY (1, 1) NOT NULL,
    [ProductName]  NVARCHAR (MAX) NOT NULL,
    [Weight]       NVARCHAR (MAX) NOT NULL,
    [Price]        NVARCHAR (MAX) NOT NULL,
    [CategoryID]   INT            NOT NULL,
    [CategoryName] NVARCHAR (MAX) NOT NULL,
    [ProductImage] NVARCHAR (MAX) NOT NULL
);

CREATE TABLE [dbo].[User_tbl] (
    [Id]       INT            IDENTITY (1, 1) NOT NULL,
    [FullName] NVARCHAR (MAX) NOT NULL,
    [Email]    NVARCHAR (MAX) NOT NULL,
    [PNumber]  NVARCHAR (MAX) NOT NULL,
    [Password] NVARCHAR (MAX) NOT NULL
);

CREATE TABLE [dbo].[Cart_tbl] (
    [Id]               INT             IDENTITY (1, 1) NOT NULL,
    [User_id]          NVARCHAR (MAX)  NOT NULL,
    [Product_id]       NVARCHAR (MAX)  NOT NULL,
    [Product_name]     NVARCHAR (MAX)  NOT NULL,
    [Product_price]    DECIMAL (10, 2) NULL,
    [Product_quantity] INT             NULL,
    [Product_image]    NVARCHAR (MAX)  NOT NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);

CREATE TABLE [dbo].[Order_tbl] (
    [Order_Id]         INT             IDENTITY (1, 1) NOT NULL,
    [User_Id]          INT             NOT NULL,
    [Order_Date]       DATETIME        NOT NULL,
    [Total_Amount]     DECIMAL (18, 2) NOT NULL,
    [Order_Status]     NVARCHAR (MAX)  NOT NULL,
    [Shipping_Address] NVARCHAR (MAX)  NOT NULL,
    [Payment_Method]   NVARCHAR (MAX)  NOT NULL,
    PRIMARY KEY CLUSTERED ([Order_Id] ASC)
);

CREATE TABLE [dbo].[OrderItems_tbl] (
    [Id]               INT             IDENTITY (1, 1) NOT NULL,
    [Order_Id]         INT             NOT NULL,
    [Product_Name]     NVARCHAR (MAX)  NOT NULL,
    [Product_Price]    DECIMAL (10, 2) NOT NULL,
    [Product_Quantity] INT             NOT NULL,
    [Product_Image]    NVARCHAR (MAX)  NOT NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);
```
Products_tbl.About is used in source and report XML but missing from README DDL. Only Cart_tbl, Order_tbl, OrderItems_tbl declare PKs; no FK shown. Price string; cart IDs string. Live schema unavailable.
