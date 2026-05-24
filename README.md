# Multi-threaded-Order-Processing-And-Inventory-System
A command-line inventory and order management system for a chocolate distribution business, built as a university group project. Demonstrates core object-oriented programming principles through a real business problem.

What it does:
Manages a catalogue of 15 chocolate products with pricing, tax, and discount logic
Processes customer orders through a multi-threaded order processor
Supports add, remove, search, and sort operations on inventory
Calculates totals with correct tax and discount application per product type
Runs entirely from the command line; compiled as a Windows executable

OOP design:
Product (abstract base class)
    -TaxableChocolate     (overrides: applies VAT to price)
    -DiscountedChocolate  (overrides: applies % discount to price)
    
Technologies: C++, OOP (inheritance, polymorphism, abstract classes), multithreading, Code::Blocks

My contributions: DiscountedChocolate Class, Orders Class, Overall Debugging.

What I learned: Abstract classes and polymorphism in C++, multi-threaded programming, inventory system design, and compiling C++ applications for Windows.
