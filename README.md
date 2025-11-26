# SkillNova Server

A robust RESTful API backend for the SkillNova Learning Management System, built with Node.js, Express, TypeScript, and AWS services.

## 🚀 Features

### Core Functionality
- **Course Management**: CRUD operations for courses, sections, and chapters
- **User Authentication**: Secure authentication with Clerk
- **Payment Processing**: Stripe integration for course purchases
- **Progress Tracking**: Track user progress across courses
- **Video Upload**: Secure video upload to AWS S3 with pre-signed URLs
- **Transaction Management**: Complete payment and billing history

### Technical Features
- **TypeScript**: Full type safety across the codebase
- **DynamoDB**: NoSQL database with Dynamoose ODM
- **Serverless Ready**: AWS Lambda deployment support
- **Security**: Helmet.js, CORS, and authentication middleware
- **File Upload**: Multer for handling multipart/form-data
- **Logging**: Morgan for HTTP request logging
- **Local Development**: DynamoDB Local support

## 🛠️ Tech Stack

### Core Framework
- **[Node.js](https://nodejs.org)** - JavaScript runtime
- **[Express 5](https://expressjs.com)** - Web application framework
- **[TypeScript 5](https://www.typescriptlang.org)** - Type safety

### Database & ORM
- **[AWS DynamoDB](https://aws.amazon.com/dynamodb/)** - NoSQL database
- **[Dynamoose](https://dynamoosejs.com)** - DynamoDB ODM

### Authentication & Payments
- **[@clerk/express](https://clerk.com)** - Authentication middleware
- **[Stripe](https://stripe.com)** - Payment processing

### AWS Services
- **[AWS SDK](https://aws.amazon.com/sdk-for-javascript/)** - AWS service integration
- **[AWS S3](https://aws.amazon.com/s3/)** - Video file storage
- **[AWS Lambda](https://aws.amazon.com/lambda/)** - Serverless deployment

### Security & Middleware
- **[Helmet](https://helmetjs.github.io)** - Security headers
- **[CORS](https://www.npmjs.com/package/cors)** - Cross-origin resource sharing
- **[Morgan](https://www.npmjs.com/package/morgan)** - HTTP request logger

### File Handling
- **[Multer](https://www.npmjs.com/package/multer)** - Multipart/form-data handling

### Development Tools
- **[ts-node](https://typestrong.org/ts-node/)** - TypeScript execution
- **[Nodemon](https://nodemon.io)** - Auto-restart on file changes
- **[Concurrently](https://www.npmjs.com/package/concurrently)** - Run multiple commands

## 📋 Prerequisites

- **Node.js** 20.x or higher
- **npm** or **yarn**
- **AWS Account** (for production deployment)
- **DynamoDB Local** (for local development)
- **Clerk Account** (for authentication)
- **Stripe Account** (for payments)

## 🚀 Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Setup

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=8000
NODE_ENV=development

# AWS Configuration
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
S3_BUCKET_NAME=your_s3_bucket_name

# DynamoDB Configuration (for local development)
DYNAMODB_TABLE_NAME=skillnova

# Clerk Authentication
CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

# Stripe Payment
STRIPE_SECRET_KEY=your_stripe_secret_key
```

> [!IMPORTANT]
> Make sure to replace all placeholder values with your actual credentials. Never commit the `.env` file to version control.

### 3. Install DynamoDB Local (Development Only)

For local development, you need DynamoDB Local:

```bash
# Using Docker (recommended)
docker run -p 8000:8000 amazon/dynamodb-local

# Or download and run manually
# https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html
```

### 4. Seed the Database

Populate the database with initial data:

```bash
npm run seed
```

### 5. Run Development Server

```bash
npm run dev
```

The server will start on `http://localhost:8000` (or the PORT specified in `.env`).

### 6. Build for Production

```bash
npm run build
npm start
```

## 📁 Project Structure

```
server/
├── src/
│   ├── controllers/              # Request handlers
│   │   ├── courseController.ts
│   │   ├── transactionController.ts
│   │   ├── userClerkController.ts
│   │   └── userCourseProgressController.ts
│   ├── models/                   # DynamoDB schemas
│   │   ├── courseModel.ts
│   │   ├── transactionModel.ts
│   │   └── userCourseProgressModel.ts
│   ├── routes/                   # API route definitions
│   │   ├── courseRoutes.ts
│   │   ├── transactionRoutes.ts
│   │   ├── userClerkRoutes.ts
│   │   └── userCourseProgressRoutes.ts
│   ├── seed/                     # Database seeding
│   │   ├── seedDynamodb.ts
│   │   └── data/                 # Seed data files
│   ├── utils/                    # Utility functions
│   │   └── utils.ts
│   └── index.ts                  # Application entry point
├── dist/                         # Compiled JavaScript (generated)
├── Dockerfile                    # Docker configuration for AWS Lambda
├── package.json                  # Dependencies and scripts
├── tsconfig.json                 # TypeScript configuration
└── .env                          # Environment variables (not in git)
```

## 🔌 API Endpoints

### Base URL
- **Development**: `http://localhost:8000`
- **Production**: Your AWS Lambda/API Gateway URL

### Authentication
Most endpoints require authentication via Clerk. Include the Bearer token in the Authorization header:
```
Authorization: Bearer <clerk_token>
```

### Courses

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/courses` | No | List all courses (with optional category filter) |
| `POST` | `/courses` | Yes | Create a new course |
| `GET` | `/courses/:courseId` | No | Get course details |
| `PUT` | `/courses/:courseId` | Yes | Update course (supports image upload) |
| `DELETE` | `/courses/:courseId` | Yes | Delete a course |
| `POST` | `/courses/:courseId/sections/:sectionId/chapters/:chapterId/get-upload-url` | Yes | Get pre-signed URL for video upload |

### Users (Clerk)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `PUT` | `/users/clerk/:userId` | Yes | Update user profile |

### Transactions

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/transactions` | Yes | List user transactions |
| `POST` | `/transactions` | Yes | Create a transaction record |
| `POST` | `/transactions/stripe/payment-intent` | Yes | Create Stripe payment intent |

### User Course Progress

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/users/course-progress/:userId/enrolled-courses` | Yes | Get user's enrolled courses |
| `GET` | `/users/course-progress/:userId/courses/:courseId` | Yes | Get user progress for a course |
| `PUT` | `/users/course-progress/:userId/courses/:courseId` | Yes | Update user course progress |

## 🗄️ Database Schema

### Course Model
```typescript
{
  courseId: string (Primary Key)
  teacherId: string
  teacherName: string
  title: string
  description: string
  category: string
  image: string
  price: number
  level: "Beginner" | "Intermediate" | "Advanced"
  status: "Draft" | "Published"
  sections: Section[]
  enrollments: { userId: string }[]
  createdAt: timestamp
  updatedAt: timestamp
}
```

### Section Schema
```typescript
{
  sectionId: string
  sectionTitle: string
  sectionDescription: string
  chapters: Chapter[]
}
```

### Chapter Schema
```typescript
{
  chapterId: string
  type: "Text" | "Quiz" | "Video"
  title: string
  content: string
  video?: string
  comments: Comment[]
}
```

### Transaction Model
```typescript
{
  transactionId: string (Primary Key)
  userId: string
  courseId: string
  amount: number
  paymentProvider: "stripe"
  createdAt: timestamp
}
```

### User Course Progress Model
```typescript
{
  userId: string (Primary Key)
  courseId: string (Sort Key)
  enrollmentDate: timestamp
  overallProgress: number
  sections: SectionProgress[]
  lastAccessedTimestamp: timestamp
}
```

## 🔧 Available Scripts

```bash
# Development
npm run dev          # Start development server with hot reload

# Production
npm run build        # Compile TypeScript to JavaScript
npm start            # Build and start production server

# Database
npm run seed         # Seed database with initial data
```

## 🔐 Authentication Flow

1. Client authenticates with Clerk and receives a JWT token
2. Client includes token in `Authorization: Bearer <token>` header
3. Server validates token using `@clerk/express` middleware
4. Protected routes use `requireAuth()` middleware
5. User information is available in `req.auth`

## 💳 Payment Flow

1. Client requests payment intent from `/transactions/stripe/payment-intent`
2. Server creates Stripe payment intent and returns `clientSecret`
3. Client completes payment using Stripe.js
4. Client creates transaction record via `/transactions`
5. Server records transaction in DynamoDB

## 📹 Video Upload Flow

1. Client requests pre-signed URL from `/courses/:courseId/sections/:sectionId/chapters/:chapterId/get-upload-url`
2. Server generates pre-signed S3 URL with expiration
3. Client uploads video directly to S3 using pre-signed URL
4. Client updates course with video URL
5. Video is stored securely in S3 bucket

## 🐳 Docker Deployment

The project includes a Dockerfile optimized for AWS Lambda deployment:

```bash
# Build Docker image
docker build -t skillnova-server .

# Run locally (for testing)
docker run -p 9000:8080 skillnova-server

# Test the Lambda function
curl -XPOST "http://localhost:9000/2015-03-31/functions/function/invocations" -d '{}'
```

## ☁️ AWS Lambda Deployment

The server is designed to run on AWS Lambda with API Gateway:

1. **Build the application**:
   ```bash
   npm run build
   ```

2. **Deploy using Docker**:
   - Build Docker image
   - Push to Amazon ECR
   - Create Lambda function from container image

3. **Configure API Gateway**:
   - Create REST API
   - Configure routes to Lambda function
   - Enable CORS

4. **Set environment variables** in Lambda configuration

5. **Seed production database**:
   ```bash
   # Invoke Lambda with seed action
   aws lambda invoke --function-name skillnova-server \
     --payload '{"action": "seed"}' response.json
   ```

## 🌍 Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `PORT` | Server port | No | 3000 |
| `NODE_ENV` | Environment (development/production) | Yes | - |
| `AWS_REGION` | AWS region | Yes | - |
| `AWS_ACCESS_KEY_ID` | AWS access key | Yes | - |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key | Yes | - |
| `S3_BUCKET_NAME` | S3 bucket for videos | Yes | - |
| `DYNAMODB_TABLE_NAME` | DynamoDB table prefix | No | skillnova |
| `CLERK_SECRET_KEY` | Clerk secret key | Yes | - |
| `CLERK_PUBLISHABLE_KEY` | Clerk publishable key | Yes | - |
| `STRIPE_SECRET_KEY` | Stripe secret key | Yes | - |

## 🔒 Security Features

- **Helmet.js**: Sets security-related HTTP headers
- **CORS**: Configured for cross-origin requests
- **Authentication**: Clerk middleware on protected routes
- **Input Validation**: Request validation in controllers
- **Pre-signed URLs**: Secure, time-limited S3 upload URLs
- **Environment Variables**: Sensitive data stored securely

## 🐛 Troubleshooting

### Common Issues

**DynamoDB connection error in development**
```bash
# Make sure DynamoDB Local is running
docker run -p 8000:8000 amazon/dynamodb-local
```

**Port already in use**
```bash
# Kill process on port 8000
npx kill-port 8000
# Or change PORT in .env
```

**TypeScript compilation errors**
```bash
# Clean and rebuild
npm run build
```

**AWS credentials not found**
- Ensure `.env` file exists with correct AWS credentials
- For local development, you can use dummy credentials with DynamoDB Local

**Clerk authentication failing**
- Verify `CLERK_SECRET_KEY` is correct
- Check that client is sending valid Bearer token
- Ensure Clerk middleware is properly configured

## 📚 Development Guidelines

### Adding New Endpoints

1. **Create/Update Model** in `src/models/`
2. **Create Controller** in `src/controllers/`
3. **Define Routes** in `src/routes/`
4. **Register Routes** in `src/index.ts`
5. **Test Endpoint** with Postman or similar tool

### Code Style

- Use TypeScript for all new code
- Follow existing naming conventions
- Add proper error handling
- Include JSDoc comments for complex functions
- Use async/await for asynchronous operations

### Database Operations

- Use Dynamoose for all DynamoDB operations
- Define schemas in model files
- Use proper indexes for query optimization
- Handle errors gracefully

## 🧪 Testing

Currently, the project uses manual testing. To test endpoints:

1. **Start the server**: `npm run dev`
2. **Use API client** (Postman, Insomnia, curl)
3. **Test authentication** with valid Clerk tokens
4. **Verify responses** match expected schemas

Example curl request:
```bash
curl -X GET http://localhost:8000/courses \
  -H "Content-Type: application/json"
```

## 📖 Learn More

- [Express.js Documentation](https://expressjs.com)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)
- [DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb)
- [Dynamoose Documentation](https://dynamoosejs.com/guide/Schema)
- [Clerk Documentation](https://clerk.com/docs)
- [Stripe API Documentation](https://stripe.com/docs/api)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda)

## 📄 License

This project is part of the SkillNova learning management system.

## 🤝 Contributing

1. Follow the existing code structure
2. Write clear, descriptive commit messages
3. Test all changes thoroughly
4. Update documentation as needed
5. Ensure TypeScript compilation succeeds

---

Built with ❤️ using Node.js, Express, and AWS services
