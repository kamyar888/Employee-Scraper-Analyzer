# Employee Scraper & Analyzer

A Python project that scrapes employee data from a web page using BeautifulSoup and runs 15+ analytical queries.

## Data Extracted
- Name, role, department, gender
- City, age, skills
- Gross salary, insurance, tax, net salary
- Rating, status (active/inactive), work experience

## Analyses Performed
- Highest / lowest / average salary per department
- Best active employee per department
- Top 5 deductions (tax + insurance)
- Highest deduction percentage
- Employees above their department average
- Active employees with low experience & high rating
- Salary-to-experience ratio
- Highest rating among below-average salaries
- City statistics (min 3 employees)
- Top 5 gross-vs-net differences
- And more...

## Technologies
- Python
- `requests`
- `BeautifulSoup4`

## How to Run
```bash
pip install requests beautifulsoup4
jupyter notebook Employee.ipynb
