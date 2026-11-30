# ER-diagram
ER diagram, rule analysis, validation, and editable draw.io file.
This repository contains my CampusBites ER diagram, business rule analysis, validation matrix, final assignment PDF, and editable draw.io diagram.
# CampusBites Data Model

## Project Overview
This repository contains a conceptual entity–relationship model for CampusBites, a campus food ordering and delivery service. The model translates the service’s business rules into entities, attributes, relationships, cardinalities, and participation constraints.

## Model Scope
The model covers restaurant menus, customer addresses, orders and their items, rider delivery and referrals, payments, ratings, and promo codes.

## Entities
Restaurant, MenuItem, Customer, Address, Order, OrderItem, Rider, Payment, Rating, and PromoCode.

## Key Design Decisions
- OrderItem records the quantity and the menu item’s price at the time of purchase.
- OrderItem depends on Order and is modeled as a weak entity.
- OrderItem connects Order and MenuItem, representing the many-to-many order/menu-item association.
- Rider referrals are modeled as a recursive relationship.

## Assumptions and Constraints
- Identifier attributes are included where the business rules do not specify identifiers.
- The “rating after delivery” timing rule must be enforced by the application.
- The business rules should be reviewed to confirm whether an order may contain items from multiple restaurants and how rider referrals work.

## Repository Contents
- `DBMS assignment.pdf` — assignment report and ER diagram
- `DBMS assignment (Gundreddy Akshitha)_.drawio` — editable diagram source

## Viewing the Diagram
Open the `.drawio` file using [diagrams.net](https://app.diagrams.net/). The PDF provides a convenient view of the submitted report and diagram.
