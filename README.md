# Spring Blog Platform

A full-stack blog sharing platform built with robust modern technologies. This application allows users to share their stories, engage with others through comments, and manage their content effectively. It features a secure authentication system, a rich text editor for writing posts, and a dynamic dashboard for both users and admins.

## 🚀 Features

*   **User Authentication & Authorization**: Secure login and registration using JWT (JSON Web Tokens).
*   **Create & Manage Posts**: Rich text editor (Jodit) for creating formatted blog posts.
*   **Comment System**: Engage with content by leaving comments on posts.
*   **Search & Filter**: Find posts easily with search functionality and category filtering.
*   **User Profiles**: Manage your profile and view your post history.
*   **Admin Dashboard**: comprehensive dashboard for admins to manage users, posts, and categories.
*   **Responsive Design**: Fully responsive UI built with TailwindCSS and Flowbite.

## 🛠 Tech Stack

### Frontend
*   **React.js (v18)**: Component-based UI library.
*   **TypeScript**: Statically typed JavaScript for better code quality.
*   **TailwindCSS**: Utility-first CSS framework for styling.
*   **Redux Toolkit**: State management.
*   **Framer Motion**: For smooth animations.
*   **Flowbite**: UI component library.
*   **React Router DOM**: Client-side routing.
*   **Jodit React**: WYSIWYG editor for writing posts.

### Backend
*   **Java 11**: Core programming language.
*   **Spring Boot (v2.7.5)**: Framework for building the REST API.
*   **Spring Data JPA**: For database interaction.
*   **Spring Security**: For authentication and authorization.
*   **MySQL**: Relational database for storage.
*   **Maven**: Dependency management and build tool.
*   **Lombok**: Reduces boilerplate code.
*   **ModelMapper**: Entity-DTO mapping.

## ⚙️ Prerequisites

Before running the application, ensure you have the following installed:
*   [Java Development Kit (JDK) 11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
*   [Node.js](https://nodejs.org/) & npm/yarn
*   [MySQL](https://www.mysql.com/)

## 🏃‍♂️ Getting Started

### 1. Backend Setup

1.  **Navigate to the backend directory:**
    ```bash
    cd backend
    ```

2.  **Configure the Database:**
    *   Create a MySQL database named `blog1`.
    *   Open `src/main/resources/application.properties` and update your MySQL username and password if they differ from the defaults:
        ```properties
        spring.datasource.url=jdbc:mysql://localhost:3306/blog1
        spring.datasource.username=root
        spring.datasource.password=your_password
        ```

3.  **Run the Application:**
    ```bash
    mvn spring-boot:run
    ```
    The backend server will start at `http://localhost:8080`.

### 2. Frontend Setup

1.  **Navigate to the frontend directory:**
    ```bash
    cd frontend
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Start the Development Server:**
    ```bash
    npm start
    # or
    yarn start
    ```
    The application will run at `http://localhost:3000`.

## 📸 Demo & Screenshots

### User Authentication
![Login & Registration](demo/login_registration_5.png)

### Trending & Latest Blogs
![Dashboard](demo/blogs_2.png)

### Create a Story
![Create Post](demo/story_3.png)

### Search & Filtering
![Search](demo/filtering_and_searching.png)

### Reading a Post
![Read View](demo/view_3.png)

### Comments Section
![Comments](demo/write_comments_suggested_post_6.png)

### User Profile
![Profile](demo/profile_4.png)

### Admin Dashboard
![Admin](demo/user_dashboard_7.png)

### User Management
![User List](demo/user_list_4.png)

### Category Management
![Categories](demo/add_category_8.png)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1.  Fork the project
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request
