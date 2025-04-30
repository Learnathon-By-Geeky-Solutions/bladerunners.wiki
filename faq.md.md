# FAQ

### 📦 I get a port conflict when running Docker?
Make sure ports 3000 and 8000 are not in use, or modify the `docker-compose.yml`.

### 🔒 How is user data secured?
We use Sanctum, hashed passwords, and enforce HTTPS.

### ⚙️ Can I deploy this to production?
Yes, with minor `.env` changes and proper server setup.
