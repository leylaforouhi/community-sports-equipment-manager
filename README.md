
import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("sports_equipment.json")


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load equipment records.")
        return []


def save_data(items):
    DATA_FILE.write_text(
        json.dumps(items, indent=4),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (item.get("id", 0) for item in items),
        default=0
    ) + 1


def add_equipment(items):
    name = input("Equipment name: ").strip()
    if not name:
        print("Equipment name cannot be empty.")
        return

    category = input("Category: ").strip()
    if not category:
        print("Category cannot be empty.")
        return

    try:
        quantity = int(input("Initial quantity: "))
        if quantity < 0:
            raise ValueError
    except ValueError:
        print("Quantity must be a non-negative whole number.")
        return

    item = {
        "id": next_id(items),
        "name": name,
        "category": category,
        "total": quantity,
        "available": quantity,
        "damaged": 0,
        "created_at": datetime.now().isoformat(timespec="minutes")
    }

    items.append(item)
    save_data(items)
    print("Equipment added successfully.")


def list_equipment(items):
    if not items:
        print("No equipment records found.")
        return

    print("\n=== Equipment Inventory ===")

    for item in items:
        print(
            f"\nID: {item.get('id')}"
            f"\nName: {item.get('name')}"
            f"\nCategory: {item.get('category')}"
            f"\nTotal: {item.get('total')}"
            f"\nAvailable: {item.get('available')}"
            f"\nDamaged: {item.get('damaged')}"
        )


def checkout_equipment(items):
    try:
        item_id = int(input("Equipment ID: "))
        quantity = int(input("Quantity to check out: "))
        if quantity <= 0:
            raise ValueError
    except ValueError:
        print("Enter valid positive numbers.")
        return

    item = next(
        (entry for entry in items if entry.get("id") == item_id),
        None
    )

    if item is None:
        print("Equipment not found.")
        return

    available = item.get("available", 0)

    if quantity > available:
        print("Not enough equipment available.")
        return

    item["available"] = available - quantity
    save_data(items)
    print("Equipment checked out successfully.")


def return_equipment(items):
    try:
        item_id = int(input("Equipment ID: "))
        quantity = int(input("Quantity returned: "))
        if quantity <= 0:
            raise ValueError
    except ValueError:
        print("Enter valid positive numbers.")
        return

    item = next(
        (entry for entry in items if entry.get("id") == item_id),
        None
    )

    if item is None:
        print("Equipment not found.")
        return

    total = item.get("total", 0)
    available = item.get("available", 0)
    damaged = item.get("damaged", 0)

    checked_out = total - available - damaged

    if quantity > checked_out:
        print("Return quantity exceeds the checked-out quantity.")
        return

    item["available"] = available + quantity
    save_data(items)
    print("Equipment returned successfully.")


def report_damage(items):
    try:
        item_id = int(input("Equipment ID: "))
        quantity = int(input("Damaged quantity: "))
        if quantity <= 0:
            raise ValueError
    except ValueError:
        print("Enter valid positive numbers.")
        return

    item = next(
        (entry for entry in items if entry.get("id") == item_id),
        None
    )

    if item is None:
        print("Equipment not found.")
        return

    if quantity > item.get("available", 0):
        print("Damaged quantity exceeds available equipment.")
        return

    item["available"] -= quantity
    item["damaged"] += quantity
    save_data(items)
    print("Damage report recorded.")


def show_summary(items):
    total = sum(item.get("total", 0) for item in items)
    available = sum(item.get("available", 0) for item in items)
    damaged = sum(item.get("damaged", 0) for item in items)

    print("\n=== Inventory Summary ===")
    print(f"Equipment types: {len(items)}")
    print(f"Total units: {total}")
    print(f"Available units: {available}")
    print(f"Damaged units: {damaged}")
    print(f"Checked-out units: {total - available - damaged}")


def main():
    items = load_data()

    while True:
        print("\n=== Community Sports Equipment Manager ===")
        print("1. Add equipment")
        print("2. View inventory")
        print("3. Check out equipment")
        print("4. Return equipment")
        print("5. Report damaged equipment")
        print("6. View summary")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_equipment(items)
        elif choice == "2":
            list_equipment(items)
        elif choice == "3":
            checkout_equipment(items)
        elif choice == "4":
            return_equipment(items)
        elif choice == "5":
            report_damage(items)
        elif choice == "6":
            show_summary(items)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
