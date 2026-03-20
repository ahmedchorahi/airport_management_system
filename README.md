# ✈️ Airport Management System

A simple console-based C++ application to manage airport flight schedules. This project serves as a foundational demonstration of Object-Oriented Programming (OOP) concepts in C++, including classes, arrays, and basic CRUD (Create, Read, Update, Delete) operations.

## ✨ Features

- **View Flights:** Display all currently scheduled flights in a clean, tabular format including Airline Name, Number, Passengers, Arrival, and Departure times.
- **Search Flights:** Easily find a specific flight using its Airline Name or Flight Number.
- **Add Flights:** Insert new flights at the beginning, end, or a specific position in the schedule.
- **Remove Flights:** Delete existing flights from the beginning, end, or a specific position.

## 🛠️ Technologies Used

- **Language:** C++
- **Core Concepts:** Classes, Arrays, Loops, Control Structures

## 🚀 Getting Started

### Prerequisites

To compile and run this program, you will need a C++ compiler installed on your system.
- **Windows:** [MinGW (GCC)](https://www.msys2.org/) or IDEs like Dev-C++, Code::Blocks, Visual Studio.
- **Linux/macOS:** `g++` command line tools.

### Installation & Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ahmedchorahi/airport_management_system.git
   ```

2. **Navigate to the project directory:**
   ```bash
   cd Airport-Management-System
   ```

3. **Compile the source code:**
   ```bash
   g++ Sourcecode.cpp -o AirportManagement
   ```

4. **Run the executable:**
   - **Windows:**
     ```cmd
     AirportManagement.exe
     ```
   - **Linux/macOS:**
     ```bash
     ./AirportManagement
     ```

## 🎮 How to Use

Upon running the application, you will be presented with an interactive main menu:

```text
Enter 1 for Travarse
Enter 2 for Searching
Enter 3 for Insertion
Enter 4 for Deletion
Enter 5 to End the Program
___________________________________________________________________________
Enter Your Choice: 
```

Simply type the number corresponding to your desired action and press **Enter**. Follow the on-screen prompts to manage the flight data dynamically.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! If you are looking to improve the project, here are a few ideas:
- **Dynamic Data Structures:** Replace fixed-size arrays (`int Passenger[6]`) with `std::vector` for limitless flight entries.
- **Input Validation:** Add error handling to ensure text isn't entered when a number is expected.
- **Data Persistence:** Implement File I/O to save schedule changes to a `.txt` or `.csv` file so data isn't lost on exit.

Feel free to open an issue or submit a pull request!

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).
