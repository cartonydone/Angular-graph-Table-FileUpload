# Angular Dashboard Application

<div align="center">

![Project Views](https://api.visitorbadge.io/api/visitors?path=https%3A%2F%2Fgithub.com%2Fpriyanshu-angular-dashboard&label=Project%20views&countColor=%23263759&style=flat-square&labelStyle=none)

**A modern, feature-rich Angular application with interactive dashboards, data management, and file upload capabilities**

[Features](#features) • [Tech Stack](#tech-stack) • [Getting Started](#getting-started) • [Project Structure](#project-structure) • [Contact](#contact)

</div>

---

## 📋 Overview

This Angular application demonstrates modern web development practices with a focus on data visualization, table management, and user interaction. Built with Angular 16 and Material Design, it provides a clean, intuitive interface for managing data and visualizing information through interactive charts and graphs.

## ✨ Features

### 🔐 Authentication System
- **User Registration & Login**: Secure signup and signin functionality
- **Route Protection**: Auth guards to protect private routes
- **Session Management**: Persistent authentication state using local storage

### 📊 Interactive Dashboard
- **Multiple Chart Types**: 
  - Stacked Bar Charts for comparative data visualization
  - Pie Charts for proportional data display
  - Line Charts for trend analysis
- **Real-time Updates**: Dynamic data rendering using Chart.js
- **Responsive Design**: Mobile-friendly layouts that adapt to all screen sizes

### 📋 Advanced Data Table
- **CRUD Operations**: 
  - View, edit, and delete data entries
  - Inline editing with Material Design dialogs
- **Material Design Integration**: Professional UI components from Angular Material
- **Reactive Updates**: Real-time table updates after data modifications

### 📁 File Upload System
- **Drag & Drop Support**: Intuitive file selection
- **Progress Tracking**: Visual progress bar with percentage display
- **File Validation**: Client-side file type and size validation
- **Simulated Upload**: Progress simulation for demonstration purposes

### 🎨 Modern UI/UX
- **Minimalist Design**: Clean and uncluttered interface
- **Sidebar Navigation**: Easy access to all application features
- **Bootstrap Integration**: Responsive grid system and components
- **Material Icons**: Consistent iconography throughout the app

## 🛠️ Tech Stack

### Frontend Framework
- **Angular 16.2.0**: Modern TypeScript-based framework
- **TypeScript 5.1.3**: Type-safe development
- **RxJS 7.8.0**: Reactive programming with observables

### UI Libraries
- **Angular Material 16.2.12**: Material Design components
- **Bootstrap 5.3.2**: Responsive CSS framework
- **Bootstrap Icons 1.11.2**: Comprehensive icon library

### Data Visualization
- **Chart.js 4.4.0**: Flexible charting library
- **ngx-datatable 20.1.0**: Feature-rich data tables

### Development Tools
- **Angular CLI 16.2.6**: Command-line interface for Angular
- **Karma & Jasmine**: Testing framework
- **TypeScript Compiler**: ES2022 target compilation

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher)
- **npm** (v8 or higher)
- **Angular CLI** (v16 or higher)

```bash
# Install Angular CLI globally
npm install -g @angular/cli
```

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   ng serve
   ```

4. **Open your browser**
   Navigate to `http://localhost:4200/`

### Build for Production

```bash
# Build the project
npm run build

# Build with production configuration
ng build --configuration production
```

The build artifacts will be stored in the `dist/` directory.

### Running Tests

```bash
# Run unit tests
npm test

# Run tests with code coverage
ng test --code-coverage
```

## 📁 Project Structure

```
frontend/
├── src/
│   ├── app/
│   │   ├── auth-service.service.ts       # Authentication service
│   │   ├── auth.guard.ts                 # Route guard for protected routes
│   │   ├── dashboard/                    # Dashboard component with charts
│   │   │   ├── dashboard.component.ts
│   │   │   ├── dashboard.component.html
│   │   │   └── dashboard.component.css
│   │   ├── datatable/                    # Data table with CRUD operations
│   │   │   ├── datatable.component.ts
│   │   │   ├── data-table.service.ts
│   │   │   ├── data-table.model.ts
│   │   │   └── edit-dialog/              # Edit dialog component
│   │   ├── file-upload/                  # File upload component
│   │   │   ├── file-upload.component.ts
│   │   │   ├── file-upload.component.html
│   │   │   └── file-upload.component.css
│   │   ├── sidebar/                      # Navigation sidebar
│   │   │   ├── sidebar.component.ts
│   │   │   ├── sidebar.component.html
│   │   │   └── sidebar.component.css
│   │   ├── signin/                       # User login
│   │   ├── signup/                       # User registration
│   │   ├── app-routing.module.ts         # Application routes
│   │   ├── app.component.ts              # Root component
│   │   └── app.module.ts                 # Root module
│   ├── assets/                           # Static assets
│   ├── index.html                        # Main HTML file
│   ├── main.ts                           # Application entry point
│   └── styles.css                        # Global styles
├── angular.json                          # Angular workspace configuration
├── package.json                          # Project dependencies
├── tsconfig.json                         # TypeScript configuration
└── README.md                             # Project documentation
```

## 🎯 Key Components

### Authentication Flow
1. **Signup**: Users create an account with username and password
2. **Credentials Storage**: Credentials are stored in local storage
3. **Signin**: Users authenticate with stored credentials
4. **Protected Routes**: Auth guard prevents unauthorized access
5. **Logout**: Clears authentication state and redirects to signup

### Dashboard Features
- **Stacked Bar Chart**: Compares multiple datasets across categories
- **Pie Chart**: Shows proportional distribution of data
- **Line Chart**: Displays trends over time periods

### Data Table Operations
- **View**: Display all data entries in a Material table
- **Edit**: Open dialog to modify entry details
- **Delete**: Remove entries with confirmation
- **Refresh**: Automatically updates after any operation

## 🎨 Styling & Theming

The application uses a combination of:
- **Angular Material** with Indigo-Pink theme
- **Bootstrap 5** for responsive layouts
- **Custom CSS** for component-specific styling

## 🔒 Security Considerations

**Note**: This is a demonstration project. For production use:
- Implement proper backend authentication
- Use secure password hashing (bcrypt, argon2)
- Add JWT tokens for stateless authentication
- Implement HTTPS for all communications
- Add input validation and sanitization
- Use environment variables for sensitive data

## 📱 Responsive Design

The application is fully responsive and tested on:
- ✅ Desktop (1920x1080 and above)
- ✅ Laptop (1366x768)
- ✅ Tablet (768x1024)
- ✅ Mobile (375x667 and above)

## 🔧 Configuration

### Angular Configuration
- **Build Optimizer**: Enabled for production
- **Source Maps**: Enabled for development
- **Bundle Budgets**: 500kb warning, 1mb error

### TypeScript Configuration
- **Target**: ES2022
- **Strict Mode**: Enabled
- **Decorators**: Experimental decorators enabled

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start development server |
| `npm run build` | Build for production |
| `npm test` | Run unit tests |
| `npm run watch` | Build in watch mode |
| `ng serve` | Start dev server (alternative) |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 👤 Contact

**Priyanshu Singh**

- 📧 Email: [Contact via GitHub](ps2001@bu.edu)
- 📱 Phone: +1 617 937 9810


## 🙏 Acknowledgments

- Angular Team for the amazing framework
- Material Design for the UI components
- Chart.js for data visualization
- Bootstrap team for the CSS framework
- The open-source community

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Priyanshu Singh

</div>
