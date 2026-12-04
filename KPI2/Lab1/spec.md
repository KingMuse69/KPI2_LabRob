Entites and their attributes
- Theme (theme_id: int, name: string, description: string)
- Set (set_id: int, set_number: string, title: string, piece_count: int, price: decimal)
- Customer (customer_id: int, full_name: string, email: string, phone: string)
- Address (address_id: int, country: string, city: string, street_line: string, postal_code: string)
- Order (order_id: int, created_at: datetime, status: string)
- OrderItem (order_item_id: int, quantity: int, unit_price: decimal)
- Payment (payment_id: int, amount: decimal, method: string, status: string, paid_at: datetime)

Relationships
- Theme — Set (1:N): one theme can group zero or many sets (0..N), while each set belongs to strictly one theme (1..1).
- Customer — Address (1:N): one customer can save zero or many shipping addresses (0..N), while each address belongs to strictly one customer (1..1).
- Customer — Order (1:N): one customer can place zero or many orders (0..N), while each order is placed by strictly one customer (1..1).
- Address — Order (1:N): one address can be used for zero or many orders (0..N), while each order ships to strictly one address (1..1). Business rule: the address of an order must belong to the customer who placed that order.
- Order — Set (N:M through associative entity OrderItem): one order contains one or many order items (1..N), while each order item belongs to strictly one order (1..1). One set can be included in zero or many order items (0..N), while each order item refers to strictly one set (1..1). OrderItem stores its own attributes (quantity, unit_price).
- Order — Payment (1:0..1): one order can have at most one payment record (0..1), while each payment belongs to strictly one order (1..1).

Acceptance Criteria
- All entity identifiers use a consistent integer type (int).
- Attribute names and data types in spec.md strictly match diagram.puml.
- Every M:N relationship is modeled as an associative entity only if it carries domain attributes (OrderItem with quantity and unit_price).
- The schema is normalized to 3NF (no transitive dependencies): the order total is not stored in Order, it is derived from OrderItem as the sum of quantity * unit_price; unit_price in OrderItem captures the historical price independently of Set.price.
- No physical SQL DDL or foreign key columns are exposed in the conceptual ER diagram.
