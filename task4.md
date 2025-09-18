1. What design pattern is being implemented here?
Composite
    - Product is the common interface.
    - DVD and Book are leaf nodes (simple objects with no children).
    - Shelf is a composite node that can hold a collection of Product objects (both leaves and other shelves).
    - This allows clients to treat individual Products and collections of Products uniformly through the price() method.

2. Assuming the price() function is implemented in DVD and Book classes, provide an implementation for price() inside the Shelf class.
public int price() {
    int total = 0;
    for (Product p : products) {
        total += p.price();
    }
    return total;
}