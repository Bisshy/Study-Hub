# 🎓 Study Hub

### Your Personal Student Productivity Companion

<p align="center">
  <img src="src/assets/images/mastericon.png" alt="Study Hub Logo" width="120" />
</p>

<p align="center">
  Organize Your Studies. Manage Your Tasks. Stay Productive.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Project Status" />
  <img src="https://img.shields.io/badge/Ionic-Framework-3880FF?style=for-the-badge&logo=ionic&logoColor=white" alt="Ionic" />
  <img src="https://img.shields.io/badge/Angular-Framework-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-Language-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Capacitor-Mobile%20Runtime-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor" />
  <img src="https://img.shields.io/badge/Android-Platform-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Bisshy/Study-Hub?style=social" alt="GitHub Stars" />
  <img src="https://img.shields.io/github/forks/Bisshy/Study-Hub?style=social" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/issues/Bisshy/Study-Hub" alt="GitHub Issues" />
  <img src="https://img.shields.io/github/v/release/Bisshy/Study-Hub" alt="Latest Release" />
</p>

---

## 📖 About Study Hub

**Study Hub** is a student productivity application designed to help students organize their academic activities, manage daily tasks, monitor their productivity, and keep their academic lives organized in one place.

Built with **Ionic Angular** and powered by **Supabase**, Study Hub provides a responsive experience across web and Android devices.

## 🌐 Live Demo

Try Study Hub directly in your browser:

**[Launch Study Hub](https://bisshy.github.io/Study-Hub/)**

## 📸 App Screenshots

Here are some previews of the Study Hub application.

|              Welcome / Login              |                    Dashboard                    |
| :---------------------------------------: | :---------------------------------------------: |
|  ![Login Screen](screenshots/login.png)   |     ![Dashboard](screenshots/dashboard.png)     |
|             **Registration**              |                    **Tasks**                    |
| ![Registration](screenshots/register.png) |         ![Tasks](screenshots/tasks.png)         |
|                **Profile**                |                **Notifications**                |
|    ![Profile](screenshots/profile.png)    | ![Notifications](screenshots/notifications.png) |

## ✨ Features

- **User Authentication:** Secure registration, login, and account management powered by Supabase.
- **Dashboard:** A central space for accessing important student activities and productivity information.
- **Task Management:** Create, organize, and manage academic tasks.
- **Student Profile:** Manage personal profile information and profile photographs.
- **Notifications:** Access task-related notifications and reminders.
- **Profile Photo Management:** Select profile photographs using the device camera or gallery.
- **Responsive Design:** A mobile-first interface that adapts to different screen sizes.
- **Android Support:** Native Android integration through Capacitor.

## 🛠️ Technologies Used

| Technology              | Purpose                            |
| ----------------------- | ---------------------------------- |
| Angular                 | Frontend framework                 |
| Ionic Framework         | UI components and mobile interface |
| TypeScript              | Application programming            |
| SCSS                    | Styling                            |
| Supabase                | Backend services                   |
| PostgreSQL              | Database                           |
| Supabase Auth           | Authentication                     |
| Supabase Storage        | File and profile photo storage     |
| Supabase Edge Functions | Server-side backend operations     |
| Capacitor               | Native Android integration         |
| Git & GitHub            | Version control                    |

## 📁 Project Structure

```text
Study-Hub/
├── android/
├── public/
├── screenshots/
│   ├── login.png
│   ├── dashboard.png
│   ├── register.png
│   ├── tasks.png
│   ├── profile.png
│   └── notifications.png
├── src/
│   ├── app/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── shared/
│   │   └── ...
│   ├── assets/
│   ├── environments/
│   └── theme/
├── capacitor.config.ts
├── angular.json
├── ionic.config.json
├── package.json
└── README.md
```

_The structure above is representative; individual folders may differ as the project evolves._

## 🚀 Getting Started

### Prerequisites

Install the following:

- Node.js (LTS)
- npm
- Git
- Ionic CLI
- Android Studio (for Android development)

### 1. Clone the repository

```bash
git clone https://github.com/Bisshy/Study-Hub.git
cd Study-Hub
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Supabase

Configure your Supabase project credentials in the appropriate environment files.

Example configuration:

```typescript
export const environment = {
  production: true,
  supabase: {
    url: "YOUR_SUPABASE_PROJECT_URL",
    publishableKey: "YOUR_SUPABASE_PUBLISHABLE_KEY",
  },
};
```

Never commit private service-role keys, database passwords, or other privileged credentials.

### 4. Run the application

```bash
ionic serve
```

The application will be available locally in your browser, usually at:

`http://localhost:8100`

If Ionic uses a different port, use the address displayed in your terminal.

## 📱 Building for Android

Build the web application:

```bash
ionic build
```

Synchronize the Android project:

```bash
npx cap sync android
```

Open Android Studio:

```bash
npx cap open android
```

From Android Studio, generate a signed APK or Android App Bundle (AAB) for distribution.

## 🌐 Backend

Study Hub uses Supabase for:

- User authentication and account management.
- PostgreSQL database operations.
- User profile management.
- File and profile photo storage.
- Edge Functions for server-side operations.
- Backend notification processing.

## 🔐 Security

- Supabase Row Level Security (RLS) should protect user-specific records.
- Never expose service-role credentials in frontend code.
- Keep production environment credentials secure.
- Validate and authorize sensitive database operations on the backend.
- Use appropriate access policies for Supabase Storage.

## 📦 Distribution

Study Hub is designed to support:

- Android APK distribution.
- Google Play Store publication.
- Web deployment.

## 🗺️ Future Improvements

- Additional productivity analytics.
- Enhanced notification management.
- Offline task support and synchronization.
- Additional student productivity tools.
- Improved application settings.

## 👨‍💻 Development

Study Hub is an evolving project. Features and improvements are being developed continuously.

## 📄 License

No license has currently been specified. A suitable open-source or proprietary license will be added when the project's distribution and usage terms are finalized.

---

<p align="center">
  <b>Study Hub</b><br/>
  Organize Your Studies. Manage Your Tasks. Stay Productive.
</p>
