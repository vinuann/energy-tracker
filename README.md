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
import os
import matplotlib.pyplot as plt

FILE_NAME = "energy_data.csv"

# Function to calculate cost
def calculate_cost(units, price_per_unit):
    return units * price_per_unit

# Function to calculate carbon footprint
def calculate_co2(units):
    return units * 0.85  # kg CO2 per kWh

# Save data to CSV
def save_data(data):
    with open(FILE_NAME, "a", newline="") as file:
        writer = csv.writer(file)
        writer.writerow(data)

# Load data from CSV
def load_data():
    data = []
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as file:
            reader = csv.reader(file)
            for row in reader:
                if row:
                    data.append([float(x) for x in row])
    return data

# Plot graph
def plot_data(data):
    if not data:
        print("No data to plot.")
        return

    units = [row[0] for row in data]
    cost = [row[2] for row in data]

    plt.figure()
    plt.plot(units, label="Units (kWh)")
    plt.plot(cost, label="Cost (₹)")
    plt.title("Energy Usage & Cost Over Time")
    plt.xlabel("Entries")
    plt.ylabel("Values")
    plt.legend()
    plt.show()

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

    # Load and plot data
    data = load_data()
    plot_data(data)

if __name__ == "__main__":
    main()
```
<img width="1859" height="938" alt="image" src="https://github.com/user-attachments/assets/03759978-cd2c-4575-92f6-fb79a09c3e54" />

<img width="1909" height="973" alt="image" src="https://github.com/user-attachments/assets/b9cbe57f-34c6-403e-87b3-ac256fd8e528" />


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
<img width="773" height="496" alt="image" src="https://github.com/user-attachments/assets/35fac6fb-2c23-464b-bfda-5bee2a865ca0" />
<img width="1919" height="1172" alt="image" src="https://github.com/user-attachments/assets/bf144dcf-38a8-4886-919e-1522c6531b27" />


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
