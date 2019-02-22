# Requirements Specification
## User Story
1. US 01.01.01
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN), so that I can have new books to lend.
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
Exception 2.| If owner doesn't enter information, or enter wrong type of information in all required fields, system will display error message and wait for another try.

## User Story
2. US 01.02.01
As an owner, I want the book description by scanning it off the book (at least the ISBN) so that I can view the detail of the book and edit it.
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
Basic Flow 2.| Owner chooses scan option and scan the ISBN barcode.
Basic Flow 3.| System displays the book description
Exception | If the ISBN barcode is not found, system will display error message and wait for another try.
## User Story
3. US 01.03.01
As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed so that I can track the current status of the book and see what I can do to this book.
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
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers so that I know the information of all books I have and can make further changes to all of them.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.04.01
Name   | ViewBookList
Participating Actors| Owner
Goal   | To view a list of all books the owner has, and their descriptions, statuses, and current borrowers.
Trigger  | Owner chooses "My Book List" option.
Precondition   | The list contains books the owner has, and their descriptions, statuses, and current borrowers. The list may be empty.
Postcondition   | If the list is not empty, all books the owner has are displayed with their descriptions, statuses and current borrowers. Otherwise an blank page is displayed.
Basic Flow 1.| The owner chooses "My Book List" option.
Basic Flow 2.| System displays all books he has.
Exception | 
## User Story
5. US 01.05.01
As an owner, I want to view a list of all my books, filtered by status so that I can easily distinguish the status of each book and make further changes.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 01.05.01
Name   | ViewBookListByStatus
Participating Actors| Owner
Goal   | To view the book list filtered by the status of books.
Trigger  | Owner chooses "Filter" option.
Precondition   | Owner is viewing the book list. Book list is not empty.
Postcondition   | The book list is filtered by status.
Basic Flow 1.| Owner chooses "Filter" option.
Basic Flow 2.| System displays the list of books in alphabetical order of status.
Basic Flow 3.| 
Exception | If book list is empty, system shows "Empty List" message.
## User Story
6. US 01.06.01
As an owner, I want to view and edit a book description in my books so that I can change the information of this book.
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
As an owner, I want to delete a book in my books so that I don't need to have this book anymore.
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
Basic Flow 1.| Owner clicks a book of MyBookList.
Basic Flow 2.| System displays the description of the book and several button (including "delete" button).
Basic Flow 3.| Owner clicks on "delete" button.
Basic Flow 4.| System delete the book from the book list.
Exception | 
## User Story
8. US 02.01.01
As an owner or borrower, I want a profile with a unique username and my contact information so that someone else can find me by search my username and contact me.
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
Basic Flow 1.| As a new user, click the "sign up" button when enter the username and password.
Basic Flow 2.| System displays the layout of profile, and prompts user to enter new contact information.
Basic Flow 3.| Save the changing by "save" button.
Basic Flow 4.| System displays the profile.
Exception | If owner didn't enter information for required terms, system display error message and wait for another try.

## User Story
9. US 02.02.01
As an owner or borrower, I want to edit the contact information in my profile so that I can provide a new contact information.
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
As an owner or borrower, I want to retrieve and show the profile of a presented username so that I can find the profile of someone I want to know.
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
Basic Flow 3.| System displays the list of search result which has the information of username, image, etc.
Basic Flow 4.| User click the image or username in the result list.
Basic Flow 5.| System displays the profile of the given username.
Exception 2.| If the username doesn't exist, display "username doesn't exist".
## User Story
11. US 03.01.01
As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords so that I can find the available books that I'm interested in.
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
As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status so that I can check its description to decide whether I want to borrow it and see who is the owner of it.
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
Basic Flow 1.| Borrower chooses one book.
Basic Flow 2.| System displays the description and owner username of the book.
Basic Flow 3.| 
Exception | 
## User Story
13. US 04.01.01
As a borrower, I want to request a book that is not currently accepted or borrowed so that the owner knows I want to borrow this book.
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
Basic Flow 1.| Borrowers find the books they want by search books.
Basic Flow 2.| System displays the description of the book and several button (including "send a request" button).
Basic Flow 3.| Borrowers click the "send a request" button and system send a request to owner.
Exception | 
## User Story
14. US 04.02.01
As a borrower, I want to view a list of books I have requested, each book with its description, and owner username so that I know which books I have requested.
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
Basic Flow 1.| Borrower clicks the "Book Request" in Borrower layout.
Basic Flow 2.| System displays a book list or an empty list.
Basic Flow 3.| 
Exception | 
15. US 04.03.01
As an owner, I want to be notified of a request. So that I can know there is a request.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | Us 04.03.01
Name   | NotifiedRequest
Participating Actors| owner
Goal   | owner be notified if there is a request
Trigger  | user login at main page
Precondition   | borrower sent a request to the user, user login to his/her account
Postcondition   | user read the request and make a decision 
Basic Flow 1.| A toast will be shown when user get into owner page, and there are special sign will be mark at the enter of the request book list.
Basic Flow 2.| The special sign for the new request will not be disappear until the user deal with the new request. 
Basic Flow 3.| 
Exception | 

## User Story
16. US 04.04.01
As an owner, I want to view all the requests on one of my books. So that I can decide which to accept.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 04.04.01
Name   | ViewAllRequest
Participating Actors| owner
Goal   | owner view all the request of one of her/his book
Trigger  | ?owner click the view request button 
Precondition   | owner has at least one book, the book has at least one request 
Postcondition   | owenr viem all the request of one of the book
Basic Flow 1.| Owner selects one book from MyBookList to see the detail
Basic Flow 2.| System displays the description of the book and several button (including "see request" button).
Basic Flow 3.| Owner clicks the "see request" button.
Basic Flow 4.| System displays the list of request including the borrowers' username, image, rating, and requested book name.
Exception | if user select a book that has no request, system show display no request
## User Story
17. US 05.01.01
As an owner, I want to accept a request on one of my books. (Any other requests are declined.) So that I can accept the request I select.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 05.01.01
Name   | AcceptRequest
Participating Actors| owner
Goal   | owner accept one request and others will be declined
Trigger  | owner select one request and accept it
Precondition   | owner has books, and there are requests for at least one book
Postcondition   | the request owner select is accepted and others are declined
Basic Flow 1.| Owner selects one request from the RequestedList.
Basic Flow 2.| Owner clicks the "Accept the select request" to accept the request.
Basic Flow 3.| System will send the accept to the borrower and delete any other request for this book automatically.
Exception | if owner select a book that has no request system should prompts no request
## User Story
18. US 05.02.01
As an owner, I want to decline a request on one of my books. So that I can decline the request I choose.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 05.02.01
Name   | DeclineRequest
Participating Actors| owner
Goal   | owner need to decline a request
Trigger  | owner clcik decline button
Precondition   | owner has at least one book, the book has requests
Postcondition   | owner view and decline the request he/she select
Basic Flow 1.| Owner selects one request from the RequestedList.
Basic Flow 2.| Owner clicks the "Decline the select request" to decline the request.
Basic Flow 3.| System will send the message to the borrower and display the updated RequestedList .
Exception | if there are no request about a book, system should display "no request"
## User Story
19. US 05.03.01
As a borrower, I want to be notified of an accepted request. So that I can see the accepted request.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 05.03.01
Name   | NotifiedRequest
Participating Actors| borrower
Goal   | system notify borrower if the request has been accept
Trigger  | one of the owner accept this request
Precondition   | borrower send a request, owner accept this request
Postcondition   | system notify borrower his/her request has been accepted
Basic Flow 1.| A toast will be shown when user get into borrower page, and there are special sign will be mark at the enter of the request book list.
Basic Flow 2.| The special sign for the accepted request will not be disappear until the user deal with the new request. 
Exception | 
## User Story
20. US 05.04.01
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username. So that I can I can view all accepted request by books.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 05.04.01
Name   | ViewBookAcceptedRequest
Participating Actors| borrower
Goal   | borrower view the list of books he/she request that have been accepted
Trigger  | borrower click detail status page of his/her books
Precondition   | borrower has request books, and some of the request have been accepted
Postcondition   | borrower view the book description and owner name of the books have been accepted
Basic Flow 1.| borrower login into the home page
Basic Flow 2.| borrower clcik the detail page of the book he/she request
Basic Flow 3.| system show the corresponding books
Exception | if there is no accepted request, system should display empty list
## User Story
21. US 06.01.01
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed. So that I can hand over the book denote the book as borrowed.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 06.01.01
Name   | OwnerHandOverBook
Participating Actors| owner 
Goal   | owner hand over the book by scanning the ISBN code
Trigger  | owner scan the book
Precondition   | owner has book and the book haven't been borrowed 
Postcondition   | book is scan successfully and is handed over
Basic Flow 1.| owner go to the owner page and click scan
Basic Flow 2.| system show the scan page
Basic Flow 3.| owner clicked the checkbox before lend text and scan the book
Basic Flow 4.| system goes back to owner page and wait for the scanning from lender
Exception | the book is not available
## User Story
22. US 06.02.01
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
So that I can receive a book and confirm borrow.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 06.02.01
Name   | ReceiveBook
Participating Actors| borrower
Goal   | accept book by scanning the code
Trigger  | owner scanning the book and confirm borrower, borrower click scan
Precondition   | borrower has a accepted book, owner scan the book and label it as borrowed
Postcondition   | borrower borrowed the book
Basic Flow 1.| borrower scan the book code
Basic Flow 2.| system prompts borrower to confirm
Basic Flow 3.| borrower confirmed and successfully borrowed
Basic Flow 4.| system denote the book as unavoidable and go back to scan page
Exception | if there is no accepted book, system shound not allow borrower to scan and comfirm
## User Story
23. US 06.03.01
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username.
So that I can view what books I am borrowing. 
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 06.03.01
Name   | ViewBorrowing
Participating Actors| borrower
Goal   | borrower view the list of books she/he borrowing
Trigger  | borrower click my-book-list button 
Precondition   | borrower have currently borrow books
Postcondition   | borrower view list of books he/she is borrowing with description and username
Basic Flow 1.| borrower on the borrower page and click to enter my-book-list
Basic Flow 2.| system goes to page of borrow book list 
Exception | borrower has no book borrowing
## User Story
24. US 07.01.01
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available. So that I can return the book to owner.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 07.01.01
Name   | BorrowerHandOver
Participating Actors| borrower
Goal   | borrower return the book
Trigger  | borrower scan the book
Precondition   | borrower borrowed a book and want to return it. The state of the book is unavailable. 
Postcondition   | borrower successfully scan a book and hand it to lender
Basic Flow 1.| borrower goes to the borrower page and click scan
Basic Flow 2.| system show the page of scan 
Basic Flow 3.| borrower click the checkbox before return text and scan the book
Basic Flow 4.| If scan successfully, system goes back to the borrower page and wait for the lender to scan to confirm the return.
Exception | borrower didn't borrowed a book
Exception | the book is under available state.
## User Story
25. US 07.02.01
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.
So that I can receive a returned book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 07.02.01
Name   | OwnerAcceptReturn 
Participating Actors| owner 
Goal   | owner accept returned book
Trigger  | owner scan the book
Precondition   | borrower have scanned the book as return 
Postcondition   | the state of a book become available
Basic Flow 1.| owner goes to owner page and click scan 
Basic Flow 2.| system show the page of scan 
Basic Flow 3.| user click check box before return test and scan the book
Basic Flow 4.| If the book is scan successfully, system show a massage, mark the book as available return back to owner page.
Exception | there is no borrower scan and denote a book to available
Exception | The book is not in am unavailable state
## User Story
26. US 08.01.01
As an owner, I want to optionally attach a photograph to a book of mine. So that I can add photo to my book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 08.01.01
Name   | AttachPhoto
Participating Actors| owner
Goal   | attach a photo of the book 
Trigger  | user click photo on the book detail edit page 
Precondition   | owner has book and want to upload a photo of it
Postcondition  | owner successfully upload a photo of a book
Basic Flow 1.| owner enter page for editing book detail and click inside the photo frame of the book
Basic Flow 2.| system show the page of uploading a photo
Basic Flow 3.| owner click upload and choose one of the picture from his or her album 
Exception | if user has no photo to attach
## User Story
27. US 08.02.01
As an owner, I want to delete any attached photograph for a book of mine. So that I can delete any photos I don't want to show.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 08.02.01
Name   | DeletePhoto
Participating Actors| owner
Goal   | owner want to delete a uploaded photo of owner's book 
Trigger  | owner select book's photo to delete
Precondition   | there are attached photo in owner's book
Postcondition   | owner delete the attached photo
Basic Flow 1.| owner enter page for editing book detail and click inside the photo frame of the book
Basic Flow 2.| system show the page of uploading a photo
Basic Flow 3.| owner of the book click delete 
Basic Flow 4.| system ask to confirm to the delete action
Basic Flow 4.| owner commit the deletion
Basic Flow 5.| system delete the photo and go back to the page of book detail
Exception | owner want to delete a unexist photon
## User Story
28. US 08.03.01
As an owner or borrower, I want to view any attached photograph for a book. So that I can view any photo of this book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |  US 08.03.01
Name   | ViewAttachPhoto
Participating Actors| owner, borrower
Goal   | view attach photo
Trigger  | user click view button
Precondition   | There is a photo on the book detail page
Postcondition   | owner or borrower view the photo
Basic Flow 1.| user goes to the book detail page by clicking from other place
Basic Flow 2.| system show the book detail page and the photo is on the top left coner
Exception | None
## User Story
29. US 09.01.01
As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book. So that I can choose a location to handout the book
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 09.01.01
Name   | SpecifyLocation
Participating Actors| owner
Goal   | system allow owner to specify a location where to receive a book when he/she accept a request 
Trigger  | owner click location button on the detail page of the book which is about to lend
Precondition   | borrower send request and owner accept a request
Postcondition   | location is specified
Basic Flow 1.| owner click location
Basic Flow 2.| system show the map page. 
Basic Flow 3.| user choose a location by clicking on the map and click save button.
Basic Flow 4.| system save the location and show it on the map.
Basic Flow 5.| user click <= to go back to book detail page.
Exception | user want to specify location before accept the request
## User Story
30. US 09.02.01
As a borrower, I want to view the geo location of where to receive a book I will be borrowing. So that I can go to this location to accept owner handover the book
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     | US 09.02.01
Name   | ViewLocation
Participating Actors| borrower
Goal   | borrower view the geo location that owner specified
Trigger  | borrower click view location button
Precondition   | owner specify a location before
Postcondition   | borrower view the location owner specified
Basic Flow 1.| borrower click location button on the book detail page
Basic Flow 2.| system switch from book detail page to google map page, with signs of location of owner, borrower and pick-up location
Basic Flow 3.| After finishing checking location, user press <= to go back to book detail page.
Exception | borrower want to see the location that owner haven't specify. 

## User Story
31. Wow1

As a borrower, I want to rate the book I borrowed, which makes the rating of this book owned by other owners also change.

## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |Wow1
Name   |RateBook
Participating Actors   | Borrower
Goal   |to rate the book I borrowed.
Trigger | Borrower scans the ISBN code of a book and denotes it as available.
Precondition   |Borrower returns the book.
Postcondition   |The book is rated by the borrower. The rating of this book owned by other owners also changes.
Basic Flow 1.   |System prompts borrower to rate the book after the book is denoted as available by borrower.
Basic Flow 2.   |Borrower chooses how many stars he wants to give to the book.
Basic Flow 3.   |System updates the rating of the book.
Exception    |

## User Story
32. Wow2

As a borrower, I want to rate the owner of the book I borrowed.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |Wow2
Name   |RateOwner
Participating Actors   | Borrower
Goal   |to rate the owner of the book I borrowed.
Trigger | Borrower scans the ISBN code of a book and denotes it as available.
Precondition   |Borrower returns the book.
Postcondition   |The book's owner are rated by the borrower.
Basic Flow 1.   |System prompts borrower to rate the book's owner after the book is denoted as available by borrower.
Basic Flow 2.   |Borrower chooses how many stars he wants to give to the owner.
Basic Flow 3.   |System updates the book and its owner's rating.
Exception    |

## User Story
33. Wow3

As an owner, I want to rate the borrower that have borrowed my book and returned it.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |Wow3
Name   |RateBorrower
Participating Actors   |Owner
Goal   |to rate the borrower that have borrowed my book and returned it.
Trigger |Owner scans the ISBN code of a book and confirm he has it available.
Precondition   |Borrower returned the book.
Postcondition  |The borrower is rated by the owner.
Basic Flow 1.  |System prompts owner to rate the borrower after owner scans the code and has the book available.
Basic Flow 2.  |Owner chooses how many stars he wants to give to the borrower.
Basic Flow 3.  |System updates the borrower's rating.
Exception   |

## User Story
34. Wow4

As an owner or borrower, I want to see the rating of a book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |Wow4
Name   |SeeBookRating
Participating Actors   |Owner, borrower
Goal   |to see the rating of a book.
Trigger | User chooses a book.
Precondition   | 
Postcondition  | The ratings of the book is displayed.
Basic Flow 1.  | System shows the detail of the book chosen by the user.
Basic Flow 2.  | System shows the rating of this book.
Basic Flow 3.  |
Exception   |
## User Story
35. Wow5

As an owner, I want to see the rating of a borrower that requested my book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |Wow5
Name   |SeeBorrowerRating
Participating Actors   |Owner
Goal   |to see the rating of a borrower that requested my book.
Trigger |Owner chooses "request" option to see all requests.
Precondition   | Borrower sent a request to owner.
Postcondition  | The rating of each borrower is displayed beside his/her name.
Basic Flow 1.  | System displays rating of each borrower beside his/her name.
Basic Flow 2.  |
Basic Flow 3.  |
Exception   |

## User Story
36. Wow6

As an owner or borrower, I want to see the rating of the owner of a book.
## Use Case
TYPE   |   DESCRIPTION
-------|--------------
ID     |Wow6
Name   |SeeOwnerRating
Participating Actors   |Owner, borrower
Goal   |to see the rating of the owner of a book.
Trigger | User chooses a book.
Precondition   | 
Postcondition  | The ratings of the book and its owner are displayed.
Basic Flow 1.  | System shows the detail of the book chosen by the user.
Basic Flow 2.  | System displays the rating of the owner of the book.
Basic Flow 3.  | 
Exception   |