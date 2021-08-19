# Project 0 - Store Application

You are in charge of building a console-based Store Application.
You have free range on the products that can be sold in the store.

## Presentation

- you will be presenting on Sept 1, 2021
- you are expected to present at least the MVP requirements

## Technology Stack

- C#

## MVP

- a customer should be able to view and select a store location
- a customer should be able to view available products to purchase
- a customer should be able to purchase at least 1 product
- a customer should be able to view past purchases
- a store should be able to view past purchases

## Requirements

The application is anchored around the Customer, Product, Order, Store objects.

### customer

- must be able to view past purchases
- must be able to view available store locations
- must be able to purchase 1 or more products
- must be able to update current purchase (add, edit, delete any purchase item)
- must be able to preview current purchase prior to checkout
- must be able to cancel a purchase

### product

### order

### store

- must be able to view past sales
- must be able to view sales by store location
- must be able to view sales by timespan (week, month, quarter)
- must be able to manage product inventory (add, edit, delete any product)

## Architecture

- Client (console)
- Domain (library)
- Storage (library)



---

functionality
    input validation
    exception handling
    persistent data (to a DB); no hardcoding of data.(prices, customers, order history, etc.)
    (+5 pts): order history can be sorted by earliest, latest, cheapest, most expensive)
    (+5 pts): get a suggested order for a customer based on his order history)
    (+5 pts): display some statistics based on order history)

design

    use EF Core with database-first approach
    use a DB in third normal form
    use the minimum accessibility for fields, properties, and classes within your application.
    Exception Handling. prevent out of range values in a logical way.
    define and use an interface for all helper classes.
    (+5 pts): use an eventHandler with at least 3 methods.

order

    has a store location
    has a customer
    has an order time(s) for when the order was placed
    can contain multiple different products in the same order
    rejects orders with unreasonably high product quantities
    (+5: some additional business rules, like special deals)

location

    has an inventory
    inventory decreases when orders are accepted
    rejects orders that cannot be fulfilled with remaining inventory
    (+5 pts): for at least one product, more than one inventory item decrements when ordering that product

product

    has a name
    has price
    has a description

user interface (THIS IS A LOW-PRIORITY COMPONENT. It will be replaced when we move to project 1)

    interactive console application
    has only display and input related code

data access (recommended)

    class library
    contains data access logic but no business logic
    use repository pattern for separation of concerns

testing

    at least 10 test methods
    focus on unit testing the business logic
    testing the console app is low priority because it will be replaced with the WebUI.

