# Discount Calculator

## Overview
This project contains a simple Python program that calculates the final price of an item after applying a discount.  
The program uses a function named `calculate_discount(price, discount_percent)` to determine whether a discount should be applied.  

- If the discount is **20% or higher**, the function applies the discount and returns the reduced price.  
- If the discount is **less than 20%**, the function returns the original price.  

The program also prompts the user for input and displays the appropriate result.

---

## Features
- Calculates discounted price when discount ≥ 20%.
- Returns original price when discount < 20%.
- Handles invalid inputs gracefully.
- User-friendly prompts for entering price and discount percentage.

---

## Usage
1. Clone or download this repository.  
2. Run the script with Python:  

```bash
python discount_calculator.py
Enter the original price and the discount percentage when prompted.

Example:

Copy code
Enter the original price of the item: 100
Enter the discount percentage: 25
Final price after 25.0% discount: 75.00
Example with no discount:

Copy code
Enter the original price of the item: 100
Enter the discount percentage: 10
No discount applied. Price remains: 100.00
