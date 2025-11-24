# vityarthi-project
Bike Renting System

# Dictionary storing bike types, available count, and rent per hour
bikes = {
    "Pulser": {"count": 3, "rent": 250},
    "Honda": {"count": 5, "rent": 350},
    "Hero": {"count": 6, "rent": 550},
    "Royal Enfield": {"count": 3, "rent": 600},
    "Harley davidson": {"count": 4, "rent": 750},
    "Kawasaki": {"count": 5, "rent": 850}
}

# List to store rental records
rental_records = []

def rent_bike():
    print("\n--- Bike Rental Form ---")
    name = input("Name of the customer: ")

    # Shows available bikes
    print("\nAvailable Bikes:")
    for b, info in bikes.items():
        print(f"{b}: {info['count']} available, Rent = £{info['rent']} per hour")

    bike_type = input("\nType of bike: ")

    #To Check availability
    if bike_type not in bikes:
        print("Invalid bike type!")
        return
    
    if bikes[bike_type]["count"] == 0:
        print(f"Sorry, {bike_type} is currently not available.")
        return

    checkout_time = input("Checkout time of bike: ")
    checkin_time = input("Expected Check-in time of bike: ")
    time_rented = float(input("Time for which bike was rented (in hours): "))

    rent_per_hour = bikes[bike_type]["rent"]
    total_rent = time_rented * rent_per_hour

    # To Reduce bike count (mark as unavailable)
    bikes[bike_type]["count"] -= 1

    #To Store record
    rental_records.append({
        "name": name,
        "bike": bike_type,
        "checkout": checkout_time,
        "checkin": checkin_time,
        "hours": time_rented,
        "total_rent": total_rent
    })

    print(f"\nBike rented successfully to {name}!")
    print(f"Total rent: £{total_rent}")


def return_bike():
    print("\n--- Bike Return Section ---")
    name = input("Enter customer name returning bike: ")
    found = False

    for record in rental_records:
        if record["name"].lower() == name.lower():
            bikes[record["bike"]]["count"] += 1  #To Mark bike as available again
            rental_records.remove(record)
            print(f"{record['bike']} returned by {name}. Bike is now available again.")
            found = True
            break

    if not found:
        print("No record found for that customer.")


# Main loop
while True:
    print("\n--- BIKE RENTING SYSTEM ---")
    print("1. Rent a Bike")
    print("2. Return a Bike")
    print("3. View Available Bikes")
    print("4. Exit")
    
    choice = input("Enter choice: ")

    if choice == "1":
        rent_bike()
    elif choice == "2":
        return_bike()
    elif choice == "3":
        print("\nCurrent Bike Availability:")
        for b, info in bikes.items():
            print(f"{b}: {info['count']} available")
    elif choice == "4":
        print("Exiting system...")
        break
    else:
        print("Invalid option. Try again.")
