🏥 Patient Dashboard

A responsive Patient Health Dashboard built with React, Vite, and Tailwind CSS, displaying patient data (Jessica Taylor) in a clean and modern UI.
This project was developed as part of a front-end skills test scenario inspired by the Coalition Technologies FED Challenge.

🚀 Features

🧠 Static data for Jessica Taylor

📊 Blood pressure graph built with Recharts

🧾 Diagnosis list and patient information cards

📱 Fully responsive layout using Tailwind CSS

🎨 UI inspired by Adobe XD mockup

🧍 Sidebar with dummy patient names (Jessica, Emily, Ryan, etc.)

🧩 Tech Stack
Category	Tools
Framework	React
 (Vite)
Styling	Tailwind CSS

Charts	Recharts

Package Manager	npm
Language	JavaScript (ES6+)
🛠️ Installation

Clone or extract the project folder

cd patient-dashboard


Install dependencies

npm install


Run the development server

npm run dev


Open in browser

http://localhost:5173/

📁 Folder Structure
patient-dashboard/
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
├── README.md
└── src/
    ├── index.css
    ├── main.jsx
    ├── App.jsx
    └── components/
        ├── Sidebar.jsx
        ├── Header.jsx
        ├── PatientInfo.jsx
        ├── ChartSection.jsx
        └── DiagnosisList.jsx

🧬 Sample Data (Static)
{
  name: "Jessica Taylor",
  gender: "Female",
  age: 28,
  date_of_birth: "1996-08-23",
  phone_number: "(415) 555-1234",
  emergency_contact: "(415) 555-5678",
  insurance_type: "Sunrise Health Assurance"
}

📈 Preview

Once the app runs, you’ll see:

Sidebar (patients)

Header (search bar & settings)

Main section with Jessica Taylor’s health summary and chart
