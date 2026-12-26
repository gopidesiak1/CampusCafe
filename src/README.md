# Campus Cafe Inventory – Java Learning Project

## Exercise 1: Java Warmup – Type Casting and Switch

### 1. My Predicted Output

Before executing the program, I predicted:

```text
7 5.0 130
Two
Three
```

### 2. Actual Output

After running `Warmup.java`, I got:

```text
7 5.0 -126
Two
Three
```

### 3. What I Learned

1. **Narrowing Type Casting:** Converting `double` to `int` removes the decimal part. For example, `(int) 7.9` gives `7`.

2. **Widening Type Casting:** Converting `int` to `double` happens automatically. For example, `5` becomes `5.0`.

3. **Byte Overflow / Wrapping:** Java byte supports values from -128 to 127. Converting 130 to byte results in -126 because of 8-bit two's complement representation.

4. **Switch Fall-through:** Without a `break` statement, execution continues into subsequent cases. Since `day = 2`, both "Two" and "Three" are printed.

### 4. Checkpoint

I can explain every line of the output, including why converting 130 to byte produces -126 instead of 130.

---

## Exercise 2: Campus Cafe Inventory Management System

### 1. Project Description

Created a simple Java-based inventory management application for Campus Cafe.

The application allows users to add products, display inventory, calculate total stock value, calculate average product price, restock products, and duplicate existing products.

### 2. Java Concepts Used

1. Classes and Objects
2. Static and Instance Variables
3. Default and Parameterized Constructors
4. Copy Constructor
5. Arrays and For Loops
6. Conditional Statements (if-else)
7. Switch Statements
8. do-while Loop
9. Methods
10. Type Casting
11. Scanner for User Input

### 3. Menu Options

| Option | Description |
|---|---|
| 1 | Add product |
| 2 | Display all products |
| 3 | Calculate total stock value |
| 4 | Calculate average price |
| 5 | Restock a product |
| 6 | Duplicate a product |
| 0 | Exit application |

### 4. Test Cases and Results

| Test case | Expected result |
|---|---|
| Add Samosa (15, 20) | Product added successfully |
| Add Tea (10.5, 5) | Product added successfully |
| Add Burger with price -5 | Invalid product rejected |
| Display products | Displays all valid products |
| Calculate total stock value | Rs 352.5 |
| Calculate average price | 12.75 |
| Average price rounded down | 12 |
| Restock Tea by 10 | Quantity becomes 15 |
| Duplicate Samosa | Creates Samosa (copy) |
| Exit application | Displays total products created |

### 5. Important Calculations

**Total Stock Value**

Samosa = 15 × 20 = 300

Tea = 10.5 × 5 = 52.5

Total = 300 + 52.5 = Rs 352.5

**Average Product Price**

Average = (15 + 10.5) / 2

Average = 12.75

Rounded down using integer casting = 12

### 6. Expected Final Inventory

```text
1. Samosa | Rs 15.0 | qty 20
2. Tea | Rs 10.5 | qty 15
3. Samosa (copy) | Rs 15.0 | qty 20
```

### 7. What I Learned

1. **Static Variables:** A static variable belongs to the class and is shared among all objects.

2. **Constructors:** Constructors initialize objects with default or user-provided values.

3. **Copy Constructor:** Creates a new object by copying the values of an existing object.

4. **Arrays:** Stores multiple Product object references in a single array.

5. **Loops:** Used for displaying products and calculating totals.

6. **Methods:** Used to calculate stock value and display product details.

7. **Type Casting:** Used to convert the average price from double to int.

8. **Validation:** Used conditional statements to prevent invalid prices, quantities, and product selections.

### 8. Checkpoint

- Successfully added valid products.
- Invalid products are rejected without increasing the product count.
- Total stock value is calculated correctly.
- Average price retains its decimal value.
- Restocking updates the existing product quantity.
- Duplicating a product creates an independent object.
- Static `totalProducts` tracks the number of Product objects created.

### 9. Program Output

Refer to `output.txt` for the complete console output of the inventory application.