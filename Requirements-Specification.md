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
Name   | ScanToGetDescription
Participating Actors| Owner
Goal   | get the book description by scan the ISBN code
Trigger  | Owner chooses Scan option.
Precondition   | The book is denoted with a description which includes the ISBN code.
Postcondition   | The book description is displayed.
Basic Flow 1.| Owner chooses a book.
Basic Flow 2.| Owner chooses scan option using the ISBN barcode.
Basic Flow 3.| System displays the book description
Exception | 
## User Story
3. US 01.03.01
As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.03.01
Name   | BookHasStatus
Participating Actors| Owner, borrower
Goal   | To let a book have a status of one of: available, requested, accepted, or borrowed.
Trigger  | None
Precondition   | A book is presented and has a status attribute.
Postcondition   | The book has a status of one of: available, requested, accepted, or borrowed.
Basic Flow 1.| ??
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
4. US 01.04.01
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.04.01
Name   | ViewBookList
Participating Actors| Owner
Goal   | To view a list of all books the owner has, and their descriptions, statuses, and current borrowers.
Trigger  | Owner chooses BookList option.
Precondition   | The list contains books the owner has, and their descriptions, statuses, and current borrowers. The list may be empty.
Postcondition   | If the list is not empty, all books the owner has are displayed with their descriptions, statuses and current borrowers. Otherwise an blank page is displayed.
Basic Flow 1.| The owner chooses BookList option.
Basic Flow 2.| System displays all books he has.
Exception | 
## User Story
5. US 01.05.01
As an owner, I want to view a list of all my books, filtered by status.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.05.01
Name   | ViewBookListByStatus
Participating Actors| Owner
Goal   | To view the book list filtered by the status of books.
Trigger  | Owner chooses "Filter by Status" option.
Precondition   | Owner is viewing the book list. Book list is not empty.
Postcondition   | The book list is filtered by status.
Basic Flow 1.| Owner chooses "Filter by Status" option.
Basic Flow 2.| System displays the books in alphabetical order of status.
Basic Flow 3.| 
Exception | If book list is empty, system shows "Empty List" message.
## User Story
6. US 01.06.01
As an owner, I want to view and edit a book description in my books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.06.01
Name   | ViewEditDescription
Participating Actors| Owner
Goal   | To view and edit a book description in the book list.
Trigger  | The owner chooses one book.
Precondition   | There is at least one book and is denoted with description.
Postcondition   | The description of the chosen book is displayed and the owner changes it.
Basic Flow 1.| Owner clicks on one book in the book list.
Basic Flow 2.| System displays the description of the book and an edit button.
Basic Flow 3.| Owner clicks on "edit" button.
Basic Flow 4.| System prompts owner to enter new information for each term.
Basic Flow 5.| Owner enters new information.
Basic Flow 6.| Owner clicks on "Save" button.
Basic Flow 7.| System updates the description of the book.
Exception | If owner didn't enter information for required terms, system display error message and wait for another try.
## User Story
7. US 01.07.01
As an owner, I want to delete a book in my books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.07.01
Name   | DeleteBook
Participating Actors| Owner
Goal   | To delete a book in the book list.
Trigger  | Owner choose Delete option.
Precondition   | Owner is viewing the description of a book.
Postcondition    | The book is deleted from the list.
Basic Flow 1.| Owner clicks on "delete" button.
Basic Flow 2.| System delete the book from the book list.
Basic Flow 3.| 
Exception | 
## User Story
8. US 02.01.01
As an owner or borrower, I want a profile with a unique username and my contact information.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 02.01.01
Name   | Profile
Participating Actors| Owner, borrower
Goal   | As an owner or borrower, I want a profile with a unique username and my contact information.
Trigger  | 
Precondition   | The user has provided his/her profile with a unique username and contact information to the system.
Postcondition   | The user's profile is displayed.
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
ID     | Us 02.02.01
Name   | EditContactInfo
Participating Actors| Owner or borrower
Goal   | to edit the contact information in the user's profile
Trigger  | The user chooses Edit option in his profile page.
Precondition   | the user is viewing his profile.
Postcondition   | The user's contact information is changed.
Basic Flow 1.| System prompts user to enter new contact information.
Basic Flow 2.| User enters new contact information in numeric format and clicks on "Save" button.
Basic Flow 3.| System updates the user's contact information.
Exception 2.| If given contact information is non-numeric, display error message.
## User Story
10. US 02.03.01
As an owner or borrower, I want to retrieve and show the profile of a presented username.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 02.03.01
Name   | RetrieveProfile
Participating Actors| Owner, borrower
Goal   | to retrieve and show the profile of a presented username.
Trigger  | User chooses Search button.
Precondition   | User is in the home page and he has the username he want to search.
Postcondition   | The profile of the presented username is displayed.
Basic Flow 1.| System prompts user to enter username in a search box.
Basic Flow 2.| User enters the username and clicks on "Search".
Basic Flow 3.| System displays the profile of the given username.
Exception 2.| If the username doesn't exist, display "username doesn't exist".
## User Story
11. US 03.01.01
As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 03.01.01
Name   | SearchForBookByKeywords
Participating Actors| Borrower
Goal   | search for all books that are not currently accepted or borrowed whose description contains all the keywords provided.
Trigger  | Borrower chooses Search option from the homepage.
Precondition   | Borrower is at the homepage and has a set of keywords.
Postcondition   | All books that are not currently accepted or borrowed whose description contains all the keywords are displayed.
Basic Flow 1.| System prompts Borrower to enter keywords in a search box.
Basic Flow 2.| Borrower enters the keywords and clicks on "Search".
Basic Flow 3.| System lists matching books.
Exception 2. | If there's no match for the keyword, display "empty result".
## User Story
12. US 03.02.01
As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 03.02.01
Name   | SearchResult
Participating Actors| Borrower
Goal   | have the search result to show the books' description, owner usernames and statuses.
Trigger  |
Precondition   | The borrower provided keyword and searched. The matching books have been displayed.
Postcondition   | Each book shows its description, owner username, and status.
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
ID     | Us 04.01.01
Name   | RequestBook
Participating Actors| Borrower
Goal   | to request a book that is not currently accepted or borrowed.
Trigger  | Borrower chooses Request option on the book detail page.
Precondition   | Borrower has searched for books and is viewing the detailed description of one book.
Postcondition   | "Requested" message displayed, and a request message is sent to the owner of the book.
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
ID     | Us 04.02.01
Name   | ViewRequestedBooks
Participating Actors| Borrower
Goal   | to view a list of books I have requested, each book with its description, and owner username.
Trigger  | Borrower clicks on "Book Requested" button.
Precondition   | Borrower has requested books.
Postcondition   | The list of requested book is displayed. The list may be empty.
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
31. "Wow"1
As a borrower, I want to rate the book I borrowed and its owner.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | "Wow"1
Name   | RateOwnerAndBook
Participating Actors| Borrower
Goal   | to rate the book I borrowed and its owner.
Trigger  | Borrower scans the ISBN code of a book and denotes it as available.
Precondition   | Borrower returns the book.
Postcondition   | The book and its owner are rated by the borrower.
Basic Flow 1.| System prompts borrower to rate the book and its owner after the book is denoted as available by borrower.
Basic Flow 2.| Borrower chooses how many stars he wants to give to the book and the owner.
Basic Flow 3.| System updates the book and its owner's rating.
Exception | 
## User Story
32. "Wow"2
As an owner, I want to rate the borrower that have borrowed my book and returned it.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | "Wow"2
Name   | RateBorrower
Participating Actors| Owner
Goal   | to rate the borrower that have borrowed my book and returned it.
Trigger  | Owner scans the ISBN code of a book and confirm he has it available.
Precondition   | Borrower returned the book.
Postcondition   | The borrower is rated by the owner.
Basic Flow 1.| System prompts owner to rate the borrower after owner scans the code and has the book available.
Basic Flow 2.| Owner chooses how many stars he wants to give to the borrower.
Basic Flow 3.| System updates the borrower's rating.
Exception | 

## User Story
33. "Wow"3
As an owner or borrower, I want to see the rating of a book and its owner.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | "Wow"3
Name   | SeeOwnerRating
Participating Actors| Owner, borrower
Goal   | to see the rating of a book and its owner.
Trigger  | User chooses a book to see its detail.
Precondition   | 
Postcondition   | The ratings of the book and its owner are displayed.
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 
## User Story
34. "Wow"4
As an owner, I want to see the rating of a borrower that requested my book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | "Wow"4
Name   | SeeBorrowerRating
Participating Actors| Owner
Goal   | to see the rating of a borrower that requested my book.
Trigger  | Owner chooses "request" option to see all requests.
Precondition   | 
Postcondition   | The rating of each borrower is displayed beside his/her name.
Basic Flow 1.| 
Basic Flow 2.| 
Basic Flow 3.| 
Exception | 

