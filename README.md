# Kiro MSA Review Service

## Overview

The Kiro MSA Review Service is a specialized microservice within the Kiro microservices architecture, responsible for managing product reviews, ratings, and customer feedback. This service provides comprehensive review management capabilities including review creation, moderation, rating aggregation, sentiment analysis, and review helpfulness tracking.

As a key component of the e-commerce platform, the Review Service integrates with other microservices to enhance the customer experience and provide valuable product insights:
- **kiro-msa-frontend**: Web interface for displaying and submitting reviews
- **kiro-msa-product**: Association with products and rating aggregation
- **kiro-msa-search**: Review content indexing for searchability

## Architecture

### Microservices Context

The Review Service follows domain-driven design principles and serves as the source of truth for all review-related data within the Kiro ecosystem.

```
┌─────────────────────────────────────────┐
│        Kiro MSA Frontend                │
│     (Web Application / Customer)        │
└───────────────┬─────────────────────────┘
                │
        ┌───────┴───────┐
        │  API Gateway  │  (optional)
        └───────┬───────┘
                │
    ┌───────────┼───────────────┐
    │           │               │
┌───▼─────┐ ┌──▼──────┐  ┌────▼─────┐
│ Product │ │ Search  │  │  Review  │
│ Service │◄┤ Service │◄─┤  Service │
└─────────┘ └─────────┘  └──────────┘
                               │
                          ┌────▼──────┐
                          │  Database │
                          │  (Reviews │
                          │   & Ratings)│
                          └───────────┘
```

### Key Features

- **Review Management**: Full CRUD operations for product reviews
- **Rating System**: 5-star rating with average calculation
- **Review Moderation**: Content moderation and approval workflow
- **Sentiment Analysis**: Automatic sentiment detection (positive, neutral, negative)
- **Helpfulness Tracking**: Vote system for review helpfulness
- **Review Verification**: Verified purchase badges
- **Media Support**: Image and video attachments for reviews
- **Comment Threads**: Responses and discussions on reviews
- **Spam Detection**: Automatic spam and inappropriate content filtering
- **Analytics**: Review statistics and insights
- **Product Integration**: Automatic product rating updates
- **Search Integration**: Full-text search capabilities
- **Audit Trail**: Complete review change history

## Technology Stack

### Core Technologies
- **Framework**: [Specify: Spring Boot, Express.js, FastAPI, Go Fiber, etc.]
- **Language**: [Specify: Java, Node.js/TypeScript, Python, Go, etc.]
- **Database**: [Specify: PostgreSQL, MySQL, MongoDB, etc.]
- **Cache**: Redis
- **Message Queue**: [Specify: RabbitMQ, Kafka, AWS SQS, etc.]

### Additional Libraries & Tools
- **ORM/Database Access**: [Specify: JPA/Hibernate, TypeORM, SQLAlchemy, GORM, etc.]
- **Validation**: [Specify: Bean Validation, Joi, Pydantic, etc.]
- **API Documentation**: Swagger/OpenAPI
- **Logging**: [Specify: SLF4J/Logback, Winston, Python logging, etc.]
- **Testing**: [Specify: JUnit, Jest, pytest, Go testing, etc.]
- **Monitoring**: Prometheus metrics, Health checks
- **NLP/ML**: [Optional: Natural language processing for sentiment analysis]

## Prerequisites

Before setting up the project, ensure you have the following installed:

- **Runtime**: [Specify: JDK 17+, Node.js 18+, Python 3.10+, Go 1.21+]
- **Database**: PostgreSQL 14+ (or specified database)
- **Redis**: Version 6.x or higher
- **Docker**: For containerized deployment (optional)
- **Git**: For version control

## Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YonghoChoi/kiro-msa-review.git
   cd kiro-msa-review
   ```

2. **Install dependencies**
   
   For Node.js:
   ```bash
   npm install
   # or
   yarn install
   ```
   
   For Java/Maven:
   ```bash
   mvn clean install
   ```
   
   For Python:
   ```bash
   pip install -r requirements.txt
   # or
   poetry install
   ```
   
   For Go:
   ```bash
   go mod download
   ```

3. **Configure environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   # Server Configuration
   PORT=8083
   NODE_ENV=development
   
   # Database Configuration
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=kiro_review
   DB_USER=postgres
   DB_PASSWORD=your_password
   DB_SSL=false
   
   # Redis Configuration
   REDIS_HOST=localhost
   REDIS_PORT=6379
   REDIS_PASSWORD=
   REDIS_DB=0
   
   # Message Queue Configuration
   MQ_HOST=localhost
   MQ_PORT=5672
   MQ_USER=guest
   MQ_PASSWORD=guest
   
   # API Configuration
   API_VERSION=v1
   API_PREFIX=/api
   
   # External Services
   PRODUCT_SERVICE_URL=http://localhost:8081
   SEARCH_SERVICE_URL=http://localhost:8082
   
   # Security
   JWT_SECRET=your_jwt_secret_key_here
   API_KEY=your_api_key_here
   
   # Moderation
   ENABLE_AUTO_MODERATION=true
   PROFANITY_FILTER_ENABLED=true
   
   # Logging
   LOG_LEVEL=debug
   LOG_FORMAT=json
   ```

4. **Set up the database**
   
   Create the database:
   ```bash
   createdb kiro_review
   ```
   
   Run migrations:
   ```bash
   # For Node.js (TypeORM example)
   npm run migration:run
   
   # For Java (Flyway/Liquibase)
   mvn flyway:migrate
   
   # For Python (Alembic)
   alembic upgrade head
   
   # For Go (golang-migrate)
   migrate -path ./migrations -database "postgresql://localhost:5432/kiro_review?sslmode=disable" up
   ```

### Development

#### Running the Development Server

For Node.js:
```bash
npm run dev
# or
yarn dev
```

For Java:
```bash
mvn spring-boot:run
```

For Python:
```bash
uvicorn main:app --reload --port 8083
# or
python manage.py runserver 8083
```

For Go:
```bash
go run main.go
# or with air for hot reloading
air
```

The API will be available at `http://localhost:8083`

#### Building for Production

For Node.js:
```bash
npm run build
npm start
```

For Java:
```bash
mvn clean package
java -jar target/kiro-msa-review-1.0.0.jar
```

For Python:
```bash
# Using Gunicorn
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app --bind 0.0.0.0:8083
```

For Go:
```bash
go build -o bin/review-service
./bin/review-service
```

#### Running Tests

```bash
# Run all tests
npm test              # Node.js
mvn test              # Java
pytest                # Python
go test ./...         # Go

# Run with coverage
npm run test:coverage # Node.js
mvn test jacoco:report # Java
pytest --cov=.        # Python
go test -cover ./...  # Go

# Run integration tests
npm run test:integration # Node.js
mvn verify               # Java
pytest tests/integration # Python
go test -tags=integration ./... # Go
```

#### Linting and Code Quality

```bash
# Run linter
npm run lint          # Node.js
mvn checkstyle:check  # Java
pylint src/           # Python
golangci-lint run     # Go

# Fix linting issues
npm run lint:fix      # Node.js
gofmt -w .            # Go

# Format code
npm run format        # Node.js (Prettier)
black .               # Python
gofmt -w .            # Go
```

## Project Structure

```
kiro-msa-review/
├── src/
│   ├── config/              # Configuration files
│   ├── controllers/         # Request handlers
│   │   ├── review.controller.ts
│   │   └── rating.controller.ts
│   ├── services/            # Business logic layer
│   │   ├── review.service.ts
│   │   ├── rating.service.ts
│   │   ├── moderation.service.ts
│   │   └── sentiment.service.ts
│   ├── repositories/        # Data access layer
│   │   ├── review.repository.ts
│   │   └── rating.repository.ts
│   ├── models/              # Data models/entities
│   │   ├── review.model.ts
│   │   ├── rating.model.ts
│   │   └── comment.model.ts
│   ├── dto/                 # Data transfer objects
│   │   ├── review.dto.ts
│   │   └── rating.dto.ts
│   ├── middleware/          # Express/API middleware
│   │   ├── auth.middleware.ts
│   │   ├── validation.middleware.ts
│   │   └── error.middleware.ts
│   ├── utils/               # Utility functions
│   │   ├── logger.ts
│   │   ├── cache.ts
│   │   └── sentiment-analyzer.ts
│   ├── events/              # Event handlers
│   │   └── review.events.ts
│   ├── routes/              # API routes
│   │   └── review.routes.ts
│   └── index.ts             # Application entry point
├── tests/
│   ├── unit/                # Unit tests
│   ├── integration/         # Integration tests
│   └── fixtures/            # Test data
├── migrations/              # Database migrations
├── docs/                    # Additional documentation
│   ├── api.md              # API documentation
│   └── architecture.md     # Architecture details
├── scripts/                 # Utility scripts
│   ├── seed.ts             # Database seeding
│   └── backup.sh           # Backup scripts
├── .env.example             # Example environment variables
├── .gitignore               # Git ignore rules
├── Dockerfile               # Docker configuration
├── docker-compose.yml       # Docker Compose setup
├── package.json             # Dependencies (Node.js)
├── pom.xml                  # Dependencies (Java)
├── requirements.txt         # Dependencies (Python)
├── go.mod                   # Dependencies (Go)
└── README.md                # This file
```

## API Endpoints

### Base URL
```
http://localhost:8083/api/v1
```

### Review Management

#### List Reviews
```http
GET /reviews
```

Query Parameters:
- `page` (integer): Page number (default: 1)
- `limit` (integer): Items per page (default: 20, max: 100)
- `product_id` (string): Filter by product ID
- `user_id` (string): Filter by user ID
- `rating` (integer): Filter by rating (1-5)
- `status` (string): Filter by status (pending, approved, rejected)
- `verified_purchase` (boolean): Filter by verified purchases
- `sort` (string): Sort field (rating, created_at, helpfulness)
- `order` (string): Sort order (asc, desc)

Response:
```json
{
  "data": [
    {
      "id": "uuid",
      "product_id": "uuid",
      "user_id": "uuid",
      "user_name": "John Doe",
      "rating": 5,
      "title": "Great Product!",
      "content": "This product exceeded my expectations...",
      "verified_purchase": true,
      "sentiment": "positive",
      "helpful_count": 42,
      "not_helpful_count": 3,
      "images": ["url1", "url2"],
      "status": "approved",
      "created_at": "2025-01-01T00:00:00Z",
      "updated_at": "2025-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

#### Get Review by ID
```http
GET /reviews/:id
```

Response:
```json
{
  "id": "uuid",
  "product_id": "uuid",
  "user_id": "uuid",
  "user_name": "John Doe",
  "user_avatar": "https://example.com/avatar.jpg",
  "rating": 5,
  "title": "Great Product!",
  "content": "This product exceeded my expectations. The quality is outstanding...",
  "verified_purchase": true,
  "sentiment": "positive",
  "sentiment_score": 0.92,
  "pros": ["High quality", "Fast delivery", "Great value"],
  "cons": ["Packaging could be better"],
  "helpful_count": 42,
  "not_helpful_count": 3,
  "images": [
    {
      "url": "https://example.com/review-image1.jpg",
      "thumbnail": "https://example.com/review-image1-thumb.jpg",
      "order": 1
    }
  ],
  "videos": [
    {
      "url": "https://example.com/review-video1.mp4",
      "thumbnail": "https://example.com/review-video1-thumb.jpg"
    }
  ],
  "comments": [
    {
      "id": "uuid",
      "user_id": "uuid",
      "user_name": "Jane Smith",
      "content": "Thanks for the detailed review!",
      "created_at": "2025-01-02T00:00:00Z"
    }
  ],
  "status": "approved",
  "moderation_notes": null,
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z"
}
```

#### Create Review
```http
POST /reviews
Authorization: Bearer {token}
Content-Type: application/json
```

Request Body:
```json
{
  "product_id": "uuid",
  "rating": 5,
  "title": "Great Product!",
  "content": "This product exceeded my expectations...",
  "pros": ["High quality", "Fast delivery"],
  "cons": ["Packaging could be better"],
  "images": ["url1", "url2"],
  "videos": ["url1"]
}
```

Response: `201 Created` with review object

#### Update Review
```http
PUT /reviews/:id
Authorization: Bearer {token}
Content-Type: application/json
```

Request Body: Partial review object

Response: `200 OK` with updated review object

#### Delete Review
```http
DELETE /reviews/:id
Authorization: Bearer {token}
```

Response: `204 No Content`

### Rating Management

#### Get Product Rating Summary
```http
GET /products/:product_id/rating-summary
```

Response:
```json
{
  "product_id": "uuid",
  "average_rating": 4.5,
  "total_reviews": 150,
  "rating_distribution": {
    "5": 85,
    "4": 40,
    "3": 15,
    "2": 5,
    "1": 5
  },
  "verified_purchase_percentage": 78.5,
  "sentiment_distribution": {
    "positive": 120,
    "neutral": 20,
    "negative": 10
  }
}
```

### Review Helpfulness

#### Mark Review as Helpful
```http
POST /reviews/:id/helpful
Authorization: Bearer {token}
```

Response:
```json
{
  "review_id": "uuid",
  "helpful_count": 43,
  "not_helpful_count": 3
}
```

#### Mark Review as Not Helpful
```http
POST /reviews/:id/not-helpful
Authorization: Bearer {token}
```

Response:
```json
{
  "review_id": "uuid",
  "helpful_count": 42,
  "not_helpful_count": 4
}
```

### Review Comments

#### List Review Comments
```http
GET /reviews/:id/comments
```

Response:
```json
{
  "data": [
    {
      "id": "uuid",
      "review_id": "uuid",
      "user_id": "uuid",
      "user_name": "Jane Smith",
      "content": "Thanks for the detailed review!",
      "created_at": "2025-01-02T00:00:00Z"
    }
  ]
}
```

#### Add Comment to Review
```http
POST /reviews/:id/comments
Authorization: Bearer {token}
Content-Type: application/json
```

Request Body:
```json
{
  "content": "Thanks for the detailed review!"
}
```

Response: `201 Created` with comment object

### Moderation (Admin Only)

#### Approve Review
```http
POST /admin/reviews/:id/approve
Authorization: Bearer {admin_token}
```

Response: `200 OK`

#### Reject Review
```http
POST /admin/reviews/:id/reject
Authorization: Bearer {admin_token}
Content-Type: application/json
```

Request Body:
```json
{
  "reason": "Inappropriate content"
}
```

Response: `200 OK`

#### Get Pending Reviews
```http
GET /admin/reviews/pending
Authorization: Bearer {admin_token}
```

Response: List of pending reviews

### Health & Monitoring

#### Health Check
```http
GET /health
```

Response:
```json
{
  "status": "healthy",
  "timestamp": "2025-01-01T00:00:00Z",
  "services": {
    "database": "up",
    "redis": "up",
    "message_queue": "up"
  }
}
```

#### Metrics
```http
GET /metrics
```

Returns Prometheus-formatted metrics

## Database Schema

### Reviews Table
```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL,
    user_id UUID NOT NULL,
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    verified_purchase BOOLEAN DEFAULT false,
    sentiment VARCHAR(20),
    sentiment_score DECIMAL(3, 2),
    helpful_count INTEGER DEFAULT 0,
    not_helpful_count INTEGER DEFAULT 0,
    status VARCHAR(20) DEFAULT 'pending',
    moderation_notes TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    deleted_at TIMESTAMP
);

CREATE INDEX idx_reviews_product ON reviews(product_id);
CREATE INDEX idx_reviews_user ON reviews(user_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
CREATE INDEX idx_reviews_status ON reviews(status);
CREATE INDEX idx_reviews_created_at ON reviews(created_at);
```

### Review Media Table
```sql
CREATE TABLE review_media (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id UUID REFERENCES reviews(id) ON DELETE CASCADE,
    type VARCHAR(20) NOT NULL, -- 'image' or 'video'
    url VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    display_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_review_media_review ON review_media(review_id);
```

### Review Helpfulness Table
```sql
CREATE TABLE review_helpfulness (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id UUID REFERENCES reviews(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,
    is_helpful BOOLEAN NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(review_id, user_id)
);

CREATE INDEX idx_review_helpfulness_review ON review_helpfulness(review_id);
```

### Review Comments Table
```sql
CREATE TABLE review_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id UUID REFERENCES reviews(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    deleted_at TIMESTAMP
);

CREATE INDEX idx_review_comments_review ON review_comments(review_id);
```

### Product Rating Summary (Materialized View)
```sql
CREATE MATERIALIZED VIEW product_rating_summary AS
SELECT 
    product_id,
    AVG(rating) as average_rating,
    COUNT(*) as total_reviews,
    COUNT(CASE WHEN rating = 5 THEN 1 END) as five_star_count,
    COUNT(CASE WHEN rating = 4 THEN 1 END) as four_star_count,
    COUNT(CASE WHEN rating = 3 THEN 1 END) as three_star_count,
    COUNT(CASE WHEN rating = 2 THEN 1 END) as two_star_count,
    COUNT(CASE WHEN rating = 1 THEN 1 END) as one_star_count,
    COUNT(CASE WHEN verified_purchase = true THEN 1 END) as verified_purchase_count
FROM reviews
WHERE status = 'approved' AND deleted_at IS NULL
GROUP BY product_id;

CREATE UNIQUE INDEX idx_product_rating_summary_product ON product_rating_summary(product_id);
```

## Event Publishing

The Review Service publishes events to the message queue for other services to consume:

### Event Types

#### review.created
```json
{
  "event_type": "review.created",
  "timestamp": "2025-01-01T00:00:00Z",
  "review_id": "uuid",
  "data": {
    "product_id": "uuid",
    "user_id": "uuid",
    "rating": 5,
    "verified_purchase": true
  }
}
```

#### review.approved
```json
{
  "event_type": "review.approved",
  "timestamp": "2025-01-01T00:00:00Z",
  "review_id": "uuid",
  "data": {
    "product_id": "uuid",
    "rating": 5
  }
}
```

#### review.updated
```json
{
  "event_type": "review.updated",
  "timestamp": "2025-01-01T00:00:00Z",
  "review_id": "uuid",
  "changes": {
    "rating": {"old": 4, "new": 5}
  }
}
```

#### review.deleted
```json
{
  "event_type": "review.deleted",
  "timestamp": "2025-01-01T00:00:00Z",
  "review_id": "uuid",
  "product_id": "uuid"
}
```

#### rating.updated
```json
{
  "event_type": "rating.updated",
  "timestamp": "2025-01-01T00:00:00Z",
  "product_id": "uuid",
  "rating_summary": {
    "average_rating": 4.5,
    "total_reviews": 150
  }
}
```

## Caching Strategy

### Cache Keys
- `review:{id}` - Individual review details (TTL: 30 minutes)
- `reviews:product:{product_id}:{page}` - Product reviews list (TTL: 5 minutes)
- `rating:summary:{product_id}` - Product rating summary (TTL: 10 minutes)
- `reviews:user:{user_id}` - User's reviews (TTL: 10 minutes)

### Cache Invalidation
- On review creation/update/delete: Invalidate related review and product caches
- On review approval: Invalidate product rating summary and product review lists
- On helpfulness vote: Invalidate individual review cache


## Deployment

### Docker

Build and run the service using Docker:

```bash
# Build the Docker image
docker build -t kiro-msa-review:latest .

# Run the container
docker run -d \
  --name kiro-review-service \
  -p 8083:8083 \
  -e DB_HOST=postgres \
  -e REDIS_HOST=redis \
  kiro-msa-review:latest
```

### Docker Compose

For local development with all dependencies:

```bash
docker-compose up -d
```

Example `docker-compose.yml`:
```yaml
version: '3.8'

services:
  review-service:
    build: .
    ports:
      - "8083:8083"
    environment:
      - DB_HOST=postgres
      - REDIS_HOST=redis
      - MQ_HOST=rabbitmq
      - PRODUCT_SERVICE_URL=http://product-service:8081
    depends_on:
      - postgres
      - redis
      - rabbitmq

  postgres:
    image: postgres:14-alpine
    environment:
      - POSTGRES_DB=kiro_review
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"

  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"

volumes:
  postgres_data:
```

### Kubernetes

Example Kubernetes deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kiro-review-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: kiro-review-service
  template:
    metadata:
      labels:
        app: kiro-review-service
    spec:
      containers:
      - name: review-service
        image: kiro-msa-review:latest
        ports:
        - containerPort: 8083
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: review-config
              key: db_host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: review-secrets
              key: db_password
        livenessProbe:
          httpGet:
            path: /health
            port: 8083
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8083
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: kiro-review-service
spec:
  selector:
    app: kiro-review-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8083
  type: LoadBalancer
```

## Configuration

### Environment-Specific Configurations

Create separate environment files for different stages:

- `.env.development` - Development environment
- `.env.staging` - Staging environment
- `.env.production` - Production environment

### Configuration Management

Use configuration management tools for production:
- Kubernetes ConfigMaps and Secrets
- AWS Parameter Store / Secrets Manager
- HashiCorp Vault
- Environment-specific config files

## Testing Strategy

### Unit Tests
- Test individual functions and methods in isolation
- Mock external dependencies (database, cache, message queue, external services)
- Focus on business logic validation (rating calculations, sentiment analysis)
- Target: 80%+ code coverage

### Integration Tests
- Test API endpoints with real database
- Verify database transactions
- Test event publishing and consumption
- Test caching behavior
- Test moderation workflows

### Load Testing
- Use tools like Apache JMeter, k6, or Artillery
- Test concurrent review submissions
- Test read-heavy scenarios (product review listing)
- Monitor performance metrics
- Test rating aggregation performance

### Test Data
- Use fixtures for consistent test data
- Implement database seeding scripts
- Clean up test data after each test run
- Include various review scenarios (different ratings, verified/unverified, etc.)

## Performance Optimization

### Database Optimization
- Use appropriate indexes on frequently queried columns
- Implement database connection pooling
- Use materialized views for rating summaries
- Use read replicas for read-heavy operations
- Optimize complex aggregation queries with EXPLAIN ANALYZE

### Caching
- Cache product rating summaries aggressively
- Cache frequently accessed reviews
- Implement cache-aside pattern
- Use Redis for distributed caching
- Set appropriate TTL values based on data volatility

### API Optimization
- Implement pagination for list endpoints
- Use field selection to return only needed data
- Implement ETags for conditional requests
- Enable GZIP compression
- Denormalize data for faster reads (e.g., include user info in reviews)

### Monitoring
- Track API response times
- Monitor database query performance
- Track cache hit/miss ratios
- Monitor sentiment analysis performance
- Set up alerts for degraded performance

## Security

### Authentication & Authorization
- JWT-based authentication
- Role-based access control (RBAC)
- Users can only edit/delete their own reviews
- Admin-only endpoints for moderation
- API key authentication for service-to-service communication

### Data Protection
- Encrypt sensitive data at rest
- Use SSL/TLS for data in transit
- Implement input validation and sanitization
- Prevent SQL injection with parameterized queries
- Sanitize user-generated content (reviews, comments)

### Content Moderation
- Automatic profanity filtering
- Spam detection algorithms
- Rate limiting on review submissions
- Manual moderation queue for flagged content
- User reporting mechanism

### Security Best Practices
- Never commit secrets to version control
- Use environment variables for sensitive configuration
- Implement rate limiting to prevent abuse
- Keep dependencies up to date
- Regular security audits and vulnerability scanning
- Validate file uploads (images, videos)

### Reporting Security Vulnerabilities

If you discover a security vulnerability, please email security@kiro.com instead of using the issue tracker.

## Monitoring and Logging

### Application Monitoring
- Use APM tools (New Relic, DataDog, Elastic APM)
- Track key metrics (requests/sec, response time, error rate)
- Monitor database connection pool
- Track cache performance
- Monitor sentiment analysis accuracy

### Logging
- Structured logging (JSON format)
- Log levels: ERROR, WARN, INFO, DEBUG
- Include correlation IDs for request tracking
- Avoid logging sensitive information (user PII, passwords, tokens)
- Log review moderation actions for audit trail

### Metrics
Expose Prometheus metrics:
- `http_requests_total` - Total HTTP requests
- `http_request_duration_seconds` - Request duration histogram
- `reviews_created_total` - Total reviews created
- `reviews_approved_total` - Total reviews approved
- `reviews_rejected_total` - Total reviews rejected
- `rating_updates_total` - Total rating updates
- `cache_hits_total` / `cache_misses_total` - Cache performance
- `sentiment_analysis_duration_seconds` - Sentiment analysis performance

### Alerts
Set up alerts for:
- High error rates (> 5%)
- Slow response times (> 1s p95)
- Database connection issues
- Spike in pending reviews
- Service unavailability
- High rejection rates (potential spam attack)

## Troubleshooting

### Common Issues

#### Issue: Service won't start
**Solution**:
- Check database connection: `psql -h localhost -U postgres -d kiro_review`
- Verify environment variables are set correctly
- Check if port 8083 is already in use: `lsof -i :8083`
- Review logs for detailed error messages

#### Issue: Database migration fails
**Solution**:
- Ensure database exists and is accessible
- Check migration scripts for syntax errors
- Verify database user has necessary permissions
- Review migration history table

#### Issue: High response times
**Solution**:
- Check database query performance with EXPLAIN
- Verify cache is working correctly
- Monitor connection pool utilization
- Check for N+1 query problems
- Review materialized view refresh strategy

#### Issue: Rating summary not updating
**Solution**:
- Check if materialized view needs refresh
- Verify event publishing is working
- Check cache invalidation logic
- Review database triggers (if used)

#### Issue: Sentiment analysis errors
**Solution**:
- Verify NLP library is properly installed
- Check for language compatibility
- Review sentiment model configuration
- Consider fallback to simple keyword-based analysis

## Contributing

We welcome contributions! Please follow these guidelines:

### Development Workflow

1. **Fork the repository** and create your branch from `main`
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following the code style guidelines

3. **Write or update tests** for your changes

4. **Run the test suite** to ensure everything passes
   ```bash
   npm test
   npm run lint
   ```

5. **Commit your changes** with clear, descriptive messages
   ```bash
   git commit -m "feat: add review comment support"
   ```

### Commit Message Convention

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks
- `perf:` Performance improvements

### Code Style Guidelines

- Follow the existing code style and patterns
- Use meaningful variable and function names
- Write self-documenting code with minimal comments
- Keep functions small and focused on a single responsibility
- Use type annotations (TypeScript, Python type hints, etc.)
- Handle errors appropriately
- Validate input data thoroughly

### Pull Request Process

1. Update the README.md with details of changes if applicable
2. Ensure all tests pass and code meets quality standards
3. Update API documentation for any endpoint changes
4. Request review from at least one maintainer
5. Address review feedback promptly

### Code Review Checklist

- [ ] Code follows project style guidelines
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] No security vulnerabilities introduced
- [ ] Performance impact is considered
- [ ] Database migrations are included (if needed)
- [ ] Error handling is appropriate
- [ ] Content moderation considered for user input

## Support and Communication

### Getting Help

- **Documentation**: Check this README and API documentation
- **Issues**: Report bugs or request features via GitHub Issues
- **Discussions**: Use GitHub Discussions for questions and ideas

### Reporting Bugs

When reporting bugs, please include:
- Description of the issue
- Steps to reproduce
- Expected behavior
- Actual behavior
- Log excerpts (with sensitive data removed)
- Environment details (OS, runtime version, etc.)

### Requesting Features

For feature requests, provide:
- Clear description of the feature
- Use case and business value
- Any relevant examples or references
- Potential implementation approach

## Roadmap

### Current Version (v1.0.0)
- Core review CRUD operations
- 5-star rating system
- Basic moderation workflow
- Product rating aggregation

### Upcoming Features
- [ ] Advanced sentiment analysis with ML
- [ ] Review media (images/videos) support
- [ ] Review comment threads
- [ ] Review templates for common products
- [ ] AI-powered review summarization
- [ ] Multi-language support
- [ ] Review rewards/incentives system
- [ ] Seller responses to reviews
- [ ] Review comparison tools
- [ ] Fake review detection using ML
- [ ] Review analytics dashboard
- [ ] Export reviews for analytics

## API Documentation

Full API documentation is available via Swagger/OpenAPI:
- Development: `http://localhost:8083/api-docs`
- Production: `https://api.kiro.com/review/api-docs`

## Maintenance

### Dependency Updates
- Regularly update dependencies to patch security vulnerabilities
- Test thoroughly after major version updates
- Keep runtime version updated
- Monitor security advisories

### Database Maintenance
- Regular database backups
- Periodic vacuum and analyze (PostgreSQL)
- Refresh materialized views regularly
- Monitor table sizes and indexes
- Archive old reviews as needed

### Performance Audits
- Regular load testing
- Monitor and optimize slow queries
- Review and update indexes
- Cache performance analysis
- Sentiment analysis performance tuning

## Related Services

- **kiro-msa-frontend**: Web interface - [Repository](https://github.com/YonghoChoi/kiro-msa-frontend)
- **kiro-msa-product**: Product catalog - [Repository](https://github.com/YonghoChoi/kiro-msa-product)
- **kiro-msa-search**: Search functionality - [Repository](https://github.com/YonghoChoi/kiro-msa-search)

---

**Maintained by**: YonghoChoi  
**Last Updated**: December 2025  
**Version**: 1.0.0

For more information about the Kiro microservices architecture, please refer to the main project documentation.
