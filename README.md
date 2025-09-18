This is a simple Java project that simulates a "Recurring Deposit (RD) Account".  
It validates user inputs (principal, tenure, age, gender), calculates interest, deposited amount, and maturity amount.

Features
- Validates input data:
  - Minimum principal: 500
  - Tenure: 5 years or 10 years
  - Gender: Male / Female
  - Age: Between 1 and 100
- Calculates:
  - Total Deposited Amount
  - Compound Interest
  - Maturity Amount  
- Handles invalid data using a custom exception (`BankValidationException`).

