# Loan EMI Calculator

A simple Loan EMI Calculator built with React and CSS.

## Features

- Takes loan amount, annual interest rate and loan tenure in months.
- Calculates monthly EMI, total interest and total amount payable.
- Checks that all inputs are valid before showing the result.
- Handles a 0% interest rate separately.
- Includes a reset button.
- Responsive layout for smaller screens.

## Run the project on your computer

1. Install Node.js.
2. Download or clone this project.
3. Open the project folder in VS Code.
4. Open the terminal and run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL shown in the terminal (usually http://localhost:5173).

## EMI formula

For a loan with interest:

`EMI = P × r × (1 + r)^n / ((1 + r)^n - 1)`

Where:

- `P` = loan amount
- `r` = monthly interest rate (annual rate / 12 / 100)
- `n` = loan tenure in months

When the interest rate is 0%, EMI is calculated as `P / n`.

Total interest = (EMI × number of months) - loan amount.

## Assumptions

- Interest rate is entered as an annual percentage.
- Tenure is entered in whole months.
- The calculator uses a standard fixed-rate monthly EMI formula.
- Results are estimates and do not include lender fees or other charges.
