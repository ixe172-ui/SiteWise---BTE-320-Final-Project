# SiteWise – CRE Site Selection & Lease Analyzer

**BTE 320 Final Project | Stephanie Viarokha & Bella Egea**

A Python application designed to help businesses evaluate and compare commercial real estate properties based on their leasing requirements. SiteWise calculates estimated occupancy costs, evaluates property eligibility, and ranks potential locations using a weighted scoring model.

---

## Project Overview

Selecting a commercial property involves more than comparing rental rates. Businesses must consider factors such as square footage, parking availability, building quality, location, and lease structure.

SiteWise simplifies this process by allowing users to enter their business requirements and compare potential properties through financial calculations, eligibility checks, and a weighted scoring system.

---

## Property Evaluation & Scoring Methodology

SiteWise evaluates commercial properties based on the business requirements entered by the user. Properties are first screened for eligibility based on space type, annual rent budget, square footage, parking availability, and building quality.

### Weighted Scoring Model

Eligible properties are ranked using four weighted categories:

| Category | Weight |
|---|---:|
| Affordability | 40% |
| Parking Availability | 20% |
| Building Quality | 20% |
| Location | 20% |
| **Total** | **100%** |

### Lease Cost Calculations

- **Gross Lease:** Annual occupancy cost equals annual base rent.
- **Triple Net (NNN) Lease:** NNN expenses are added to the base rental rate when available.
- **Missing NNN Expenses:** Properties can still be evaluated using base rent, but are flagged as preliminary because actual occupancy costs may be higher.

### Key Financial Calculations

- **Annual Base Rent:** Rent per SF × Total Square Feet
- **Monthly Base Rent:** Annual Base Rent ÷ 12
- **Parking Ratio:** [ Parking Spaces ÷ Total Square Feet ] × 1,000
---

## Core Python Concepts Demonstrated

SiteWise incorporates Python concepts covered throughout BTE 320 and applies them to a commercial real estate business problem.

- **Object-Oriented Programming:** Uses a `Property` class to organize property attributes and methods that perform calculations for each property.
- **Functions and Methods:** Separates the program into reusable sections for collecting requirements, entering properties, evaluating eligibility, calculating scores, and displaying results.
- **Data Structures:** Uses lists to store multiple properties and dictionaries to organize business requirements and scoring weights.
- **Conditional Statements:** Uses `if`, `elif`, and `else` statements to evaluate property requirements and determine how Gross and NNN lease costs are calculated.
- **Exception Handling:** Uses `try` and `except` statements to catch invalid numerical inputs and allow users to re-enter information.
- **Pandas DataFrames:** Organizes property information into comparison tables and supports the evaluation and ranking of eligible properties.

## Example Output

The example below shows SiteWise evaluating three sample properties, identifying two eligible options, and ranking them using the weighted scoring model.

**Final Recommendation**: Property A received the highest score of 96/100 and was selected as the recommended property.

The program also displays annual base rent, estimated occupancy cost, monthly rent, and remaining annual budget to help users compare leasing options.

<img width="622" height="241" alt="Screenshot 2026-12-06 at 3 16 07 PM" src="https://github.com/user-attachments/assets/5184ae19-778c-409f-8e2a-30c44647b677" />

---

## How to Run

1. Open the [SiteWise Google Colab Notebook](https://colab.research.google.com/drive/17o2Itka3FbdmQiDhBkARE402mcQskZum?usp=sharing).
2. Select **Runtime → Run all** to execute the program.
3. Follow the prompts to enter business requirements and property information.
4. Review the property comparison, eligibility results, and final recommendation.

**Technologies Used:** Python, Pandas, Google Colab, GitHub.
