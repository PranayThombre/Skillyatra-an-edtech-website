# SkillYatra – Full-Stack EdTech Learning Platform 🚀

<p align="center">
  <b>A MERN Stack-Based Online Learning and Course Management Platform</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.2.0-blue?logo=react" />
  <img src="https://img.shields.io/badge/Node.js-Backend-green?logo=node.js" />
  <img src="https://img.shields.io/badge/Express.js-API-black?logo=express" />
  <img src="https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb" />
  <img src="https://img.shields.io/badge/Redux-State%20Management-purple?logo=redux" />
  <img src="https://img.shields.io/badge/Tailwind-CSS-blue?logo=tailwindcss" />
</p>

SkillYatra is a full-stack Educational Technology (EdTech) platform designed to connect students and instructors through an interactive online learning environment.

The platform allows students to discover courses, purchase learning content, access enrolled courses, track learning progress, and submit course ratings and reviews. Instructors can create, manage, and publish courses through a dedicated dashboard.

Built using the **MERN stack (MongoDB, Express.js, React.js, and Node.js)**, SkillYatra integrates JWT authentication, OTP-based email verification, Razorpay payment processing, Cloudinary media management, and Redux Toolkit for application state management.

The project demonstrates practical full-stack development concepts, REST API integration, role-based authorization, database operations, third-party service integration, and frontend-backend communication.

🌐 **Live Demo:** [SkillYatra – EdTech Website](https://skillyatra-an-edtech-website.vercel.app/)

📂 **GitHub Repository:** [Skillyatra-an-edtech-website](https://github.com/PranayThombre/Skillyatra-an-edtech-website)

---

## 📖 Table of Contents

1. Project Overview
2. Problem Statement
3. Project Objectives
4. Key Features
5. System Architecture
6. Application Workflow
7. Technology Stack
8. Student and Instructor Modules
9. Backend API Structure
10. Project Directory Structure
11. Database Design
12. Installation and Setup
13. Environment Configuration
14. Running the Application
15. Application Testing and Verification
16. Security Implementation
17. Contributing
18. Author

---

## 1. Project Overview

SkillYatra is an online learning platform that provides an environment where instructors can share their knowledge and students can learn through structured digital courses.

Traditional learning platforms often require separate systems for course management, student enrollment, payments, content delivery, and user management.

SkillYatra brings these functionalities together into a single web application.

The application follows a client-server architecture:

- **Frontend:** Provides the user interface and handles user interactions.
- **Backend:** Processes business logic, authentication, course operations, and payments.
- **Database:** Stores users, courses, profiles, enrollment information, and other application data.
- **Third-Party Services:** Support payment processing, media storage, and email communication.

### Real-World Use Case

Consider an instructor who wants to publish a programming course.

1. The instructor registers on SkillYatra.
2. The instructor accesses the instructor dashboard.
3. The instructor creates a course and adds sections and video content.
4. Course information is stored in MongoDB.
5. Course media is uploaded using Cloudinary.
6. Students browse the available courses.
7. Students select a course and proceed to checkout.
8. Razorpay processes the payment.
9. After payment verification, the student is enrolled in the course.
10. The student accesses the course content and tracks learning progress.

This workflow demonstrates how frontend, backend, database, authentication, and external services work together in a full-stack application.

---

## 2. Problem Statement

Traditional educational environments may involve disconnected systems for course creation, content distribution, enrollment, and payment processing.

This creates difficulties for both instructors and students.

**Problems addressed by SkillYatra:**

- Instructors need a centralized platform to create and manage educational content.
- Students need an organized way to discover and access courses.
- Course enrollment and payment processing require a reliable workflow.
- User authentication and authorization are essential for protecting account information.
- Course content needs a structured format for managing sections and lessons.
- Students need a way to monitor their course progress.
- Students need a platform to provide feedback through ratings and reviews.

**Solution:**

SkillYatra provides an integrated web application that combines course management, student enrollment, authentication, payment processing, and learning progress tracking.

---

## 3. Project Objectives 🎯

The main objectives of this project are:

1. Develop a full-stack web application using the MERN stack.
2. Implement secure user registration and login.
3. Support different user roles, including students and instructors.
4. Develop REST APIs for course and user management.
5. Integrate MongoDB for persistent data storage.
6. Implement OTP-based email verification.
7. Integrate Razorpay for online course payments.
8. Use Cloudinary for media storage and management.
9. Implement global state management using Redux Toolkit.
10. Develop a structured course management and learning workflow.

---

## 4. Key Features ✨

### 4.1 User Authentication and Authorization

- Student and instructor registration.
- User login and logout.
- OTP-based email verification workflow.
- JWT-based authentication.
- Password hashing using bcrypt.
- Forgot password and reset password functionality.
- Protected routes for authenticated users.
- Role-based access control.

### 4.2 Student Dashboard

Students can:

- View their profile.
- Browse available courses.
- Explore courses by category.
- View detailed course information.
- Add courses to the cart.
- Purchase courses.
- Access enrolled courses.
- View course lessons.
- Track course completion.
- Submit ratings and reviews.

### 4.3 Instructor Dashboard

Instructors can:

- Access a dedicated instructor dashboard.
- Create new courses.
- Edit existing courses.
- Delete courses.
- Add course sections.
- Add subsections and learning content.
- Manage course information.
- View instructor dashboard insights.

### 4.4 Course Management

The platform provides course management functionality through backend APIs.

Features include:

- Course creation.
- Course editing.
- Course deletion.
- Course listing.
- Course details retrieval.
- Course categorization.
- Section management.
- Subsection management.

### 4.5 Payment Integration

Razorpay is integrated to support online course purchases.

Payment workflow:

1. Student selects a course.
2. Backend validates the requested course.
3. Backend calculates the total course amount.
4. Razorpay order is created.
5. Student completes the payment.
6. Backend verifies the Razorpay payment signature.
7. Student enrollment information is updated.
8. Course progress information is initialized.
9. Payment and enrollment confirmation emails are triggered.

### 4.6 Cloudinary Media Management

Cloudinary is used for cloud-based media storage.

The backend connects to Cloudinary using environment variables and supports media upload functionality.

### 4.7 Ratings and Reviews

Students can submit ratings and reviews for courses.

The backend provides APIs to:

- Create course ratings.
- Retrieve course reviews.
- Calculate average course ratings.

### 4.8 Learning Progress Tracking

The application maintains course progress information for students.

After enrollment, a course progress record is created, allowing the application to track completed learning content.

### 4.9 Responsive User Interface

The frontend uses React and Tailwind CSS to provide a component-based user interface.

Redux Toolkit manages shared application state, while React Router handles application navigation.

---

## 5. System Architecture 🏗️

SkillYatra follows a client-server architecture consisting of a frontend, backend, database, and external service integrations.

### Architecture Diagram

```mermaid
flowchart TB
    U[Students and Instructors]

    subgraph Frontend["Frontend - React.js"]
        UI[React Components]
        ROUTER[React Router]
        REDUX[Redux Toolkit]
        API[Axios API Requests]
    end

    subgraph Backend["Backend - Node.js and Express.js"]
        SERVER[Express Server]
        AUTH[Authentication and Authorization]
        COURSE[Course Management APIs]
        PROFILE[Profile Management APIs]
        PAYMENT[Payment APIs]
    end

    DB[(MongoDB)]
    CLOUD[Cloudinary]
    RAZOR[Razorpay]
    EMAIL[Email Service]

    U --> UI
    UI --> ROUTER
    UI --> REDUX
    UI --> API
    API --> SERVER

    SERVER --> AUTH
    SERVER --> COURSE
    SERVER --> PROFILE
    SERVER --> PAYMENT

    AUTH --> DB
    COURSE --> DB
    PROFILE --> DB
    PAYMENT --> DB

    COURSE --> CLOUD
    PAYMENT --> RAZOR
    AUTH --> EMAIL
    PAYMENT --> EMAIL
```

### Architecture Explanation

**1. Frontend Layer**

The frontend is developed using React.js.

Its responsibilities include:

- Rendering pages and reusable components.
- Collecting user input.
- Managing application navigation.
- Maintaining application state.
- Sending HTTP requests to backend APIs.
- Displaying responses and error messages.

**2. Backend Layer**

The backend is developed using Node.js and Express.js.

It handles:

- Incoming HTTP requests.
- Authentication and authorization.
- Course management operations.
- User profile operations.
- Payment processing.
- Database communication.
- Media upload operations.

**3. Database Layer**

MongoDB is used as the application's NoSQL database.

Mongoose provides object modeling and database interaction.

**4. External Integration Layer**

The platform integrates:

- Razorpay for payment processing.
- Cloudinary for media management.
- Nodemailer for email communication.

---

## 6. Application Workflow 🔄

### Student Workflow

```mermaid
flowchart TD
    A[Visit SkillYatra] --> B[Register Account]
    B --> C[OTP Verification]
    C --> D[Login]
    D --> E[Browse Courses]
    E --> F[Select Course]
    F --> G[Add to Cart]
    G --> H[Checkout]
    H --> I[Razorpay Payment]
    I --> J[Payment Verification]
    J --> K[Course Enrollment]
    K --> L[Access Course Content]
    L --> M[Track Progress]
    M --> N[Submit Rating and Review]
```

### Instructor Workflow

```mermaid
flowchart TD
    A[Instructor Registration] --> B[Email Verification]
    B --> C[Login]
    C --> D[Instructor Dashboard]
    D --> E[Create Course]
    E --> F[Add Course Details]
    F --> G[Add Sections]
    G --> H[Add Subsections]
    H --> I[Publish and Manage Course]
```

---

## 7. Technology Stack 🛠️

| Technology | Purpose |
|---|---|
| React.js 18 | Frontend development |
| Redux Toolkit | Global state management |
| React Router DOM | Client-side navigation |
| Tailwind CSS | UI styling |
| Material UI | UI components |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| bcrypt | Password hashing |
| OTP Generator | OTP generation |
| Razorpay | Payment integration |
| Cloudinary | Cloud media storage |
| Nodemailer | Email communication |
| Axios | HTTP communication |
| React Markdown | Markdown content rendering |
| Vercel | Frontend deployment |

---

## 8. Student and Instructor Modules

### Student Module

The student module provides functionality for learners.

Main components include:

- Student registration and login.
- Course catalog.
- Course details.
- Shopping cart.
- Checkout.
- Enrolled courses.
- Course content viewer.
- Learning progress.
- Profile management.

### Instructor Module

The instructor module allows educators to manage educational content.

Main components include:

- Instructor dashboard.
- Course creation.
- Course editing.
- Course deletion.
- Course section management.
- Course subsection management.
- Instructor insights.

### Role-Based Access

The application uses account types to control access to specific pages.

| User Role | Main Permissions |
|---|---|
| Student | Browse, purchase, enroll, learn and review |
| Instructor | Create, edit and manage courses |
| Admin | Category management through protected backend routes |

---

## 9. Backend API Structure

The backend exposes REST API routes through Express.js.

Base URL:

```text
http://localhost:4000/api/v1
```

### Authentication APIs

Base path:

```text
/auth
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /sendotp | Generate OTP |
| POST | /signup | Register user |
| POST | /login | Authenticate user |
| POST | /changepassword | Change password |
| POST | /reset-password-token | Generate password reset token |
| POST | /reset-password | Reset password |

### Profile APIs

Base path:

```text
/profile
```

The profile routes support:

- Retrieving user details.
- Retrieving enrolled courses.
- Instructor dashboard information.
- Updating profile information.
- Updating profile pictures.
- Managing user settings.

### Course APIs

Base path:

```text
/course
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /createCourse | Create a course |
| POST | /editCourse | Edit a course |
| POST | /deleteCourse | Delete a course |
| GET | /getInstructorCourses | Retrieve instructor courses |
| GET | /getAllCourses | Retrieve available courses |
| POST | /getCourseDetails | Retrieve specific course details |
| GET | /getFullCourseDetails | Retrieve complete course information |
| POST | /addSection | Add course section |
| POST | /updateSection | Update course section |
| POST | /deleteSection | Delete course section |
| POST | /addSubSection | Add subsection |
| POST | /updateSubSection | Update subsection |
| POST | /deleteSubSection | Delete subsection |
| POST | /updateCourseProgress | Update learning progress |
| POST | /createRating | Create course rating |
| GET | /getReviews | Retrieve course reviews |

### Payment APIs

Base path:

```text
/payment
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /capturePayment | Create Razorpay payment order |
| POST | /verifySignature | Verify payment signature |
| POST | /sendPaymentSuccessEmail | Send payment confirmation email |

**Note:** Protected APIs require appropriate authentication and role-based authorization. Refer to the backend route definitions for the exact middleware requirements.

---

## 10. Project Directory Structure

The repository contains separate frontend and backend directories.

```text
Skillyatra-an-edtech-website/
│
├── Server/
│   │
│   ├── config/
│   │   ├── database.js
│   │   ├── cloudinary.js
│   │   └── razorpay.js
│   │
│   ├── controllers/
│   │   ├── Auth.js
│   │   ├── Course.js
│   │   ├── Payments.js
│   │   ├── Profile.js
│   │   ├── Category.js
│   │   ├── Section.js
│   │   ├── Subsection.js
│   │   └── RatingAndReview.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Course.js
│   │   ├── Profile.js
│   │   ├── Category.js
│   │   ├── Section.js
│   │   ├── SubSection.js
│   │   ├── OTP.js
│   │   ├── CourseProgress.js
│   │   └── RatingAndReview.js
│   │
│   ├── routes/
│   │   ├── User.js
│   │   ├── Profile.js
│   │   ├── Course.js
│   │   └── Payments.js
│   │
│   ├── middlewares/
│   │   └── auth.js
│   │
│   ├── utils/
│   │   └── mailSender.js
│   │
│   ├── mail/
│   │   └── templates/
│   │
│   ├── index.js
│   └── package.json
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── common/
│   │   └── core/
│   │
│   ├── pages/
│   │
│   ├── services/
│   │
│   ├── slices/
│   │
│   ├── assets/
│   │
│   ├── hooks/
│   │
│   ├── utils/
│   │
│   ├── App.js
│   └── index.js
│
├── package.json
├── package-lock.json
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

**Important Files:**

| File | Responsibility |
|---|---|
| Server/index.js | Initializes Express server and middleware |
| Server/config/database.js | MongoDB connection |
| Server/config/cloudinary.js | Cloudinary configuration |
| Server/config/razorpay.js | Razorpay configuration |
| Server/routes/User.js | Authentication routes |
| Server/routes/Course.js | Course management routes |
| Server/routes/Payments.js | Payment routes |
| Server/controllers/Auth.js | Authentication business logic |
| Server/controllers/Course.js | Course business logic |
| Server/controllers/Payments.js | Payment processing |
| Server/middlewares/auth.js | Authentication and authorization |
| src/App.js | Frontend routing |
| src/services/apis.js | API endpoint definitions |

---

## 11. Database Design 🗄️

MongoDB is used to store application information.

Mongoose is used to define schemas, create models, and perform database operations.

### Main Database Models

**User**

Stores user account information, including:

- First name.
- Last name.
- Email.
- Password hash.
- Account type.
- Profile reference.
- Enrolled courses.

**Profile**

Stores additional user profile information.

**Course**

Stores course information such as:

- Course name.
- Course description.
- Course price.
- Instructor reference.
- Course category.
- Course thumbnail.
- Course sections.
- Enrolled students.

**Category**

Stores course category information.

**Section and SubSection**

Represent the hierarchical structure of course content.

**OTP**

Stores generated OTP information associated with email verification.

**CourseProgress**

Maintains information related to student learning progress.

**RatingAndReview**

Stores student feedback and course ratings.

### Database Relationship Overview

```mermaid
erDiagram
    USER ||--|| PROFILE : has
    USER ||--o{ COURSE : teaches
    USER }o--o{ COURSE : enrolls
    COURSE }o--|| CATEGORY : belongs_to
    COURSE ||--o{ SECTION : contains
    SECTION ||--o{ SUBSECTION : contains
    USER ||--o{ COURSE_PROGRESS : tracks
    COURSE ||--o{ COURSE_PROGRESS : has
    USER ||--o{ RATING_REVIEW : submits
    COURSE ||--o{ RATING_REVIEW : receives
```

This diagram represents the conceptual relationships between the major application entities.

---

## 12. Installation and Setup ⚡

Follow these steps to run SkillYatra locally.

### Prerequisites

Install the following:

- Node.js and npm.
- MongoDB Atlas account or a local MongoDB instance.
- Git.
- Cloudinary account.
- Razorpay account for payment testing.
- SMTP email service credentials.

Verify Node.js and npm:

```bash
node --version
npm --version
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/PranayThombre/Skillyatra-an-edtech-website.git

cd Skillyatra-an-edtech-website
```

### Step 2: Install Frontend Dependencies

```bash
npm install
```

This installs the React application dependencies.

### Step 3: Install Backend Dependencies

```bash
cd Server

npm install

cd ..
```

### Step 4: Configure Environment Variables

Create a `.env` file inside the `Server` directory.

Configure the following variables:

```env
PORT=4000

MONGODB_URL=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret

RAZORPAY_KEY=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret

MAIL_HOST=your_smtp_host
MAIL_PORT=your_smtp_port
MAIL_USER=your_email
MAIL_PASS=your_email_app_password
```

Create a frontend `.env` file in the repository root:

```env
REACT_APP_BASE_URL=http://localhost:4000/api/v1
```

**Important:**

- Replace all placeholder values with your own credentials.
- Never commit `.env` files to GitHub.
- Use Razorpay test credentials during development.
- Configure the SMTP service before testing email functionality.
- Ensure MongoDB is accessible from your backend.
- Do not share your API secrets or database connection strings publicly.

---

## 13. Running the Application 🚀

### Option 1: Run Frontend and Backend Together

From the project root:

```bash
npm run dev
```

The root package configuration uses `concurrently` to start the React frontend and backend development server together.

### Option 2: Run Frontend Separately

Open a terminal in the project root:

```bash
npm start
```

Frontend:

```text
http://localhost:3000
```

### Option 3: Run Backend Separately

Open another terminal:

```bash
cd Server

npm run dev
```

Backend:

```text
http://localhost:4000
```

### Verify Backend

Open:

```text
http://localhost:4000/
```

Expected response:

```json
{
  "success": true,
  "message": "Your server is up and running"
}
```

Once both services are running, open the frontend in your browser and test the application.

---

## 14. Application Testing and Verification 🧪

Use the following checklist to verify the main application workflows.

| Test Case | Expected Result |
|---|---|
| Open application | Homepage loads |
| Register student | User registration works |
| OTP verification | OTP verification workflow executes |
| User login | Authenticated session is established |
| Incorrect password | Login is rejected |
| Course catalog | Available courses are displayed |
| Course details | Selected course details are displayed |
| Instructor login | Instructor dashboard is accessible |
| Create course | Course is saved |
| Add section | Section is added |
| Add subsection | Subsection is added |
| Course checkout | Payment order is initiated |
| Payment verification | Payment signature is checked |
| Course enrollment | Student enrollment is updated |
| Course progress | Progress information is maintained |
| Course rating | Student rating is submitted |

Perform payment tests using Razorpay test mode rather than real transactions.

---

## 15. Security Implementation 🔐

The application includes several security-related mechanisms.

**JWT Authentication**

JSON Web Tokens are used to authenticate users and protect restricted backend routes.

**Password Hashing**

bcrypt is used to hash passwords before storing them in MongoDB.

**Role-Based Authorization**

Middleware checks account types to restrict student, instructor, and admin operations.

**OTP Verification**

An OTP-based verification workflow is implemented for registration.

**Environment Variables**

Sensitive configuration values are loaded through environment variables.

**Payment Signature Verification**

The backend uses HMAC-SHA256 to verify the Razorpay payment signature before processing enrollment.

**Protected Frontend Routes**

PrivateRoute and OpenRoute components control access to frontend pages.

---

## 16. Challenges and Solutions 🛠️

The following are important technical challenges associated with building and operating this application. They can also be used as interview discussion topics.

### Challenge 1: Frontend and Backend Communication

**Problem:** The React frontend needs to communicate with the Express backend without encountering incorrect API URLs or CORS restrictions.

**Solution:**

- Centralized API endpoint definitions.
- Configured Axios-based HTTP communication.
- Configured CORS in Express.
- Used environment variables for the backend API URL.

### Challenge 2: Role-Based Access Control

**Problem:** Students and instructors require different dashboard functionality.

**Solution:**

- Implemented account types.
- Created authentication middleware.
- Added role-specific authorization checks.
- Used protected frontend routes.

### Challenge 3: Secure Password Management

**Problem:** Storing plain-text passwords would expose user credentials.

**Solution:**

- Used bcrypt to hash passwords.
- Compared passwords using bcrypt during login.
- Used JWT for authenticated requests.

### Challenge 4: Payment Verification

**Problem:** A payment response should not automatically be treated as proof of a successful transaction.

**Solution:**

- Created Razorpay orders on the backend.
- Received payment information.
- Generated an HMAC-SHA256 signature using the Razorpay secret.
- Compared the generated signature with the received signature.
- Updated enrollment after successful verification.

### Challenge 5: Managing Course Content

**Problem:** Courses contain multiple sections and subsections.

**Solution:**

- Designed separate data models.
- Implemented CRUD operations.
- Used MongoDB references to organize course relationships.

### Challenge 6: Cloud Media Management

**Problem:** Course media needs to be stored and accessed separately from the application database.

**Solution:**

- Integrated Cloudinary.
- Configured cloud credentials using environment variables.
- Used backend media upload functionality.

---


## 17. Contributing 🤝

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/YourFeature
```

3. Commit your changes.

```bash
git commit -m "Add YourFeature"
```

4. Push the branch.

```bash
git push origin feature/YourFeature
```

5. Open a Pull Request.

---



## 18. Author 👨‍💻

**Pranay Thombre**

Cloud & DevOps Learner | Full-Stack Development Enthusiast

- GitHub: [PranayThombre](https://github.com/PranayThombre)
- Project Repository: [SkillYatra – EdTech Website](https://github.com/PranayThombre/Skillyatra-an-edtech-website)
- Live Application: [SkillYatra](https://skillyatra-an-edtech-website.vercel.app/)

---

⭐ If you find this project useful, consider giving the repository a star!
