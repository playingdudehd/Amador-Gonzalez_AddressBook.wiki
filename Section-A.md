State of System, system appears to be functional, implementing basic operations.
A2)
AddressBook Class:
Purpose: Manages the collection of AddressEntry instances.
Data Structures/Algorithms:
Uses a LinkedList<AddressEntry> to store address entries.
Sorting is done using Collections.sort() for listing in alphabetical order.
Efficiency:
Adding, removing, and finding entries have an O(n) time complexity, where n is the number of entries.
Listing entries in alphabetical order has a complexity of O(n log n) due to sorting.
Menu Class:
Purpose: Provides a user interface for interacting with the address book.
Data Structures/Algorithms:
Uses a Scanner for user input.
Provides methods for user prompts and menu display.
Efficiency:
Input and output operations are generally efficient.
The efficiency depends on user interactions and input validation, but these are typically constant time.
AddressEntry Class:
Purpose: Represents an individual address entry with personal information.
Data Structures/Algorithms:
Utilizes basic string and integer data types for personal information.
Efficiency:
Getter and setter methods are constant time operations.
toString() method is also constant time.
