# Glossary and Information Sources
**Reference for reading and writing to firebase teatime database:** 
[reference from firebase website](https://firebase.google.com/docs/database/android/read-and-write)




## Open Source License

Copyright (c) [2019] [301TEAM19]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Glossary

TERM      |     DESCRIPTION
------   |--------------
Borrower  |    user who want to borrow books，user can be both borrower and owner.
Request   | when borrower want to borrow books, she/he need to send a request to owner that owner can make a decidion.
Notification| A pop out windows in the system screen notify user.
Accept | accept a borrower request means owner aggre to lend the book to the borrower. 
Hand over | owner can hand over book to borrower than the book is lend out, borrower can hand over book to ownerin the return process.
Receive | Borrower reveive a accepted book by scanning the ISBN code.
Available | When borrower return book by scanning the code, borrower need to denote the book status to available.
Geo location| A location in map that both owner and borrower can provide.
Borrow List | A list contain all books information that borrower currently borrowed.
Book describtion| Information relate to each book, incuding book title, ISBN code, rating, availability and so on. 

