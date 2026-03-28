## project setup for backend:-

  # Step 1: Create Project Folder:-
      mkdir pingme-backend
      cd pingme-backend
      npm init -y

# Step 2: Install Dependencies:-
     npm install express mongoose dotenv cors bcryptjs jsonwebtoken
     npm install nodemon

# step 3:- folder structure:-
   pingme-backend/
│
├── models/
├── routes/
├── middleware/
├── .env
├── index.js

## project setup for frontend:-

 # step 1:- create project folder:-
    create a folder, name:- frontend

# step 2:- install and setup React:-
```
   npm init
   npm create vite@latest
   npm install lucide-react
   npm install react-router-dom
   npm install tailwindcss
   npm install react-hook-form
   
   ```

# step 3:- stepup folder structure:-
Frontend
|
|--public/
|--src/
|  |--components/
|  |--context/
|  |--App.jsx
|  |--main.jsx
|   
|--.env
|--index.html
|--eslint.coonfig.js
|-- vercel.json
|--vite.config.js