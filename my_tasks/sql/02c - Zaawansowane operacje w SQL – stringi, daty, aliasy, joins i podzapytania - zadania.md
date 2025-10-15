Skorzystaj z bazy `library.db`

---

Dodatkowe informacje:
  
  * maksymalny czas wypożyczenia - 25 dni
  * opłata za każdy dzień zwłoki - 0,50 PLN

---

1. Oblicz liczbę użytkowników biblioteki

SELECT Count(users.ID) AS 'User count' FROm users;

2. Oblicz liczbę użytkowników biblioteki aktywnych w 2018 r.

SELECT Count(user_id) AS 'User count' FROm borrowings WHERE STRFTIME('%Y', borrow_date) = '2018';

3. Podaj listę użytkowników, którzy w 2010 r. pożyczyli więcej niż 3 książki

SELECT COUNT(user_id)
FROM (
    SELECT user_id
    FROM borrowings
    WHERE STRFTIME('%Y', borrow_date) = '2010'
    GROUP BY user_id
    HAVING COUNT(book_id) > 3
) AS filtered_users;



