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

# Employee Details
first_name = 'John'
last_name = 'Doe'
employee_age = 28
position = "Data Analyst"
salary = 75000

# Full name
full_name = first_name + ' ' + last_name

# Employee code
employee_code = 'DEV-2026-JD-001'

# String slicing
department = employee_code[0:3]
year_code = employee_code[4:8]
initials = employee_code[9:11]
last_three = employee_code[-3:]

# Employee card (f-string)
employee_card = f"Employee: {full_name} | Age: {employee_age} | Position: {position} | Salary: ${salary} | Dept: {department} | Year: {year_code} | Initials: {initials} | ID: {last_three}"

# Output
print(employee_card)


