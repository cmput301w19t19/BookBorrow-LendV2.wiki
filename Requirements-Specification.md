# Requirements Specification

## User Story
1. US 01.01.01
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).




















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

## User Story
2. US 01.02.01
As an owner, I want the book description by scanning it off the book (at least the ISBN).
## Use Case

TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
3. US 01.03.01
As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
4. US 01.04.01
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
5. US 01.05.01
As an owner, I want to view a list of all my books, filtered by status.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
6. US 01.06.01
As an owner, I want to view and edit a book description in my books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
7. US 01.07.01
As an owner, I want to delete a book in my books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
8. US 02.01.01
As an owner or borrower, I want a profile with a unique username and my contact information.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
9. US 02.02.01
As an owner or borrower, I want to edit the contact information in my profile.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
10. US 02.03.01
As an owner or borrower, I want to retrieve and show the profile of a presented username.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
11. US 03.01.01
As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
12. US 03.02.01
As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
13. US 04.01.01
As a borrower, I want to request a book that is not currently accepted or borrowed.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
14. US 04.02.01
As a borrower, I want to view a list of books I have requested, each book with its description, and owner username.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
15. US 04.03.01
As an owner, I want to be notified of a request.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 04.03.01
Name   | Notified request
Participating Actors| owner
Goal   | owner be notified if there is a request
Trigger  | 
Precondition   | borrower sent a request to the user, user login to his/her account
Postcondition   | user read the request and make a dicision 
Basic Flow 1.| system prompts user to enter
Basic Flow 2.| a new request pop out
Basic Flow 3.| user read it
Exception | 

## User Story
16. US 04.04.01
As an owner, I want to view all the requests on one of my books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 04.04.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
17. US 05.01.01
As an owner, I want to accept a request on one of my books. (Any other requests are declined.)
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 05.01.01
Name   | accept request
Participating Actors| owner
Goal   | owner be able to view and 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
18. US 05.02.01
As an owner, I want to decline a request on one of my books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
19. US 05.03.01
As a borrower, I want to be notified of an accepted request.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
20. US 05.04.01
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
21. US 06.01.01
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
22. US 06.02.01
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
23. US 06.03.01
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
24. US 07.01.01
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
25. US 07.02.01
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
26. US 08.01.01
As an owner, I want to optionally attach a photograph to a book of mine.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
27. US 08.02.01
As an owner, I want to delete any attached photograph for a book of mine.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
28. US 08.03.01
As an owner or borrower, I want to view any attached photograph for a book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
29. US 09.01.01
As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
30. US 09.02.01
As a borrower, I want to view the geo location of where to receive a book I will be borrowing.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
31. "Wow" feature
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.02.01
Name   | 
Participating Actors| 
Goal   | 
Trigger  |
Precondition   | 
Postcondition   | 
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 