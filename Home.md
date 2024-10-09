*This page was generated from a script at 10:35 9.Okt.2024*
## Tables
### [dbo.authors](#dbo.authors)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **authorId** ★ |  | INT IDENTITY | ☐ |
| **firstName** |  | NVARCHAR(255) | ☐ |
| **lastName** |  | NVARCHAR(100) | ☐ |
| **country** |  | NVARCHAR(100) | ☐ |
| **birthdate** |  | DATE | ☐ |
| **dateOfDeath** |  | DATE | ☑ |
### [dbo.book_authors](#dbo.book_authors)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **id** ★ |  | INT IDENTITY | ☐ |
| **bookId** |  | INT | ☐ |
| **authorId** |  | INT | ☐ |
### [dbo.book_categories](#dbo.book_categories)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **id** ★ |  | INT IDENTITY | ☐ |
| **bookId** |  | INT | ☐ |
| **categoryId** |  | INT | ☐ |
### [dbo.book_publishers](#dbo.book_publishers)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **id** ★ |  | INT IDENTITY | ☐ |
| **bookId** |  | INT | ☐ |
| **publisherId** |  | INT | ☐ |
### [dbo.books](#dbo.books)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **bookId** ★ |  | INT IDENTITY | ☐ |
| **title** |  | NVARCHAR(255) | ☐ |
| **isbn** |  | NVARCHAR(50) | ☐ |
| **publicationYear** |  | DATE | ☐ |
| **copiesAvailable** |  | INT | ☐ |
### [dbo.categories](#dbo.categories)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **categoryId** ★ |  | INT IDENTITY | ☐ |
| **categoryName** |  | NVARCHAR(100) | ☐ |
### [dbo.loans](#dbo.loans)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **loanId** ★ |  | INT IDENTITY | ☐ |
| **memberId** |  | INT | ☐ |
| **bookId** |  | INT | ☐ |
| **loanDate** |  | DATE | ☐ |
| **returnDate** |  | DATE | ☑ |
| **dueDate** |  | DATE | ☐ |
| **isReturned** |  | BIT | ☐ |
### [dbo.members](#dbo.members)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **memberId** ★ |  | INT IDENTITY | ☐ |
| **firstName** |  | NVARCHAR(255) | ☐ |
| **lastName** | Make sure email is unique. | NVARCHAR(255) | ☐ |
| **email** |  | NVARCHAR(255) | ☐ |
| **phonenumber** |  | NVARCHAR(20) | ☐ |
| **address** |  | NVARCHAR(255) | ☐ |
| **joinDate** |  | DATE | ☐ |
### [dbo.notifications](#dbo.notifications)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **id** ★ |  | INT IDENTITY | ☐ |
| **memberId** |  | INT | ☑ |
| **loanId** |  | INT | ☑ |
| **memberName** |  | NVARCHAR(255) | ☑ |
| **phoneNumber** |  | NVARCHAR(20) | ☑ |
| **loanDate** |  | DATE | ☑ |
| **dueDate** |  | DATE | ☑ |
| **daysOverdue** |  | INT | ☑ |
### [dbo.publishers](#dbo.publishers)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **publisherId** ★ |  | INT IDENTITY | ☐ |
| **name** |  | NVARCHAR(255) | ☐ |
| **street** |  | NVARCHAR(255) | ☐ |
| **zip** |  | NVARCHAR(20) | ☐ |
| **country** |  | NVARCHAR(255) | ☐ |
### [dbo.returns](#dbo.returns)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **returnId** ★ |  | INT IDENTITY | ☐ |
| **loanId** |  | INT | ☐ |
| **returnDate** |  | DATE | ☐ |
| **fee** |  | DECIMAL | ☐ |
### [dbo.users](#dbo.users)
| Column name | Description | Data type | Allow NULLs |
| ------- | ------- | ------- | ------- |
| **userId** ★ |  | INT IDENTITY | ☐ |
| **userName** |  | NVARCHAR(100) | ☐ |
| **password** |  | NVARCHAR(255) | ☐ |
| **role** |  | NVARCHAR(50) | ☐ |
## Views
### dbo.activeInactiveMembers ```` --VIEW: Überblick aktive und inaktive Mitglieder CREATE VIEW activeInactiveMembers AS SELECT      m.memberId,     m.firstName + ' ' + m.lastName AS fullName,     CASE          WHEN MAX(l.loanDate) >= DATEADD(MONTH, -6, GETDATE()) THEN 'Active'         ELSE 'Inactive'     END AS memberStatus,     MAX(l.loanDate) AS lastLoanDate FROM      members m LEFT JOIN      loans l ON m.memberId = l.memberId GROUP BY      m.memberId, m.firstName, m.lastName;   -- Aufruf der view -- SELECT * FROM activeInactiveMembers; ```` 
### dbo.memberLoanActivity ```` -- VIEW: Anzahl der ausleihen pro Mitglied CREATE VIEW memberLoanActivity AS SELECT      m.memberId,     m.firstName + ' ' + m.lastName AS name,     COUNT(l.loanId) AS loanCount FROM      members m LEFT JOIN      loans l ON m.memberId = l.memberId GROUP BY      m.memberId, m.firstName, m.lastName;   -- View aufrufen und absteigend sortieren -- SELECT * FROM popmemberLoanActivity ORDER BY loanCount DESC; ```` 
### dbo.memberReliability ```` --VIEW: Zuverlässigkeit der Rückgabe (Mitglieder mit niedrigsten je gezahlten Mahngebühren) CREATE VIEW memberReliability AS SELECT      m.memberId,     m.firstName + ' ' + m.lastName AS fullName,     COUNT(r.loanId) AS lateReturns,     SUM(r.fee) AS totalFees,     CASE WHEN COUNT(l.loanId) = 0 THEN 0           ELSE (1.0 - (CAST(COUNT(r.loanId) AS FLOAT) / COUNT(l.loanId))) * 100 END AS reliabilityPercentage FROM      members m LEFT JOIN      loans l ON m.memberId = l.memberId LEFT JOIN      returns r ON l.loanId = r.loanId AND r.fee > 0 GROUP BY      m.memberId, m.firstName, m.lastName;  -- View aufrufen und absteigend sortieren nach reliabilityPercentage und totalFees -- SELECT * FROM memberReliability ORDER BY reliabilityPercentage DESC, totalFees ASC; ```` 
### dbo.overdueLoans ```` --VIEW: Bericht über alle fälligen Rückgaben CREATE VIEW overdueLoans AS SELECT      m.memberId,     m.firstName + ' ' + m.lastName AS fullName,     b.bookId,     b.title,     l.loanDate,     l.dueDate,     DATEDIFF(DAY, l.dueDate, CAST(GETDATE() AS DATE)) AS daysOverdue FROM      loans l JOIN      members m ON l.memberId = m.memberId JOIN      books b ON l.bookId = b.bookId WHERE      l.isReturned = 0 AND l.dueDate < CAST(GETDATE() AS DATE);  -- Aufruf der view --SELECT * FROM overdueLoans; ```` 
### dbo.popularBooks ```` -- VIEW: am häufigsten ausgeliehene Bücher, absteigend sortiert CREATE VIEW popularBooks AS SELECT      b.bookId,     b.title,     a.firstName + ' ' + a.lastName AS author,     COUNT(l.loanId) AS borrowCount FROM      books b JOIN     book_authors ba ON ba.bookId = b.bookId JOIN     authors a ON a.authorId = ba.authorId JOIN      loans l ON b.bookId = l.bookId GROUP BY      b.bookId, b.title, a.firstName, a.lastName ```` 
## Stored procedures
**addMember_proc** 
**getALLMemberLoans_proc** 
**loanBook_proc** 
**returnBook_proc** 
**testDatabase_proc** 
