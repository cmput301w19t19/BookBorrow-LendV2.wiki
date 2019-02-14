# Requirements Specification

## User Story
1. As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).
2. 


## Use Case

TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.01.01
Name   | AddBook
Participating Actors| Owner
Goal   | Owner adds a book(with description) in his/her books.
Trigger  | Owner chooses the Add option. 
Precondition   | Owner has the information(at least title, author and ISBN) of the book; Owner is viewing his book list.
Postcondition   | A new book is added to the owner's book list with a clear, suitable description.
Basic Flow 1.| System prompts the owner to enter description of the book.
Basic Flow 2.| Owner enters the requested information and submits it. 
Basic Flow 3.| System adds the book to the book list with the description entered by the owner.
Exception 2.| If owner doesn't enter information in all required fields, system will display error message and wait for another try.
