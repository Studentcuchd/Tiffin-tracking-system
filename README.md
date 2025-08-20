🍽️ Tiffin Tracking System

A simple web-based tiffin tracking system to manage daily tiffin records, calculate costs, and split expenses among multiple people.
The project is built using HTML, CSS, and JavaScript with localStorage for data persistence.

🚀 Features

Add Daily Records: Track morning and evening tiffins with cost.

Select Consumers: Mark who ate each tiffin (supports multiple people).

Daily & Monthly Summary: View today’s total, monthly total, and count of morning/evening tiffins.

Automatic Cost Calculation:

Morning Tiffin → ₹70 each

Evening Tiffin → ₹60 each

Monthly Report:

Grand total

Individual consumption breakdown

Payment distribution

Data Persistence: Records are stored in the browser’s localStorage.

Responsive Design: Works on desktop and mobile.

🛠️ Technologies Used

HTML5 – Structure of the app

CSS3 – Responsive and modern UI with gradients & shadows

Vanilla JavaScript – Logic for adding, deleting, calculating, and displaying records

LocalStorage API – To save records month-wise

📂 Project Structure
Tiffin-Tracking-System/
│── index.html   # Main application file (includes CSS + JS inside)

▶️ How to Use

Open index.html in any modern browser.

Select date, tiffin count, and eaters.

Click Add Tiffin Record.

Use the monthly selector to navigate different months.

Click Calculate Individual Shares to see payment breakdown.

📊 Example

Day 1:

2 Morning tiffins → Parag & Gaurav

1 Evening tiffin → Rohan

System Output:

Total = ₹200

Splits cost fairly among selected individuals

🔮 Future Improvements

Export records to Excel/PDF

Add authentication for multiple users

Cloud database integration (Firebase/MongoDB)

Support for customizable tiffin prices
