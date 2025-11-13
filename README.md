# 📚 Library Management System (C Project)

A **console-based Library Management System** built using **C language**, designed to manage book records efficiently with features like adding, deleting, searching, issuing, and returning books.  
This project demonstrates the use of **file handling, structures, functions, and console manipulation** in C.

---

## 🧠 Overview

The Library Management System is a menu-driven application that allows users to:
- Add, delete, and edit book records  
- Search books by ID or name  
- Issue and return books  
- Track due dates and availability  
- View all books and issued books  
- Secure access with password authentication  

All records are stored in binary files, ensuring **data persistence** even after closing the program.

---

## ⚙️ Features

✅ Add new books  
✅ Delete and edit existing books  
✅ Search by book ID or name  
✅ Issue and return books with automatic due date  
✅ Password-protected access  
✅ Display all available books  
✅ Animated console interface with colors and cursor movement  

---

## 🧩 Technologies Used

| Category | Technology |
|-----------|-------------|
| Programming Language | **C** |
| IDE / Compiler | Code::Blocks / GCC |
| File Handling | Binary File I/O (`fread`, `fwrite`, `fseek`, `rewind`) |
| Console Manipulation | `gotoxy()` using `<windows.h>` |
| Platform | Windows |

---


---

## 🧮 How It Works

1. **Login**  
   - Default password: `group1`  
   - User must log in to access the system.

2. **Main Menu Options**  
   - Add Books  
   - Delete Books  
   - Search Books  
   - Issue / Return Books  
   - Edit Book Records  
   - View Credits / Exit  

3. **Data Handling**  
   - Uses structures to store details such as:
     ```c
     struct books {
         int id;
         char name[20];
         char Author[20];
         int quantity;
         float Price;
         int rackno;
     };
     ```
   - File I/O ensures permanent storage using `fwrite()` and `fread()`.

---


---

## 👨‍💻 Developer

**Ritesh**  
B.Tech in Electrical and Electronics Engineering (EEE)  
Indian Institute of Technology (IIT) Patna  
📧 [ritesh30052005@gmail.com](mailto:ritesh30052005@gmail.com)  
🔗 [GitHub Profile](https://github.com/Ritesh1coder)

---

## 🏗️ How to Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Ritesh1coder/library-management.git




