# Java.2-Contact-Management-System-
```java
import java.util.*;

public class ContactManager {
    static ArrayList<String> contacts = new ArrayList<>();
    static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        int choice;

        do {
            System.out.println("\n--- Contact Management System ---");
            System.out.println("1. Add Contact");
            System.out.println("2. View Contacts");
            System.out.println("3. Update Contact");
            System.out.println("4. Delete Contact");
            System.out.println("5. Search Contact");
            System.out.println("6. Exit");
            System.out.print("Enter your choice: ");
            choice = scanner.nextInt();
            scanner.nextLine(); // Clear newline

            switch (choice) {
                case 1:
                    addContact();
                    break;
                case 2:
                    viewContacts();
                    break;
                case 3:
                    updateContact();
                    break;
                case 4:
                    deleteContact();
                    break;
                case 5:
                    searchContact();
                    break;
                case 6:
                    System.out.println("Exiting... Thank you!");
                    break;
                default:
                    System.out.println("Invalid choice. Try again.");
            }

        } while (choice != 6);
    }

    static void addContact() {
        System.out.print("Enter contact name: ");
        String name = scanner.nextLine();
        contacts.add(name);
        System.out.println("Contact added successfully!");
    }

    static void viewContacts() {
        System.out.println("\n--- Contact List ---");
        if (contacts.isEmpty()) {
            System.out.println("No contacts available.");
        } else {
            for (int i = 0; i < contacts.size(); i++) {
                System.out.println((i + 1) + ". " + contacts.get(i));
            }
        }
    }

    static void updateContact() {
        viewContacts();
        System.out.print("Enter contact number to update: ");
        int index = scanner.nextInt() - 1;
        scanner.nextLine(); // Clear newline
        if (index >= 0 && index < contacts.size()) {
            System.out.print("Enter new name: ");
            String newName = scanner.nextLine();
            contacts.set(index, newName);
            System.out.println("Contact updated!");
        } else {
            System.out.println("Invalid contact number.");
        }
    }

    static void deleteContact() {
        viewContacts();
        System.out.print("Enter contact number to delete: ");
        int index = scanner.nextInt() - 1;
        scanner.nextLine(); // Clear newline
        if (index >= 0 && index < contacts.size()) {
            contacts.remove(index);
            System.out.println("Contact deleted.");
        } else {
            System.out.println("Invalid contact number.");
        }
    }

    static void searchContact() {
        System.out.print("Enter name to search: ");
        String search = scanner.nextLine().toLowerCase();
        boolean found = false;
        for (String contact : contacts) {
            if (contact.toLowerCase().contains(search)) {
                System.out.println("Found: " + contact);
                found = true;
            }
        }
        if (!found) {
            System.out.println("No contact matched.");
        }
    }
}
