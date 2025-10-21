# Task Management API 🚀

A complete RESTful web service for managing tasks, built with Node.js and Express. This is a real-world example that demonstrates modern API development practices.

## 🌟 Features

- **CRUD Operations**: Create, Read, Update, Delete tasks
- **Filtering**: Filter tasks by status and priority
- **Validation**: Input validation and error handling
- **Security**: Helmet for security headers, CORS enabled
- **Logging**: Morgan for request logging
- **Health Checks**: Built-in health monitoring
- **Docker Support**: Ready for containerization
- **Multiple Deployment Options**: Vercel, Railway, Render, Docker

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone or download this project**
2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the server:**
   ```bash
   npm start
   ```

4. **For development (with auto-restart):**
   ```bash
   npm run dev
   ```

The API will be available at `http://localhost:3000`

## 📚 API Endpoints

### Base URL: `http://localhost:3000`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get specific task |
| POST | `/api/tasks` | Create new task |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |
| GET | `/api/health` | Health check |

### Example Requests

#### 1. Get All Tasks
```bash
curl http://localhost:3000/api/tasks
```

#### 2. Create a New Task
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Learn API Development",
    "description": "Build and deploy web services",
    "priority": "high",
    "dueDate": "2024-01-30"
  }'
```

#### 3. Update a Task
```bash
curl -X PUT http://localhost:3000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{
    "status": "completed",
    "priority": "low"
  }'
```

#### 4. Delete a Task
```bash
curl -X DELETE http://localhost:3000/api/tasks/1
```

## 🐳 Docker Deployment

### Build and Run with Docker

```bash
# Build the image
docker build -t task-management-api .

# Run the container
docker run -p 3000:3000 task-management-api
```

### Using Docker Compose

```bash
docker-compose up -d
```

## ☁️ Cloud Deployment Options

### 1. Vercel (Recommended for beginners)
1. Push your code to GitHub
2. Connect your GitHub repo to Vercel
3. Deploy automatically!

### 2. Railway
1. Push your code to GitHub
2. Connect to Railway
3. Deploy with one click!

### 3. Render
1. Connect your GitHub repo to Render
2. Use the provided `render.yaml` configuration
3. Deploy!

### 4. Heroku
1. Create a Heroku app
2. Add a `Procfile`:
   ```
   web: node server.js
   ```
3. Deploy with Git

## 🧪 Testing the API

### Using curl (Command Line)
```bash
# Health check
curl http://localhost:3000/api/health

# Get all tasks
curl http://localhost:3000/api/tasks

# Create a task
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Test Task", "priority": "medium"}'
```

### Using Postman
1. Import the API endpoints
2. Test each endpoint with different data
3. Verify responses and status codes

### Using Browser
Visit `http://localhost:3000` to see the API documentation

## 📊 Response Format

All API responses follow this format:

```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... },
  "count": 5
}
```

## 🔧 Configuration

### Environment Variables
- `PORT`: Server port (default: 3000)
- `NODE_ENV`: Environment (development/production)

### Task Schema
```json
{
  "id": "unique-id",
  "title": "Task title",
  "description": "Task description",
  "status": "pending|in-progress|completed",
  "priority": "low|medium|high",
  "dueDate": "YYYY-MM-DD",
  "createdAt": "ISO timestamp",
  "updatedAt": "ISO timestamp"
}
```

## 🛡️ Security Features

- **Helmet**: Security headers
- **CORS**: Cross-origin resource sharing
- **Input Validation**: Prevents malicious input
- **Error Handling**: Secure error responses

## 📈 Real-World Applications

This API can be used for:
- Personal task management
- Team project management
- Student assignment tracking
- Business workflow automation
- Mobile app backend
- Web application backend

## 🎓 Learning Outcomes

By building this API, you'll learn:
- RESTful API design principles
- HTTP methods and status codes
- JSON data handling
- Error handling and validation
- Security best practices
- Deployment strategies
- Docker containerization
- Cloud deployment

## 🤝 Contributing

Feel free to enhance this API by adding:
- Database integration (MongoDB, PostgreSQL)
- User authentication
- File uploads
- Email notifications
- Advanced filtering and pagination
- API rate limiting
- Unit tests

## 📝 License

MIT License - feel free to use this project for learning and development!

---

**Happy Coding! 🎉**

*This is a complete, production-ready web service that you can deploy and use in real-world scenarios.*
