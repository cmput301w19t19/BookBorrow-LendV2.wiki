# Requirements Specification

## User Story
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).



## Use Case

TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.01.01
Name   | AddBook
Participating Actors| Owner
Goal   | Owner adds a book(with description) in his/her books.
Trigger  | /Owner chooses the Add option. 
Precondition   | Owner has the information(at least title, author and ISBN) of the book; Owner is viewing his book list.
Postcondition   | A new book is added to the owner's book list with a clear, suitable description.
Basic Flow| 1. System prompts the owner to enter description of the book.
            2. Owner enters the requested information and submits it.
            3. System adds the book to the book list with the description entered by the owner.
Exception | 2. If the input doesn't cover title, author and ISBN, display error message and wait until all required information is provided.
            

