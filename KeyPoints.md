# online-library-mangement-system

An Online Library Management System that simplifies book management, issuing, returning, and tracking book availability through a user-friendly interface.
Stakeholder Admin:
                Student
                Library
# User-Stories

  us-1 As a Student,I want to serach books so that I can find study material easyily
  US-2: As a Student, I want to borrow and return books so that I can access learning resources
  US-3: As a Librarian, I want to manage book issues and returns so that I can maintain borrowing records.
  US-4: As a Librarian, I want to check book availability so that I can assist students.
  US-5: As an Admin, I want to add, update, and delete books so that I can manage the library collection.
  US-6: As an Admin, I want to manage student and librarian accounts so that I can control system access.

# Accpetance Criterial:-

            US 1 Student
                  Given the student is loggedin
                  When student search for book
                  Then matcing Book should be displayed
            US 2 Student
                      Given: The student is logged in and the book is available.
                      When: The student requests to borrow a book.
                      Then: The book should be issued successfully.
              US-3: Librarian 
                         Given: The librarian is logged in.
                        When: The librarian processes a book issue or return.
                        Then: The book records should be updated successfully.

            US-4: Librarian –
                    Given: The librarian is logged in.
                    When: The librarian searches for a book.
                    Then: The book availability status should be displayed.

              US-5: Admin – 
                      Given: The admin is logged in.
                         When: The admin adds, updates, or deletes a book.
                        Then: The book details should be updated in the system.

              US-6: Admin – 
                          Given: The admin is logged in.
                           When: The admin adds, updates, or removes a user account.
                          Then: The user information should be updated successfully.

                      
