# Problem: Employee Card Generator (String Practice)

You are given an employee code and must extract different parts using string slicing and build a final employee card.
You need to:
Store the employee code: 'DEV-2026-JD-001'
Extract:
Department → first 3 characters
Year → characters from index 4 to 8
Initials → characters from index 9 to 11
Last 3 digits (ID number) using negative indexing
Build an employee card using f-strings in this format:

Employee: [full_name] | Age: [employee_age] | Position: [position] | Salary: $[salary] | Dept: [department] | Year: [year_code] | Initials: [initials] | ID: [last_three]


