# backend-assignment



Inventory Management System for B2B SaaS
Overview
You're joining a team building "StockFlow" - a B2B inventory management platform. Small businesses use it to track products across multiple warehouses and manage supplier relationships.
Time Allocation
Take-Home Portion: 90 minutes maximum
Live Discussion: 30-45 minutes (scheduled separately)

Part 1: Code Review & Debugging (30 minutes)
A previous intern wrote this API endpoint for adding new products. Something is wrong - the code compiles but doesn't work as expected in production.
@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json
    
    # Create new product
    product = Product(
        name=data['name'],
        sku=data['sku'],
        price=data['price'],
        warehouse_id=data['warehouse_id']
    )
    
    db.session.add(product)
    db.session.commit()
    
    # Update inventory count
    inventory = Inventory(
        product_id=product.id,
        warehouse_id=data['warehouse_id'],
        quantity=data['initial_quantity']
    )
    
    db.session.add(inventory)
    db.session.commit()
    
    return {"message": "Product created", "product_id": product.id}

Your Tasks:
Identify Issues: List all problems you see with this code (technical and business logic)
Explain Impact: For each issue, explain what could go wrong in production
Provide Fixes: Write the corrected version with explanations
Additional Context (you may need to ask for more):
Products can exist in multiple warehouses
SKUs must be unique across the platform
Price can be decimal values
Some fields might be optional

PART 1: Code Review & Debugging
 Issues Identified (Technical + Business)
SKU must be unique across the platform but no validation exists
Product creation and inventory creation are committed separately.
Business requirement says products can exist in multiple warehouse
Missing checks for required fields, types, or negative values.
Price may be decimal, but no validation or rounding strategy exists.
Could be negative or missing
Same product + warehouse can be inserted multiple times.
Any DB error will crash the request.

Production Impact
Data inconsistency due to partial commits


Duplicate or conflicting SKUs


Incorrect inventory counts


Cross-warehouse data modeling issues


Poor API reliability and debugging difficulty


Correct Fix
app.post("/api/products", async (req, res) => {
  const {
    name,
    sku,
    price,
    warehouse_id,
    initial_quantity
  } = req.body;

  // Basic validation
  if (!name || !sku || price == null || !warehouse_id || initial_quantity == null) {
    return res.status(400).json({ error: "Missing required fields" });
  }

  if (initial_quantity < 0) {
    return res.status(400).json({ error: "Initial quantity cannot be negative" });
  }

  const transaction = await db.transaction();

  try {
    // Enforce global SKU uniqueness
    const existingProduct = await Product.findOne({ where: { sku } });
    if (existingProduct) {
      await transaction.rollback();
      return res.status(409).json({ error: "SKU already exists" });
    }

    // Create product
    const product = await Product.create(
      {
        name,
        sku,
        price: Number(price).toFixed(2)
      },
      { transaction }
    );

    // Create inventory record
    await Inventory.create(
      {
        product_id: product.id,
        warehouse_id,
        quantity: initial_quantity
      },
      { transaction }
    );

    // Commit transaction
    await transaction.commit();

    return res.status(201).json({
      message: "Product created successfully",
      product_id: product.id
    });

  } catch (error) {
    await transaction.rollback();

    return res.status(500).json({
      error: "Failed to create product"
    });
  }
});









Part 2: Database Design (25 minutes)
Based on the requirements below, design a database schema. Note: These requirements are intentionally incomplete - you should identify what's missing.
Given Requirements:
Companies can have multiple warehouses
Products can be stored in multiple warehouses with different quantities
Track when inventory levels change
Suppliers provide products to companies
Some products might be "bundles" containing other products
Your Tasks:
Design Schema: Create tables with columns, data types, and relationships
Identify Gaps: List questions you'd ask the product team about missing requirements
Explain Decisions: Justify your design choices (indexes, constraints, etc.)
Format: Use any notation (SQL DDL, ERD, text description, etc.)


Company (
  id INT PK,
  name VARCHAR,
  created_at TIMESTAMP
)

Warehouse (
  id INT PK,
  company_id INT FK → Company(id),
  name VARCHAR,
  location VARCHAR
)

Product (
  id INT PK,
  company_id INT FK → Company(id),
  name VARCHAR,
  sku VARCHAR UNIQUE,
  price DECIMAL(10,2),
  is_bundle BOOLEAN
)

Inventory (
  id INT PK,
  product_id INT FK → Product(id),
  warehouse_id INT FK → Warehouse(id),
  quantity INT,
  updated_at TIMESTAMP,
  UNIQUE (product_id, warehouse_id)
)

InventoryHistory (
  id INT PK,
  product_id INT FK → Product(id),
  warehouse_id INT FK → Warehouse(id),
  change_quantity INT,
  reason VARCHAR,
  created_at TIMESTAMP
)

Supplier (
  id INT PK,
  name VARCHAR,
  contact_email VARCHAR
)

ProductSupplier (
  product_id INT FK → Product(id),
  supplier_id INT FK → Supplier(id),
  PRIMARY KEY (product_id, supplier_id)
)

ProductBundle (
  bundle_product_id INT FK → Product(id),
  child_product_id INT FK → Product(id),
  quantity INT,
  PRIMARY KEY (bundle_product_id, child_product_id)
)



 Design Decisions
Inventory separated from Product
 → A product can exist in multiple warehouses with different quantities, so inventory is modeled independently.


InventoryHistory table added
 → Enables auditing, tracking stock changes over time, and debugging inventory mismatches.


ProductBundle mapping table
 → Allows bundled products to be composed of multiple child products while keeping bundles as first-class products.


Indexes on sku
 → SKU-based lookups are frequent; indexing improves query performance at scale.


Foreign key constraints
 → Ensures data integrity and prevents orphan inventory, warehouse, or supplier records.




Part 3: API Implementation (35 minutes)
Implement an endpoint that returns low-stock alerts for a company.
Business Rules (discovered through previous questions):
Low stock threshold varies by product type
Only alert for products with recent sales activity
Must handle multiple warehouses per company
Include supplier information for reordering
Endpoint Specification:
GET /api/companies/{company_id}/alerts/low-stock

Expected Response Format:
{
  "alerts": [
    {
      "product_id": 123,
      "product_name": "Widget A",
      "sku": "WID-001",
      "warehouse_id": 456,
      "warehouse_name": "Main Warehouse",
      "current_stock": 5,
      "threshold": 20,
      "days_until_stockout": 12,
      "supplier": {
        "id": 789,
        "name": "Supplier Corp",
        "contact_email": "orders@supplier.com"
      }
    }
  ],
  "total_alerts": 1
}

Your Tasks:
Write Implementation: Use any language/framework (Python/Flask, Node.js/Express, etc.)
Handle Edge Cases: Consider what could go wrong
Explain Approach: Add comments explaining your logic
Hints: You'll need to make assumptions about the database schema and business logic. Document these assumptions.
 Implementation:

app.get('/api/companies/:companyId/alerts/low-stock', async (req, res) => {
  try {
    const companyId = req.params.companyId;
    const alerts = [];

    // Get all products for the company
    const products = await Product.find({ company_id: companyId });

    for (const product of products) {

      //  Get inventory records for this product
      const inventories = await Inventory.find({ product_id: product.id });

      for (const inventory of inventories) {

        //  Check if stock is below threshold
        if (inventory.quantity >= product.low_stock_threshold) {
          continue;
        }

        //  Get sales from last 30 days
        const thirtyDaysAgo = new Date();
        thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);

        const sales = await Sale.find({
          product_id: product.id,
          created_at: { $gte: thirtyDaysAgo }
        });

        if (sales.length === 0) {
          continue; // no recent sales → no alert
        }

        // Calculate average daily sales
        let totalSold = 0;
        for (const sale of sales) {
          totalSold += sale.quantity;
        }

        const avgDailySales = Math.floor(totalSold / 30);
        if (avgDailySales === 0) {
          continue;
        }

        //  Calculate days until stockout
        const daysUntilStockout = Math.floor(
          inventory.quantity / avgDailySales
        );

        // Fetch warehouse and supplier
        const warehouse = await Warehouse.findById(inventory.warehouse_id);
        const supplier = await Supplier.findById(product.supplier_id);

        // Build alert object
        const alert = {
          product_id: product.id,
          product_name: product.name,
          sku: product.sku,
          warehouse_id: warehouse.id,
          warehouse_name: warehouse.name,
          current_stock: inventory.quantity,
          threshold: product.low_stock_threshold,
          days_until_stockout: daysUntilStockout,
          supplier: {
            id: supplier.id,
            name: supplier.name,
            contact_email: supplier.contact_email
          }
        };

        alerts.push(alert);
      }
    }

    //  Return response
    res.status(200).json({
      alerts: alerts,
      total_alerts: alerts.length
    });

  } catch (error) {
    res.status(500).json({ error: 'Failed to fetch low stock alerts' });
  }
});


 Assumptions
Recent sales are defined as last 30 days


Low-stock threshold is stored per product


Sales data is reliable and already aggregated


One primary supplier exists per product


Inventory alerts are warehouse-specific


Missing Requirements / Questions

- Should SKUs be globally unique or company-specific?
- Should inventory changes support soft deletion?
- How long should inventory history be retained?
- Can suppliers be shared across companies?
- Can bundle components come from different warehouses?
- Is stock reservation required during order processing?






Submission Instructions
Create a document with your responses to all three parts
Include reasoning for each decision you made
List assumptions you had to make due to incomplete requirements
Submit within 90 minutes of receiving this case study
Be prepared to walk through your solutions in the live session

Live Session Topics (Preview)
During our video call, we'll discuss:
Your debugging approach and thought process
Database design trade-offs and scalability considerations
How you'd handle edge cases in your API implementation
Questions about missing requirements and how you'd gather more info
Alternative approaches you considered

Evaluation Criteria
Technical Skills:
Code quality and best practices
Database design principles
Understanding of API design
Problem-solving approach
Communication:
Ability to identify and ask about ambiguities
Clear explanation of technical decisions
Professional collaboration style
Business Understanding:
Recognition of real-world constraints
Consideration of user experience
Scalability and maintenance thinking

Note: This is designed to assess your current skill level and learning potential. We don't expect perfect solutions - we're more interested in your thought process and ability to work with incomplete information.
