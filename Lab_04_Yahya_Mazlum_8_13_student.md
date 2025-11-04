# Lab 4 - Bash Shell (Part 2)
*Student: Yahya Mazlum*  
*Course: Developer Tools*

This is lab 4 part 2. I used find command in terminal.

---

## Exercise 8
find empty files in home folders  
find /home -type f -empty

---

## Exercise 9
find all files in my home and save to file  
find "$HOME" -type f > "$HOME/my_files.txt"

---

## Exercise 10
find all files that belong to me  
find / -user "$USER" 2>/dev/null

---

## Exercise 11
find files changed last day  
find ~ -type f -mtime -1

---

## Exercise 12
find files in /usr with mozilla in name  
find /usr -type f -name '*mozilla*'

---

## Exercise 13
find folders named bin in /usr  
find /usr -type d -name bin

---

done all
