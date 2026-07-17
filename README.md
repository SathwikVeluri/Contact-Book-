# Command Line Contact Manager

A robust, command-line interface (CLI) contact management application written entirely in Python. It allows you to store, view, search, edit, and delete contacts seamlessly while maintaining data persistently in a JSON file.

## Features

* **Complete Contact Management:** Easily Add, View, Edit, and Delete contacts.
* **Smart Search:** Search for specific contacts using their name, mobile number, landline, or email address.
* **Data Persistence:** All contacts are automatically saved to and loaded from a local `contacts.json` file.
* **Rigorous Data Validation:** Implements strict Regex pattern checking to ensure data integrity. It validates names (letters and spaces only), 10-digit mobile numbers, 6-8 digit landline numbers, and standard email formats.
* **Automatic Sorting:** Utilizes Python's `bisect` module to automatically insert and group contacts in alphabetical order by name.
* **Clean UI:** Uses the `tabulate` library with a "fancy_grid" format to display your contact list in a highly readable, organized tabular format.
* **Custom Error Handling:** Includes custom exception classes (e.g., `InvalidMobile`, `InvalidEmail`) for precise error messaging and immediate user reprompting.

## Prerequisites

Before running the application, ensure you have **Python 3.10 or higher** installed, as the code relies on modern `match-case` statements. 

You will also need to install the required third-party library, `tabulate`, which generates the terminal tables. 

`pip install tabulate`

## Usage

1. Clone or download the repository to your local machine.
2. Open your terminal or command prompt and navigate to the project directory.
3. Execute the script:
   `python contactbook.py`
4. Follow the interactive on-screen menu to navigate the application:
   * Enter `1` to Add a new contact.
   * Enter `2` to Edit an existing contact.
   * Enter `3` to View all contacts.
   * Enter `4` to Search for a specific contact.
   * Enter `5` to Delete a contact.
   * Enter `6` to Exit the application.

## Under the Hood

* **`Person` Class:** The core data structure that represents a single contact entity, complete with self-validation logic during instantiation and updates.
* **File I/O:** Custom serialization and deserialization functions manage the conversion between the object-oriented `Person` class and the JSON dictionaries needed for storage.

## Author
**Sathwik**
