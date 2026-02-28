# E-Commerce Ontology (OWL 2.0)

## 1. Overview

This ontology models a comprehensive E-Commerce domain using OWL 2 DL.
It captures the full lifecycle of online commerce including actors,
products, orders, payments, shipments, inventory, promotions, and
customer support.

The ontology is implemented in RDF/XML and designed to be used with
Protégé.

------------------------------------------------------------------------

## 2. Ontology Scope

The ontology covers the following conceptual areas:

-   Actor management (Customers, Sellers, Admins, Delivery Agents,
    Support Agents)
-   Product classification (Physical, Digital, Service)
-   Order lifecycle (OnlineOrder, PreOrder, SubscriptionOrder,
    ReturnOrder)
-   Payment mechanisms (Credit Card, Debit Card, PayPal, Bank Transfer,
    COD)
-   Shipment processes (Standard, Express, International)
-   Inventory management (Warehouse, Store)
-   Promotions and discount modeling
-   Customer interaction (Reviews, Cart, Support)

------------------------------------------------------------------------

## 3. Core Class Hierarchy

Actor\
├── Customer\
│ ├── RegisteredCustomer\
│ └── GuestCustomer\
├── Seller\
│ ├── CompanySeller\
│ └── IndividualSeller\
├── Admin\
├── DeliveryAgent\
└── SupportAgent

Product\
├── PhysicalProduct\
│ ├── Electronics\
│ ├── Clothing\
│ ├── HomeAppliance\
│ └── Book\
├── DigitalProduct\
│ ├── Software\
│ ├── EBook\
│ └── OnlineCourse\
└── ServiceProduct

Order\
├── OnlineOrder\
├── PreOrder\
├── SubscriptionOrder\
└── ReturnOrder

Payment\
├── CreditCardPayment\
├── DebitCardPayment\
├── PayPalPayment\
├── BankTransfer\
└── CashOnDelivery

Shipment\
├── StandardShipping\
├── ExpressShipping\
└── InternationalShipping

Additional Concepts: Cart, Review, Promotion, Discount, Coupon,
BundleOffer, Category, Inventory, WarehouseInventory, StoreInventory,
Address, CustomerSupport

------------------------------------------------------------------------

## 4. Object Properties

  Property            Domain     Range
  ------------------- ---------- -----------
  placesOrder         Customer   Order
  containsProduct     Order      Product
  hasPayment          Order      Payment
  hasShipment         Order      Shipment
  managedBySeller     Product    Seller
  writesReview        Customer   Review
  belongsToCategory   Product    Category
  hasInventory        Product    Inventory

------------------------------------------------------------------------

## 5. Data Properties

  Property        Domain               Range
  --------------- -------------------- --------------
  hasName         Actor                xsd:string
  hasEmail        RegisteredCustomer   xsd:string
  hasPrice        Product              xsd:decimal
  orderDate       Order                xsd:dateTime
  paymentAmount   Payment              xsd:decimal

------------------------------------------------------------------------

## 6. Individuals (Instances)

### Customers

-   Customer001 : RegisteredCustomer\
-   GuestUser001 : GuestCustomer

### Sellers

-   TechStoreLtd : CompanySeller\
-   ElectroShop : CompanySeller\
-   SellerJohn : IndividualSeller

### Products

-   SmartphoneX : Electronics\
-   LaptopPro15 : Electronics\
-   WinterJacket01 : Clothing\
-   BlenderX200 : HomeAppliance\
-   JavaProgrammingBook : Book\
-   AI_EBook : EBook\
-   WebDevCourse : OnlineCourse

### Orders

-   Order1001 : OnlineOrder\
-   Order1002 : PreOrder\
-   SubscriptionOrder01 : SubscriptionOrder

### Payments

-   Payment1001 : CreditCardPayment\
-   Payment1002 : PayPalPayment\
-   Payment1003 : BankTransfer

### Shipments

-   Shipment1001 : ExpressShipping\
-   Shipment1002 : StandardShipping

### Promotions

-   BlackFriday2026 : Discount\
-   StudentCoupon10 : Coupon

### Inventory

-   WarehouseAStock : WarehouseInventory\
-   StoreInventory01 : StoreInventory

These individuals demonstrate a realistic E-Commerce transaction
scenario.

------------------------------------------------------------------------

## 7. Usage Instructions

1.  Open Protégé.
2.  Load the file: ecommerce_complete_v3.owl
3.  Run a reasoner (HermiT recommended).
4.  Validate inferred class hierarchy and consistency.
