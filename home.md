# P0 - Store Application

You are in charge of building a console-based Store Application.
You have free range on the products that can be sold in the store.

## Presentation

- you will be presenting on Sept 1, 2021
- you are expected to present at least the MVP requirements

## Technology Stack

- C#
- Coverlet
- Serilog
- xUnit
- Entity Framework Core
- XmlSerializer

## Minimum Viable Product (MVP)

- a customer should be able to view set of store locations and select one (__2pts__)
- a customer should be able to view available products to purchase (__2pts__)
- a customer should be able to purchase at least 1 product (__2pts__)
- a customer should be able to view past purchase (__2pts__)
- a store should be able to view past purchases (__2pts__)
- a solution containing 4 projects (Client, Domain, Storage, Testing) should be implemented (__10pts__)
- a test coverage of at least 30% should be implemented (__10pts__)
- a data storage with serialization should be implemented (__10pts__)
- a runtime monitoring with logging should be implemented (__10pts__)

## Requirements

The application is anchored around the Customer, Product, Order, Store objects.

### customer

- must be able to view past purchases
- must be able to view available store locations
- must be able to purchase 1 or more products
- must be able to preview current purchase
- must be able to checkout or cancel a purchase
- [stretch goal] must be able to update current purchase (add, edit, delete any purchase item)

### product

- must be able to output its name and price

### order

- must be able to compute its total cost
- must be able to contain at least 1 product
- must be able to limit its content to no more than 50 items
- must be able to limit its total cost to no more than $500

### store

- must be able to view past sales
- must be able to view sales by store location
- must be able to view sales by timespan (week, month, quarter)
- [stretch goal] must be able to manage product inventory (add, edit, delete any product)

## Architecture

- StoreApplication (solution - _sln_ template)
  + Client (executable - _console_ template)
  + Domain (library - _classlib_ template)
  + Storage (library - _classlib_ template)
  + Testing (unit testing - _xunit_ template)
