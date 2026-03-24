# energy-tracker
## NAME : VINUTHAA NN
## REG NO : 212224040362

## Energy Consumption Tracker 

## Description

The Energy Consumption Tracker is a Python-based application designed to monitor and analyze daily electricity usage. It allows users to input the amount of energy consumed (in kWh) and calculates both the total cost and the estimated carbon emissions associated with that usage.

The project promotes sustainable development by helping users understand how their energy consumption impacts both their expenses and the environment. It also stores data for future reference, enabling users to track patterns and make more energy-efficient decisions over time.

## Overview

The Energy Consumption Tracker is a simple Python application that helps users record and analyze their electricity usage. It calculates the total cost of energy consumed and estimates the associated carbon emissions, giving users insight into both financial and environmental impact.

The system stores usage data for tracking over time and provides basic feedback to encourage energy-efficient habits. It is designed to be easy to use, beginner-friendly, and adaptable for further enhancements like graphs or a graphical interface.

## Project Goal

This project helps users:

Track daily electricity usage
Calculate cost + carbon emissions
Promote energy conservation

## Workflow

```
User Input → Calculate Energy Cost → Calculate CO₂ → Store Data → Show Summary
```
Detailed Flow:
User enters:
Units consumed (kWh)
Cost per unit
Program calculates:
Total electricity cost
Carbon emissions
Data is saved to a file (energy_data.csv)
User gets feedback

## Python Program 

```
import csv

# Function to calculate cost
def calculate_cost(units, price_per_unit):
    return units * price_per_unit

# Function to calculate carbon footprint
def calculate_co2(units):
    # Average: 0.85 kg CO2 per kWh
    return units * 0.85

# Save data to CSV
def save_data(data):
    with open("energy_data.csv", "a", newline="") as file:
        writer = csv.writer(file)
        writer.writerow(data)

# Main program
def main():
    print("⚡ Energy Consumption Tracker")

    units = float(input("Enter electricity used (kWh): "))
    price = float(input("Enter cost per unit: "))

    cost = calculate_cost(units, price)
    co2 = calculate_co2(units)

    print("\n--- Results ---")
    print(f"Total Cost: ₹{cost:.2f}")
    print(f"Carbon Emission: {co2:.2f} kg CO2")

    save_data([units, price, cost, co2])

    # Suggestions
    if units > 50:
        print("⚠️ High energy usage! Try switching off unused devices.")
    else:
        print("✅ Good job! Your usage is efficient.")

if __name__ == "__main__":
    main()
```

<img width="1491" height="916" alt="image" src="https://github.com/user-attachments/assets/68e2483e-40e7-411b-95ea-d4a0d1c19f7b" />

<img width="1472" height="925" alt="image" src="https://github.com/user-attachments/assets/1cfcb962-d193-4613-be54-c42055c86f49" />

## Sample output 
```
⚡ Energy Consumption Tracker
Enter electricity used (kWh): 60
Enter cost per unit: 5
```
## Output 
```
--- Results ---
Total Cost: ₹300.00
Carbon Emission: 51.00 kg CO2
⚠️ High energy usage! Try switching off unused devices.
```

<img width="692" height="263" alt="image" src="https://github.com/user-attachments/assets/ab55348e-7cff-4ded-a9a9-15fb4ffaa840" />

## Output breakdown
60 kWh × ₹5 → ₹300
60 × 0.85 kg CO₂ → 51 kg CO₂
Since usage > 50 → shows warning

👉 Helps users understand financial + environmental impact

## Advantages

✅ 1. Promotes Sustainability
Makes users aware of energy consumption
Encourages eco-friendly behavior
✅ 2. Simple & Beginner-Friendly
Uses basic Python concepts
Easy to understand and modify
✅ 3. Real-World Application
Practical use in homes, schools, offices
✅ 4. Data Storage
Keeps historical records in CSV
✅ 5. Extendable

You can upgrade to:

GUI (Tkinter)
Graphs (Matplotlib)
Web app (Flask)

## Limitations 

❌ 1. Static CO₂ Factor
Uses fixed value (0.85 kg/kWh)
Real values vary by country
❌ 2. Manual Input
No automatic meter integration
❌ 3. No Visualization
Data is not shown in charts (yet)
❌ 4. No User Accounts
Cannot track multiple users separately
❌ 5. Basic Analysis Only
No trends or predictions

## Result 

The Energy Consumption Tracker successfully calculates and displays the user’s electricity cost and estimated carbon emissions based on the input provided. It also stores the data in a CSV file for future tracking and analysis.

The output helps users:

Understand their energy usage
See the financial cost
Recognize their environmental impact
