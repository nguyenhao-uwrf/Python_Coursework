# Python_Coursework
Python projects from Fall 2026 coursework at UW–River Falls
# Road Trip Calculator
# Calculates estimated travel time, fuel required, and total fuel cost.

# INPUT
destination = input("What is your destination? ")
distance_in_miles = float(input("What is the distance in miles? "))
avg_speed = float(input("What is your average speed (mph)? "))
miles_per_gal = float(input("What is your fuel efficiency (mpg)? "))
gas_price = float(input("What is the gas price per gallon ($)? "))

# VALIDATION & CALCULATIONS
if avg_speed <= 0 or miles_per_gal <= 0:
  print("\nError: Average speed and fuel efficiency must be greater than 0.")
else:
  travel_time = distance_in_miles / avg_speed
  travel_min = travel_time * 60
  gallons_required = distance_in_miles / miles_per_gal
  fuel_cost = gallons_required * gas_price

  # OUTPUT
  print("\n========== Trip Estimate ==========")
  print(f"Destination:           {destination}")
  print(f"Distance:              {distance_in_miles:.2f} miles")
  print(f"Average Speed:         {avg_speed:.2f} mph")
  print(f"Fuel Efficiency:       {miles_per_gal:.2f} mpg")
  print(f"Gas Price:             ${gas_price:.2f}/gal")
  print("-----------------------------------")
  print(f"Travel Time:           {travel_time:.2f} hours ({travel_min:.2f} min)")
  print(f"Fuel Required:         {gallons_required:.2f} gallons")
  print(f"Estimated Fuel Cost:   ${fuel_cost:.2f}")
  print("===================================")
