# Student Behavior Dashboard

## Project Description

The Student Behavior Dashboard is a comprehensive web application designed to help educators and administrators monitor, analyze, and manage student behavior and academic performance. Built with React and Vite, this dashboard provides a centralized platform to track key metrics, identify at-risk students through clustering, manage behavior rules, and maintain detailed student profiles. The application currently utilizes mock data for demonstration purposes, offering a robust frontend experience for visualizing student data.

## Features

- **Dashboard Overview:** A central hub displaying critical metrics such as total students, positive behaviors, behavioral issues, students at risk, attendance rates, and academic snapshots. It also includes quick actions and a recent behavior log.

- **Student Clustering:** Advanced analytics to group students based on behavioral patterns, attendance records, and academic performance. This feature helps in identifying students who may require intervention or those with high potential. Filters allow for analysis by date range, school year, and grade level.

- **Student Profiles:** Detailed individual student profiles providing a holistic view of their academic and behavioral history. Each profile includes an overview, behavior incidents, notes, attendance, GPA summaries, and discipline trends.

- **Behavior Management:** A dedicated section for managing and editing behavior rules. Educators can define categories, severity levels, descriptions, and consequences for various behaviors.

- **Authentication:** A mock authentication system for secure access, supporting different user roles (Principal, Counselor, Teacher) with predefined demo credentials.

- **Settings:** User settings to manage account information, preferences, password policies, and profile photo uploads.

- **Help & Support:** An integrated help section with FAQs, quick links, and a support ticket submission form.

## Technologies Used

- **Frontend:** React.js

- **Build Tool:** Vite

- **Styling:** Tailwind CSS

- **Routing:** React Router DOM

- **Code Quality:** ESLint

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

Ensure you have the following installed:

- Node.js (LTS version recommended)

- npm or yarn

- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/mohamedosama2004/student-behavior-dashboard.git
   ```

1. Navigate into the project directory:

   ```bash
   cd student-behavior-dashboard
   ```

1. Install dependencies:

   ```bash
   npm install
   # or
   yarn install
   ```

### Running the Application

To start the development server:

```bash
npm run dev
# or
yarn dev
```

The application will typically run on `http://localhost:5173`.

## Demo Credentials

This application uses a mock authentication system. You can log in with the following credentials:

| Role | Email | Password |
| --- | --- | --- |
| Principal | `principal@school.edu` | `Admin123!` |
| Counselor | `counselor@school.edu` | `Counselor123!` |
| Teacher | `teacher@school.edu` | `Teacher123!` |

## Project Structure

```
student-behavior-dashboard/
├── public/
├── src/
│   ├── app/
│   │   └── router/         # Application routing definitions
│   ├── layouts/          # Common layouts for authentication and dashboard
│   ├── mocks/            # Mock data for various features (dashboard, clustering, students, behavior rules )
│   ├── pages/            # Individual page components (auth, dashboard, students, behavior management, clustering, settings, help)
│   └── utils/            # Utility functions
├── .eslintrc.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue.

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details. (Note: A `LICENSE` file is not currently present in the repository, but this is a common placeholder.)
