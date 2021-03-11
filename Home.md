Welcome to the DO_AddressBook Wiki

Description

All classes in the project which directly implement the project work as the directions require. The test classes which required in connecting with other classes in the project. 

List of Classes
The project contains the following classes(excluding test classes): AddressEntry, AddressBook, AddressBookApplication, and Menu. The purpose of the AddressEntry class is to contain the fields that is needed to represent an entry in an address book, namely, first name, last name, street, city, state, zip, phone number and email address. The class contains one getter and one setter for each of these fields as well as two constructors. One which initializes the fields to the values passed to it and one which initializes the fields to the default values of the data types. The purpose of Menu class is to prompt the user to enter in data to initialize an AddressEntry object and to prompt the user to enter selections to commands which operate on an AddressBook object. The class has no constructor because all class methods are static and the class is not meant to be instantiated. The class also contains a methods which calls all of its data AddressEntry field prompt methods and returns an instance of an AddressEntry initialized with the users input. The purpose of the AddressBook class is to store a series of AddressEntry objects and provide the methods necessary to add, remove, and query the entries it contains. 
