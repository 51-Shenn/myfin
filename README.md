# MyFin - Small & Medium Enterprises Finance Management System

<p align="center">
  <img src="assets/MyFin.png" alt="MyFin Logo" width="200"/>
</p>

<p align="center">
  A comprehensive Flutter-based finance management application that helps users track expenses, manage documents, generate reports, and get AI-powered financial insights.
</p>

## 📱 Features

### 🔐 Authentication
- Email/Password authentication
- Google Sign-In integration
- Secure user session management via Firebase Auth

### 📊 Dashboard
- Real-time financial overview
- Expense tracking and categorization
- Visual charts and analytics using FL Chart
- Quick access to recent transactions

### 📄 Document Upload & Management
- Upload financial documents (receipts, invoices, bills)
- Image capture via camera or gallery
- File picker support for various document formats
- Document organization and categorization
- Cloud storage via Firebase Firestore

### 📈 Reports & Analytics
- Generate detailed financial reports
- Export reports to PDF and Excel formats
- Share reports via Share Plus
- Custom date range filtering
- Visual data representation with charts

### 🤖 AI Financial Assistant (FinAI)
- Powered by Google Generative AI
- Get personalized financial advice
- Analyze spending patterns
- Budget recommendations
- Natural language queries about your finances

### 👤 Profile Management
- User profile customization
- Phone number validation with international support
- Preferences and settings management
- Local data caching with Hive

### 👨‍💼 Admin Features
- Tax regulations management
- User management capabilities
- System configuration
- Administrative reporting

## 📸 Screenshots

<table>
  <tr>
    <td><img src="screenshots/login.png" alt="Login Screen" width="253"/></td>
    <td><img src="screenshots/dashboard.png" alt="Dashboard" width="250"/></td>
    <td><img src="screenshots/upload.png" alt="Document Upload" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>Login Screen</b></td>
    <td align="center"><b>Dashboard</b></td>
    <td align="center"><b>Document Upload</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/reports.png" alt="Reports" width="260"/></td>
    <td><img src="screenshots/insights.png" alt="AI Insights" width="250"/></td>
    <td><img src="screenshots/profile.png" alt="Profile" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>Reports & Analytics</b></td>
    <td align="center"><b>AI Financial Insights</b></td>
    <td align="center"><b>User Profile</b></td>
  </tr>
</table>

## 🛠️ Tech Stack

### Framework & Language
- **Flutter** (SDK ^3.10.1)
- **Dart**

### Backend & Database
- **Firebase Core** - Backend infrastructure
- **Firebase Auth** - Authentication
- **Cloud Firestore** - NoSQL database

### State Management
- **Flutter BLoC** (^9.1.0) - Business logic component pattern
- **Equatable** (^2.0.7) - Value equality

### AI & ML
- **Google Generative AI** (^0.4.0) - AI-powered financial insights

### UI Components
- **Convex Bottom Bar** (3.2.0) - Custom navigation
- **FL Chart** (^1.1.1) - Data visualization
- **Flutter Markdown Plus** (^1.0.5) - Markdown rendering
- **Intl Phone Field** (^3.2.0) - Phone number input

### File Handling
- **File Picker** (^10.3.7) - Document selection
- **Image Picker** (^1.2.1) - Camera/gallery access
- **PDF** (^3.10.8) - PDF generation
- **Printing** (^5.12.0) - Print functionality
- **Excel** (^4.0.6) - Excel file generation
- **Spreadsheet Decoder** (^2.2.0) - Excel parsing

### Storage & Caching
- **Hive** (^2.2.3) - Local NoSQL database
- **Hive Flutter** (^1.1.0) - Flutter integration
- **Shared Preferences** (^2.5.4) - Key-value storage
- **Path Provider** (^2.1.5) - File system paths

### Utilities
- **Intl** (^0.20.2) - Internationalization
- **UUID** (^4.5.2) - Unique identifiers
- **Flutter Dotenv** (^6.0.0) - Environment variables
- **Share Plus** (^12.0.1) - Native sharing

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (^3.10.1 or higher)
- Dart SDK
- Firebase account
- Android Studio / VS Code
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/myfin.git
   cd myfin
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Set up Firebase**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Add Android and iOS apps to your Firebase project
   - Download and place configuration files:
     - `google-services.json` in `android/app/`
     - `GoogleService-Info.plist` in `ios/Runner/`
   - Enable Authentication (Email/Password and Google Sign-In)
   - Enable Cloud Firestore

4. **Configure environment variables**
   - Create a `.env` file in the root directory
   - Add your API keys and configuration:
     ```env
     GEMINI_API_KEY=your_google_ai_api_key_here
     ```

5. **Generate launcher icons**
   ```bash
   flutter pub run flutter_launcher_icons
   ```

6. **Run the app**
   ```bash
   flutter run
   ```

## 📁 Project Structure

```
lib/
├── core/                       # Core utilities and shared resources
├── features/                   # Feature modules
│   ├── admin/                  # Admin management
│   ├── authentication/         # User authentication
│   ├── dashboard/              # Main dashboard
│   ├── fin_ai/                 # AI financial assistant
│   ├── profile/                # User profile
│   ├── report/                 # Report generation
│   └── upload/                 # Document upload & management
├── firebase_options.dart       # Firebase configuration
└── main.dart                   # App entry point
```

## 🏗️ Architecture

MyFin follows **Clean Architecture** principles with **BLoC pattern** for state management:

- **Presentation Layer**: UI components and BLoC/Cubit state management
- **Domain Layer**: Business logic and use cases
- **Data Layer**: Repositories and data sources (Firebase, local storage)