Crowdfunding Platform for Startups
📌 Overview

Crowdfunding Platform for Startups is a secure full-stack web application built with Spring Boot, Spring Security (JWT), React.js, and MySQL.
It connects users with organizations raising funds for various causes.

The platform provides role-based access control with three roles:

Admin → Manage organizations and monitor total funds raised.

Organization → Create campaigns, track funds, and view user contributions.

User → Invest in campaigns and support initiatives.

🛠️ Tech Stack

Frontend → React.js

Backend → Spring Boot, Spring Security (JWT)

Database → MySQL

Build Tools → Maven

Authentication → JWT-based secure authentication

✨ Features
🔑 Authentication & Security

Secure login and registration using JWT Authentication.

Role-based access control for Admin, Organization, and User.

👨‍💼 Admin Features

Add, update, and manage organizations.

Monitor total funds raised across all campaigns.

🏢 Organization Features

Create and manage crowdfunding campaigns.

Track funds raised for each initiative.

View user contributions.

👤 User Features

Browse campaigns created by organizations.

Invest/donate to campaigns securely.

Track personal contributions

Crowdfunding_Project/
│
├── backend/                # Spring Boot Application
│   ├── src/main/java/...   # Java source code
│   ├── src/main/resources/ # application.properties, static files
│   └── pom.xml             # Maven dependencies
│
├── frontend/               # React.js Frontend
│   ├── public/             # Static assets
│   ├── src/                # React components, pages, services
│   └── package.json        # Node dependencies
│
└── README.md               # Project Documentation
🚀 Installation & Setup
🔧 Backend (Spring Boot + MySQL)

Clone the repository:git clone https://github.com/<your-username>/Crowdfunding-Platform-for-Startups.git
Import the project into IntelliJ / Eclipse as a Maven project.

Configure MySQL database in application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/crowdfunding_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update

spring.jpa.hibernate.ddl-auto=update
Run the Spring Boot application.

🎨 Frontend (React.js)
Navigate to frontend folder:
cd frontend
Install dependencies:
npm install

Start the development server:
npm start


🏆 Future Enhancements

Online payment gateway integration.

Email/SMS notifications for donations.

Analytics dashboard for campaigns.

Mobile application support.

🤝 Contributing

Contributions are welcome! Please fork the repo and submit a pull request.

📜 License

This project is licensed under the MIT License.

