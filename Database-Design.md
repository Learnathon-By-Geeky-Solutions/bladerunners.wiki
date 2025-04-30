# Database Design

## ER Diagram

![ER Diagram](https://github.com/Learnathon-By-Geeky-Solutions/bladerunners/blob/main/Design%20Structure/database_schema.png)

### Tables
- **Users**: Stores user data including roles, email, and profile information.
- **Projects**: Holds data on client projects, milestones, and statuses.
- **Transactions**: Tracks payment and withdrawal history.
- **Messages**: Stores chat data between freelancers and clients.

---

### 🗃️ Relations
- **Users to Projects**: A one-to-many relationship where a user (client) can post multiple projects.
- **Users to Messages**: Many-to-many relationship for real-time communication.
