# Blogify

Blogify is a full-stack blogging platform built with Node.js, Express, and MongoDB. It allows users to create, view, and manage blogs and comments, featuring a robust authentication system and image upload capabilities via Cloudinary.

## Features

- **User Authentication**: Secure sign-up and login using JWT (JSON Web Tokens) stored in cookies.
- **Blog Management**: Create new blogs with cover images and delete existing blogs (including associated comments).
- **Commenting System**: Users can post comments on blogs and manage their own comment history.
- **Profile Management**: Users can update their name, email, and profile picture.
- **Image Uploads**: Integration with Cloudinary for handling blog cover images and user profile pictures.
- **Responsive Design**: Built with EJS templates and Bootstrap for a consistent experience across devices.

---

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB (via Mongoose)
- **Authentication**: JWT, Cookie-parser, Crypto (Hmac for password hashing)
- **File Handling**: Multer, Multer-storage-cloudinary
- **Cloud Storage**: Cloudinary
- **View Engine**: EJS

---

## Environment Variables

To run this project, you will need to add the following environment variables to your `.env` file:

- `MONGODB_URI`: Your MongoDB connection string.
- `CLOUD_NAME`: Your Cloudinary cloud name.
- `CLOUD_API_KEY`: Your Cloudinary API key.
- `CLOUD_API_SECRET`: Your Cloudinary API secret.

---

## Installation & Setup

1. **Clone the repository**
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Configure Environment**: Create a `.env` file in the root directory and add the variables listed above.
4. **Start the server**:
   ```bash
   npm start
   ```
   The server will run on `http://localhost:8004`.

---

## API Routes

### Static / Public Routes
| Method | Route | Description |
| :--- | :--- | :--- |
| GET | `/` | Homepage - Displays all blogs. |
| GET | `/login` | Renders the login page. |
| GET | `/signin` | Renders the sign-up (registration) page. |
| GET | `/posts` | Displays all blog posts. |
| GET | `/about` | Renders the about page. |

### User Routes (`/user`)
| Method | Route | Description |
| :--- | :--- | :--- |
| POST | `/signin` | Registers a new user and sets a JWT cookie. |
| POST | `/login` | Authenticates user and sets a JWT cookie. |
| GET | `/logout` | Clears the authentication cookie and redirects to home. |
| GET | `/my-blogs` | Displays blogs created by the logged-in user. |
| GET | `/my-comments` | Displays comments posted by the logged-in user. |
| GET | `/edit-profile` | Renders the profile editing form. |
| POST | `/edit-profile` | Updates user profile (name, email, image). |
| POST | `/remove-profile-image` | Resets profile image to the default. |
| DELETE | `/delete-comment/:id` | Deletes a specific comment by ID. |

### Blog Routes (`/blog`)
| Method | Route | Description |
| :--- | :--- | :--- |
| GET | `/add-newblog` | Renders the form to create a new blog. |
| POST | `/new` | Creates a new blog with an optional cover image. |
| GET | `/:id` | Displays a specific blog and its comments. |
| POST | `/comment/:id` | Adds a comment to a specific blog. |
| DELETE | `/delete/:id` | Deletes a blog and all its associated comments. |

---

## Database Models

### User
- `fullname`: String (Required)
- `email`: String (Required, Unique)
- `password`: String (Required, Hashed)
- `salt`: String (Used for hashing)
- `profileImageURL`: String (Default: `/image/profile.jpg`)
- `role`: String (Default: `User`)

### Blog
- `title`: String (Required)
- `body`: String (Required)
- `coverImageUrl`: String
- `createdby`: ObjectId (Ref: `user`)
- `timestamps`: CreatedAt, UpdatedAt

### Comment
- `content`: String (Required)
- `blog`: ObjectId (Ref: `blog`)
- `userid`: ObjectId (Ref: `user`)
- `timestamps`: CreatedAt, UpdatedAt

---

## Project Structure

- `connection/`: MongoDB connection logic.
- `controllers/`: Helper functions (e.g., password matching).
- `middleware/`: Authentication checks.
- `models/`: Mongoose schemas for Users, Blogs, and Comments.
- `public/`: Static assets (CSS, default images).
- `routes/`: Express route definitions.
- `service/`: JWT authentication services.
- `views/`: EJS templates for the frontend.
- `server.js`: Main entry point of the application.
- `vercel.json`: Configuration for Vercel deployment.

---

## Scripts

- `npm start`: Runs the application using `nodemon` for development.
