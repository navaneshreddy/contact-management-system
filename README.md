# contact-management-system
A simple Python-based Contact System that stores, updates, searches, and deletes contact details using a menu-driven interface. It uses file handling for permanent storage and demonstrates basic programming concepts like functions, loops, and data management.”
# Recursive Contact Search System
# Uses lists, strings, loops, conditionals, functions and recursion

contacts = []   # Global list to store contact dictionaries

# -------------------------- ADD CONTACT --------------------------
def add_contact():
    print("\n--- Add New Contact ---")
    name = input("Enter name: ")
    phone = input("Enter phone number: ")
    email = input("Enter email: ")

    contact = {"name": name, "phone": phone, "email": email}
    contacts.append(contact)
    print("Contact added successfully!")


# -------------------------- DISPLAY CONTACTS --------------------------
def display_contacts():
    print("\n--- Contact List ---")
    if not contacts:
        print("No contacts found!")
        return

    for i, c in enumerate(contacts):
        print(f"{i+1}. {c['name']} - {c['phone']} - {c['email']}")


# -------------------------- RECURSIVE SEARCH --------------------------
def recursive_search(name, index=0):
    if index == len(contacts):
        return None  # No match found

    if contacts[index]["name"].lower() == name.lower():
        return contacts[index]  # Match found
    
    return recursive_search(name, index + 1)  # Recursive call


# Wrapper to call the recursive function
def search_contact():
    print("\n--- Search Contact ---")
    name = input("Enter name to search: ")

    result = recursive_search(name)

    if result:
        print("Contact Found:")
        print(f"Name: {result['name']}")
        print(f"Phone: {result['phone']}")
        print(f"Email: {result['email']}")
    else:
        print("No contact found with that name.")


# -------------------------- DELETE CONTACT --------------------------
def delete_contact():
    print("\n--- Delete Contact ---")
    name = input("Enter name to delete: ")

    index_to_remove = None
    for i, c in enumerate(contacts):
        if c["name"].lower() == name.lower():
            index_to_remove = i
            break

    if index_to_remove is not None:
        contacts.pop(index_to_remove)
        print("Contact deleted successfully!")
    else:
        print("No such contact found.")


# -------------------------- MAIN MENU --------------------------
def menu():
    while True:
        print("\n===== Contact Management System =====")
        print("1. Add Contact")
        print("2. Display Contacts")
        print("3. Search Contact (Recursive)")
        print("4. Delete Contact")
        print("5. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_contact()
        elif choice == "2":
            display_contacts()
        elif choice == "3":
            search_contact()
        elif choice == "4":
            delete_contact()
        elif choice == "5":
            print("Exiting program...")
            break
        else:
            print("Invalid choice! Try again.")


# -------------------------- PROGRAM START --------------------------
menu()
