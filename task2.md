What specific design principle(s) does/do this design adhere to? Name as many as you can and explain each in details.
Single-Responsibility Principle
    - Each class has one reason to change: business rules in TaxReport, PDF formatting rules in PDFUtility, and the contract in the interface.
    - TaxReport: concerned with producing the raw report content
    - PDFUtility: concerned with formatting that content into a PDF.
    - FormatUtility: defines the contract for “things that can format a report.”

Open–Closed Principle
    - The client talks to FormatUtility. You can add new formatters by implementing the same interface without modifying the client code. 
    - The system is open for extension (new utilities) and closed for modification (no client code changes).

Interface Segregation Principle (most likely)
    - FormatUtility should be narrow and specific (only the methods the client needs for formatting). The PDFUtility should be able to use all of the methods in FormatUtility. The principle will be adhered to as long as FormatUtility remains slim.

Dependency Inversion Principle
    - The high-level class (Client) depends on the abstraction (FormatUtility), not the low-level concrete class (PDFUtility). So PDF Utility changes doesn't cause Client to change


What particular design pattern, if any, has been applied in this design?
Adapter
    - Adaptee: TaxReport produces the report content
    - Target interface: FormatUtility
    - Adapter: PDFUtility takes the TaxReport output and adapts/converts it to a PDF
It lets FormatUtility use TaxReport through the adapter PDFUtility