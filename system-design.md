# AI-Powered Learning Assistant - System Design

## 1. System Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Web App     │  │  Mobile App  │  │  CLI Tool    │          │
│  │  (React)     │  │  (Future)    │  │  (Future)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS/WSS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  - Rate Limiting  - Authentication  - Load Balancing            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Application Services Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Auth       │  │   Learning   │  │   Code       │          │
│  │   Service    │  │   Service    │  │   Service    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Progress   │  │   GitHub     │  │   AI         │          │
│  │   Service    │  │   Service    │  │   Service    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data & Cache Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  PostgreSQL  │  │    Redis     │  │   MongoDB    │          │
│  │  (Primary)   │  │   (Cache)    │  │  (Logs/Docs) │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    External Services Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   OpenAI     │  │   GitHub     │  │   AWS S3     │          │
│  │     API      │  │     API      │  │   (Storage)  │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Principles
- Microservices for independent scaling
- Event-driven communication
- API-first design
- Stateless services
- Multi-layer caching

## 2. Core Services Design

### 2.1 Authentication Service
**Tech Stack:** Node.js + Express + JWT + Passport.js

**Responsibilities:**
- User registration and login
- JWT token management
- OAuth integration (Google, GitHub)
- Session management
- Password reset

**Key Endpoints:**
- POST /auth/register
- POST /auth/login
- POST /auth/refresh
- POST /auth/logout
- POST /auth/forgot-password

### 2.2 Learning Path Service
**Tech Stack:** Python + FastAPI + ML Models

**Responsibilities:**
- Generate personalized learning paths
- Create daily plans
- Adjust difficulty dynamically
- Recommend resources

**Key Functions:**
```python
generate_learning_path(user_profile, goals, duration)
create_daily_plan(user_id, date)
adjust_difficulty(user_id, performance_data)
recommend_resources(topic, skill_level)
```

**Endpoints:**
- POST /learning/paths
- GET /learning/plans/daily
- PUT /learning/paths/:id
- GET /learning/resources/:topic

### 2.3 Code Assistance Service
**Tech Stack:** Node.js + TypeScript + Docker

**Responsibilities:**
- Code debugging and analysis
- Code optimization
- Language translation
- Sandboxed code execution
- Syntax checking

**Key Functions:**
```typescript
debugCode(code: string, language: string, error?: string)
optimizeCode(code: string, language: string)
translateCode(code: string, fromLang: string, toLang: string)
executeCode(code: string, language: string, input?: string)
```

**Endpoints:**
- POST /code/debug
- POST /code/optimize
- POST /code/translate
- POST /code/execute
- POST /code/explain

### 2.4 AI Service
**Tech Stack:** Python + FastAPI + OpenAI/Claude + LangChain

**Responsibilities:**
- Natural language understanding
- Concept explanations
- Content summarization
- Conversational AI
- Context management

**Key Functions:**
```python
explain_concept(concept, skill_level, context)
summarize_content(content, max_length)
chat_response(user_message, conversation_history)
generate_practice_tasks(topic, difficulty)
```

**Endpoints:**
- POST /ai/chat
- POST /ai/explain
- POST /ai/summarize
- POST /ai/generate-tasks


### 2.5 Progress Tracking Service
**Tech Stack:** Go + Gin + InfluxDB

**Responsibilities:**
- Track completed tasks
- Calculate skill metrics
- Generate progress reports
- Identify learning patterns
- Store learning history

**Endpoints:**
- POST /progress/task/complete
- GET /progress/user/:userId
- GET /progress/analytics/:userId
- GET /progress/history/:userId

### 2.6 GitHub Integration Service
**Tech Stack:** Node.js + Octokit

**Responsibilities:**
- Create repositories
- Generate project structure
- Initialize git configuration
- Generate README files

**Key Functions:**
```typescript
createRepository(name, description, isPrivate)
initializeProject(repoName, projectType, template)
generateReadme(projectDetails)
setupGitIgnore(language, framework)
```

**Endpoints:**
- POST /github/repos
- POST /github/repos/:id/init
- GET /github/templates
- POST /github/readme

## 3. Data Models

### User Profile
```typescript
interface UserProfile {
  id: string;
  email: string;
  passwordHash: string;
  name: string;
  role: 'student' | 'developer' | 'professional' | 'hobbyist';
  skillLevel: 'beginner' | 'intermediate' | 'advanced';
  goals: string[];
  preferences: {
    learningStyle: string;
    timeAvailability: number;
    preferredLanguages: string[];
    interests: string[];
  };
  createdAt: Date;
  updatedAt: Date;
}
```


### Learning Path
```typescript
interface LearningPath {
  id: string;
  userId: string;
  title: string;
  description: string;
  goals: string[];
  estimatedDuration: number;
  difficulty: string;
  topics: Topic[];
  status: 'active' | 'completed' | 'paused';
  createdAt: Date;
  updatedAt: Date;
}

interface Topic {
  id: string;
  title: string;
  description: string;
  order: number;
  estimatedTime: number;
  resources: Resource[];
  tasks: Task[];
  prerequisites: string[];
  status: 'pending' | 'in_progress' | 'completed';
}
```

### Daily Plan
```typescript
interface DailyPlan {
  id: string;
  userId: string;
  date: Date;
  topics: Topic[];
  estimatedTime: number;
  actualTime?: number;
  completionRate: number;
  notes?: string;
}
```

### Task
```typescript
interface Task {
  id: string;
  topicId: string;
  title: string;
  description: string;
  type: 'coding' | 'reading' | 'quiz' | 'project';
  difficulty: string;
  points: number;
  solution?: string;
  hints: string[];
  status: 'pending' | 'in_progress' | 'completed';
  completedAt?: Date;
}
```

### Progress Record
```typescript
interface ProgressRecord {
  id: string;
  userId: string;
  topicId: string;
  taskId?: string;
  action: 'started' | 'completed' | 'reviewed';
  timeSpent: number;
  score?: number;
  notes?: string;
  timestamp: Date;
}
```


## 4. Database Design

### PostgreSQL Schema

**users table:**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL,
  skill_level VARCHAR(50) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**learning_paths table:**
```sql
CREATE TABLE learning_paths (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  estimated_duration INTEGER,
  difficulty VARCHAR(50),
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**topics table:**
```sql
CREATE TABLE topics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  learning_path_id UUID REFERENCES learning_paths(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  order_index INTEGER NOT NULL,
  estimated_time INTEGER,
  status VARCHAR(50) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**tasks table:**
```sql
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  topic_id UUID REFERENCES topics(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  type VARCHAR(50) NOT NULL,
  difficulty VARCHAR(50),
  points INTEGER DEFAULT 0,
  status VARCHAR(50) DEFAULT 'pending',
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**progress_records table:**
```sql
CREATE TABLE progress_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  topic_id UUID REFERENCES topics(id),
  task_id UUID REFERENCES tasks(id),
  action VARCHAR(50) NOT NULL,
  time_spent INTEGER,
  score INTEGER,
  notes TEXT,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_progress_user_date ON progress_records(user_id, timestamp DESC);
```


## 5. API Design

### Base URL
`https://api.learningassistant.com/v1`

### Authentication APIs
```
POST   /auth/register              - Register new user
POST   /auth/login                 - User login
POST   /auth/refresh               - Refresh access token
POST   /auth/logout                - User logout
POST   /auth/forgot-password       - Request password reset
```

### Learning Path APIs
```
POST   /learning/paths             - Generate new learning path
GET    /learning/paths             - Get all user's paths
GET    /learning/paths/:id         - Get specific path
PUT    /learning/paths/:id         - Update learning path
DELETE /learning/paths/:id         - Delete learning path
GET    /learning/plans/daily       - Get today's plan
POST   /learning/topics/:id/start  - Mark topic as started
POST   /learning/topics/:id/complete - Mark topic as completed
```

### Code Assistance APIs
```
POST   /code/debug                 - Debug code
POST   /code/optimize              - Optimize code
POST   /code/translate             - Translate code
POST   /code/execute               - Execute code safely
POST   /code/explain               - Explain code
```

### AI Assistance APIs
```
POST   /ai/chat                    - Chat with AI
POST   /ai/explain                 - Explain concept
POST   /ai/summarize               - Summarize content
POST   /ai/generate-tasks          - Generate practice tasks
```

### Progress APIs
```
GET    /progress/overview          - Get progress overview
GET    /progress/analytics         - Get detailed analytics
POST   /progress/tasks/:id/complete - Mark task complete
GET    /progress/streaks           - Get learning streaks
```

### GitHub Integration APIs
```
POST   /github/repos               - Create repository
GET    /github/repos               - List user's repos
POST   /github/repos/:id/init      - Initialize project
POST   /github/readme              - Generate README
```


## 6. Technology Stack

### Frontend
- **Framework:** React 18 with TypeScript
- **State Management:** Redux Toolkit + RTK Query
- **UI Library:** Material-UI or Tailwind CSS
- **Code Editor:** Monaco Editor
- **Charts:** Recharts
- **Build Tool:** Vite

### Backend Services
- **Auth Service:** Node.js + Express + TypeScript
- **Learning Service:** Python + FastAPI
- **Code Service:** Node.js + NestJS + TypeScript
- **AI Service:** Python + FastAPI + LangChain
- **Progress Service:** Go + Gin
- **GitHub Service:** Node.js + Octokit

### Databases
- **Primary:** PostgreSQL 15
- **Cache:** Redis 7
- **Documents:** MongoDB 6
- **Vector DB:** Pinecone (for AI context)
- **Time-Series:** InfluxDB (for analytics)

### Infrastructure
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **CI/CD:** GitHub Actions
- **Cloud:** AWS (or GCP/Azure)
- **Monitoring:** Prometheus + Grafana
- **Logging:** ELK Stack

## 7. Security Design

### Authentication
**JWT Token Structure:**
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "role": "user",
  "iat": 1234567890,
  "exp": 1234571490
}
```

**Token Types:**
- Access Token (15 minutes)
- Refresh Token (7 days)

### API Security
**Rate Limiting:**
- Anonymous: 10 requests/minute
- Authenticated: 100 requests/minute
- AI endpoints: 20 requests/minute

**Input Validation:**
- Request body validation
- SQL injection prevention
- XSS protection
- CSRF tokens

### Code Execution Security
- Sandboxed Docker containers
- Resource limits (CPU, memory, time)
- Network isolation
- No file system access
- Language whitelist


### Data Security
- TLS 1.3 for data in transit
- AES-256 for data at rest
- Password hashing with bcrypt (12 rounds)
- API keys in secrets manager
- Encrypted database backups

## 8. Scalability & Performance

### Horizontal Scaling
**Auto-scaling Rules:**
```yaml
CPU > 70% → Scale up
CPU < 30% → Scale down
Min replicas: 2
Max replicas: 20
```

### Caching Strategy

**Multi-Layer Cache:**

1. **Browser Cache** - Static assets (1 year)
2. **CDN Cache** - CloudFront for global distribution
3. **Application Cache** (Redis)
   - User sessions: 15 min TTL
   - Learning paths: 1 hour TTL
   - AI responses: 1 hour TTL
4. **Database Cache** - Query results, read replicas

### Database Optimization
```sql
-- Index for progress queries
CREATE INDEX idx_progress_user_date 
ON progress_records(user_id, timestamp DESC);

-- Index for learning paths
CREATE INDEX idx_learning_path_user_status 
ON learning_paths(user_id, status);
```

### Performance Targets
- API endpoints: < 200ms (p95)
- AI explanations: < 2s (p95)
- Code execution: < 5s (p95)
- Page load: < 1s (p95)

**Throughput:**
- 10,000 concurrent users
- 100,000 requests/minute
- 1,000 AI requests/minute

## 9. Deployment Architecture

### Kubernetes Deployment

**Namespaces:**
- production
- staging
- development

**Services per Namespace:**
- auth-service (3 replicas)
- learning-service (3 replicas)
- code-service (5 replicas)
- ai-service (5 replicas)
- progress-service (2 replicas)
- github-service (2 replicas)


### Container Configuration Example
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-service
  namespace: production
spec:
  replicas: 5
  selector:
    matchLabels:
      app: ai-service
  template:
    metadata:
      labels:
        app: ai-service
    spec:
      containers:
      - name: ai-service
        image: learningassistant/ai-service:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secrets
              key: url
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-secrets
              key: openai
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
```

## 10. Monitoring & Observability

### Metrics to Track
- Request rate and latency
- Error rates by service
- Database query performance
- Cache hit rates
- AI API usage and costs
- User engagement metrics

### Alerting Rules
- Error rate > 1% → Page on-call
- Latency p95 > 1s → Warning
- Database CPU > 80% → Alert
- Service down → Page immediately

### Logging
- Structured JSON logs
- Correlation IDs for tracing
- Log levels: DEBUG, INFO, WARN, ERROR
- Centralized logging (ELK Stack)

### Distributed Tracing
- OpenTelemetry instrumentation
- Jaeger for visualization
- Track requests across services


## 11. User Workflows

### Initial Setup Flow
```
1. User creates account → POST /auth/register
2. Email verification → GET /auth/verify-email/:token
3. Complete onboarding → POST /users/onboarding
   - Select role (student/developer/etc.)
   - Set skill level
   - Define learning goals
   - Set time availability
4. Generate learning path → POST /learning/paths
5. Review and confirm plan
```

### Daily Learning Flow
```
1. User logs in → POST /auth/login
2. Fetch daily plan → GET /learning/plans/daily
3. View topics and resources
4. Start topic → POST /learning/topics/:id/start
5. Complete tasks → POST /progress/tasks/:id/complete
6. Ask AI for help → POST /ai/chat or /ai/explain
7. Mark topic complete → POST /learning/topics/:id/complete
8. System updates progress → Background job
```

### Code Assistance Flow
```
1. User pastes code → Frontend
2. Select action (debug/optimize/translate)
3. Send request → POST /code/{action}
4. AI analyzes code
5. Return suggestions with explanations
6. User applies changes
```

### GitHub Integration Flow
```
1. User requests repo creation → POST /github/repos
2. Provide project details (name, description, language)
3. Select template → GET /github/templates
4. Initialize project → POST /github/repos/:id/init
5. Generate README → POST /github/readme
6. Return repository URL
```

## 12. Data Flow Diagrams

### Learning Path Generation
```
User Profile → Learning Service → ML Model → Generate Path
                    ↓
              Store in PostgreSQL
                    ↓
              Cache in Redis
                    ↓
              Return to User
```

### AI Explanation Request
```
User Question → AI Service → Check Cache (Redis)
                    ↓ (miss)
              OpenAI API
                    ↓
              Process Response
                    ↓
              Cache Result
                    ↓
              Return to User
```

### Code Execution
```
User Code → Code Service → Validate Input
                ↓
          Create Docker Container
                ↓
          Execute with Limits
                ↓
          Capture Output
                ↓
          Destroy Container
                ↓
          Return Result
```


## 13. Message Queue Architecture

### Event-Driven Communication

**RabbitMQ Queues:**

1. **learning.path.generated**
   - Triggered when new path is created
   - Consumers: Progress Service, Notification Service

2. **task.completed**
   - Triggered when user completes task
   - Consumers: Progress Service, Analytics Service

3. **code.executed**
   - Triggered after code execution
   - Consumers: Analytics Service, Logging Service

4. **ai.request**
   - Triggered for AI operations
   - Consumers: AI Service (workers)

**Example Event:**
```json
{
  "eventType": "task.completed",
  "timestamp": "2026-02-15T10:30:00Z",
  "userId": "user-123",
  "taskId": "task-456",
  "topicId": "topic-789",
  "timeSpent": 45,
  "score": 95
}
```

## 14. Error Handling Strategy

### Error Response Format
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "User-friendly error message",
    "details": "Technical details for debugging",
    "timestamp": "2026-02-15T10:30:00Z",
    "requestId": "req-abc-123"
  }
}
```

### Error Categories
- **4xx Client Errors:** Invalid input, authentication failures
- **5xx Server Errors:** Service failures, database errors
- **Custom Codes:** AI_QUOTA_EXCEEDED, CODE_EXECUTION_TIMEOUT

### Retry Strategy
- Exponential backoff for external API calls
- Circuit breaker pattern for failing services
- Dead letter queue for failed messages

## 15. Disaster Recovery

### Backup Strategy
- **Database:** Daily full backup, hourly incremental
- **Retention:** 30 days
- **Cross-region replication**
- **Automated restore testing**

### High Availability
- Multi-AZ deployment
- Automatic failover
- 99.9% uptime SLA
- RTO: 1 hour
- RPO: 15 minutes

## 16. Cost Optimization

### Strategies
- Reserved instances for baseline load
- Spot instances for batch processing
- Auto-scaling to match demand
- S3 lifecycle policies
- AI API call caching
- Database query optimization

### Estimated Monthly Costs (1000 active users)
- Compute (EKS): $500
- Database (RDS): $300
- Cache (ElastiCache): $100
- Storage (S3): $50
- CDN (CloudFront): $100
- AI API (OpenAI): $1000-2000
- Monitoring: $100
- **Total: ~$2,150-3,150/month**


## 17. Development Phases

### Phase 1: MVP (Months 1-3)
**Core Features:**
- User authentication and profiles
- Basic learning path generation
- Simple AI explanations
- Code debugging assistance
- Basic progress tracking
- Simple web interface

**Deliverables:**
- Auth Service
- Learning Service (basic)
- AI Service (basic)
- Frontend (core pages)
- PostgreSQL + Redis setup

### Phase 2: Enhanced Features (Months 4-6)
**Additional Features:**
- Code optimization and translation
- GitHub integration
- Advanced progress analytics
- Resource recommendations
- Daily plan generation
- Improved UI/UX

**Deliverables:**
- Code Service
- GitHub Service
- Progress Service
- Enhanced frontend
- Analytics dashboard

### Phase 3: Advanced Capabilities (Months 7-9)
**Advanced Features:**
- Adaptive learning algorithms
- Community features
- Mobile app (React Native)
- Advanced integrations
- Gamification
- Premium features

**Deliverables:**
- ML-based recommendations
- Mobile applications
- Advanced analytics
- Payment integration

## 18. Testing Strategy

### Unit Testing
- Jest for Node.js services
- pytest for Python services
- Go testing package
- Target: 80% code coverage

### Integration Testing
- API endpoint testing
- Database integration tests
- External service mocking
- Postman/Newman for API tests

### End-to-End Testing
- Cypress for frontend
- User workflow testing
- Cross-browser testing

### Performance Testing
- Load testing with k6
- Stress testing
- Latency benchmarks
- Database query optimization

### Security Testing
- OWASP Top 10 checks
- Penetration testing
- Dependency vulnerability scanning
- Code security analysis

## 19. CI/CD Pipeline

### GitHub Actions Workflow
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test
      - name: Code coverage
        run: npm run coverage

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker image
        run: docker build -t app:${{ github.sha }} .
      - name: Push to registry
        run: docker push app:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes
        run: kubectl apply -f k8s/
```


## 20. API Request/Response Examples

### Generate Learning Path
**Request:**
```http
POST /v1/learning/paths
Authorization: Bearer <token>
Content-Type: application/json

{
  "goals": ["Learn Python", "Build web applications"],
  "skillLevel": "beginner",
  "timeAvailability": 10,
  "duration": 90
}
```

**Response:**
```json
{
  "id": "path-123",
  "title": "Python Web Development Journey",
  "description": "A comprehensive path to learn Python and web development",
  "estimatedDuration": 90,
  "topics": [
    {
      "id": "topic-1",
      "title": "Python Basics",
      "order": 1,
      "estimatedTime": 300,
      "resources": [
        {
          "type": "article",
          "title": "Python for Beginners",
          "url": "https://example.com/python-basics"
        }
      ],
      "tasks": [
        {
          "id": "task-1",
          "title": "Write your first Python program",
          "type": "coding",
          "difficulty": "easy"
        }
      ]
    }
  ]
}
```

### Debug Code
**Request:**
```http
POST /v1/code/debug
Authorization: Bearer <token>
Content-Type: application/json

{
  "code": "def add(a, b):\n  return a + b\n\nresult = add(5, '10')",
  "language": "python",
  "error": "TypeError: unsupported operand type(s)"
}
```

**Response:**
```json
{
  "analysis": {
    "issue": "Type mismatch in addition operation",
    "explanation": "You're trying to add an integer (5) with a string ('10'). Python cannot add these different types.",
    "suggestion": "Convert the string to an integer before adding",
    "fixedCode": "def add(a, b):\n  return a + b\n\nresult = add(5, int('10'))"
  }
}
```

### AI Explanation
**Request:**
```http
POST /v1/ai/explain
Authorization: Bearer <token>
Content-Type: application/json

{
  "concept": "recursion",
  "skillLevel": "beginner",
  "context": "learning Python"
}
```

**Response:**
```json
{
  "explanation": "Recursion is when a function calls itself to solve a problem. Think of it like Russian nesting dolls - each doll contains a smaller version of itself until you reach the smallest one.",
  "example": "def countdown(n):\n  if n == 0:\n    print('Done!')\n  else:\n    print(n)\n    countdown(n - 1)",
  "keyPoints": [
    "A recursive function must have a base case to stop",
    "Each recursive call works on a smaller problem",
    "Useful for problems that can be broken into similar sub-problems"
  ]
}
```

## 21. Security Considerations

### Authentication Flow
```
1. User submits credentials
2. Server validates credentials
3. Generate JWT access token (15 min)
4. Generate refresh token (7 days)
5. Store refresh token in httpOnly cookie
6. Return access token in response body
7. Client stores access token in memory
8. Include access token in Authorization header
9. When expired, use refresh token to get new access token
```

### Code Execution Sandbox
```dockerfile
FROM alpine:latest
RUN adduser -D -u 1000 sandbox
USER sandbox
WORKDIR /sandbox
# No network access
# Limited CPU and memory
# 5 second timeout
# Read-only file system
```

### Rate Limiting Implementation
```typescript
const rateLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100, // 100 requests per minute
  message: 'Too many requests, please try again later',
  standardHeaders: true,
  legacyHeaders: false,
});
```

## 22. Scalability Patterns

### Database Sharding Strategy
- Shard by user_id for horizontal scaling
- Each shard handles subset of users
- Consistent hashing for distribution

### Caching Patterns
- **Cache-Aside:** Application checks cache first
- **Write-Through:** Write to cache and DB simultaneously
- **Write-Behind:** Write to cache, async write to DB

### Load Balancing
- Round-robin for stateless services
- Least connections for long-running requests
- IP hash for sticky sessions (WebSocket)

## 23. Future Enhancements

### Planned Features
- Voice interaction support
- AR/VR learning experiences
- Peer learning and mentorship
- Live coding sessions with AI
- Integration with coding platforms (LeetCode, HackerRank)
- Certification preparation tracks
- Team/classroom management
- Offline mode support
- Native mobile apps (iOS/Android)
- Browser extensions

### Technology Upgrades
- GraphQL API alongside REST
- WebSocket for real-time features
- Server-sent events for notifications
- Edge computing for global performance
- Blockchain for certificates

---

## Summary

This system design provides a comprehensive, scalable architecture for an AI-powered learning assistant. The microservices approach enables independent development and scaling, while the multi-layer caching and optimization strategies ensure excellent performance. The design prioritizes security, reliability, and user experience while maintaining flexibility for future enhancements.

**Key Strengths:**
- Modular microservices architecture
- Comprehensive security measures
- Multi-layer caching for performance
- Event-driven communication
- Scalable infrastructure
- Clear development phases
- Cost-effective design

**Next Steps:**
1. Set up development environment
2. Implement Phase 1 MVP features
3. Deploy to staging environment
4. Conduct user testing
5. Iterate based on feedback
6. Launch production version
