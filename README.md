# Task-4
CREATE DATABASE LibraryDB;
USE LibraryDB;
CREATE TABLE Books (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(150),
    author VARCHAR(100),
    available_status VARCHAR(10) DEFAULT 'Yes'
);
CREATE TABLE Members (
    member_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);
CREATE TABLE Loans (
    loan_id INT PRIMARY KEY AUTO_INCREMENT,
    book_id INT,
    member_id INT,
    loan_date DATE,
    due_date DATE,
    FOREIGN KEY (book_id) REFERENCES Books(book_id),
    FOREIGN KEY (member_id) REFERENCES Members(member_id)
);
INSERT INTO Books (title, author, available_status) 
VALUES 
('The Great Gatsby', 'F. Scott Fitzgerald', 'Yes'),
('1984', 'George Orwell', 'No'),
('To Kill a Mockingbird', 'Harper Lee', 'Yes');
INSERT INTO Members (name, email) 
VALUES 
('Alice Smith', 'alice@email.com'),
('Bob Jones', 'bob@email.com');
INSERT INTO Loans (book_id, member_id, loan_date, due_date) 
VALUES 
(2, 1, '2026-05-15', '2026-05-29');
SELECT title, author FROM Books WHERE available_status = 'Yes';

***OUTPUT***

title.                  author
The Great Gatsby.       F. Scott Fitzgerald
To Kill a Mockingbird   Harper Lee
