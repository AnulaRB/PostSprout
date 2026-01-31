# PostSprout - System Design Specification

## 1. System Architecture

### 1.1 Architecture Overview

PostSprout follows a modern web application architecture with clear separation of concerns across multiple layers:

- **Client Layer**: Next.js-based frontend application
- **Backend Layer**: Supabase services providing authentication, database, and serverless functions
- **AI Service Layer**: External AI APIs for content generation
- **Integration Layer**: Social media platform API connectors

### 1.2 Architecture Layers

#### Client Layer (Frontend)
- **Technology**: Next.js 14 with TypeScript
- **Styling**: Tailwind CSS
- **Components**:
  - Authentication component for user login/registration
  - Account management component for social media connections
  - Post creation component for content input and generation
  - Dashboard component for analytics and post management

#### Backend Layer
- **Platform**: Supabase Cloud Services
- **Services**:
  - Authentication service with OAuth integration
  - Edge Functions for background job processing
  - Real-time subscriptions for live updates
  - File storage for AI-generated images
  - PostgreSQL database for data persistence

#### AI Service Layer
- **AI Client**: Integration with Gemini/Claude APIs
- **Prompt Engine**: Refined, platform-specific prompt generation
- **Content Generation**: Text and image generation pipeline

#### Integration Layer
- **Social Media Connectors**:
  - Facebook API integration
  - Instagram API integration
  - LinkedIn API integration
  - Twitter/X API integration
- **Authentication**: OAuth 2.0 for secure platform access

## 2. Module-wise Design

### 2.1 Authentication Module
- **Purpose**: Handle user registration, login, and session management
- **Components**:
  - OAuth provider integration
  - Session management
  - User profile management
- **Dependencies**: Supabase Auth, Social Media OAuth providers

### 2.2 Social Media Integration Module
- **Purpose**: Manage connections to social media platforms
- **Components**:
  - Platform-specific API clients
  - OAuth token management
  - Account verification and status monitoring
- **Dependencies**: Platform APIs, OAuth libraries

### 2.3 Content Generation Module
- **Purpose**: Generate platform-optimized content using AI
- **Components**:
  - AI client interface
  - Prompt engineering engine
  - Content optimization algorithms
  - Image generation pipeline
- **Dependencies**: Gemini/Claude APIs, image processing libraries

### 2.4 Publishing Module
- **Purpose**: Handle content posting and scheduling
- **Components**:
  - Multi-platform posting engine
  - Scheduling service
  - Status tracking system
  - Error handling and retry mechanisms
- **Dependencies**: Social Media APIs, Supabase Edge Functions

### 2.5 Analytics Module
- **Purpose**: Track and display post performance
- **Components**:
  - Performance data collection
  - Dashboard visualization
  - Historical data management
- **Dependencies**: Social Media Analytics APIs, Database

## 3. Data Flow

### 3.1 Content Creation and Publishing Flow

1. **User Input**: User enters post content through the web interface
2. **Platform Selection**: User selects target social media platforms
3. **Content Generation**: Backend triggers AI content generation process
4. **AI Processing**: AI generates platform-specific text and images
5. **Content Storage**: Generated content is stored in PostgreSQL database
6. **Publishing**: Content is published to selected platforms via APIs
7. **Status Updates**: Real-time status and logs are updated and displayed
8. **Analytics**: Post performance data is collected and stored

### 3.2 User Authentication Flow

1. **Registration/Login**: User initiates authentication process
2. **OAuth Redirect**: System redirects to OAuth provider
3. **Authorization**: User grants permissions to PostSprout
4. **Token Exchange**: OAuth tokens are exchanged and stored securely
5. **Session Creation**: User session is established
6. **Account Verification**: Social media account connectivity is verified

## 4. Database Schema

### 4.1 Core Tables

#### users
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    profile_data JSONB
);
```

#### social_accounts
```sql
CREATE TABLE social_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    platform VARCHAR(50) NOT NULL,
    account_id VARCHAR(255) NOT NULL,
    account_name VARCHAR(255),
    access_token TEXT NOT NULL,
    refresh_token TEXT,
    token_expires_at TIMESTAMP WITH TIME ZONE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(user_id, platform, account_id)
);
```

#### posts
```sql
CREATE TABLE posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    original_content TEXT NOT NULL,
    generated_content JSONB NOT NULL,
    selected_platforms TEXT[] NOT NULL,
    status VARCHAR(50) DEFAULT 'draft',
    scheduled_at TIMESTAMP WITH TIME ZONE,
    published_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### activity_logs
```sql
CREATE TABLE activity_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    post_id UUID REFERENCES posts(id) ON DELETE CASCADE,
    platform VARCHAR(50) NOT NULL,
    action VARCHAR(100) NOT NULL,
    status VARCHAR(50) NOT NULL,
    error_message TEXT,
    platform_post_id VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 4.2 Indexes and Constraints

- Primary keys on all tables using UUID
- Foreign key constraints for data integrity
- Unique constraints on user email and social account combinations
- Indexes on frequently queried columns (user_id, platform, status)

## 5. Technology Stack

### 5.1 Frontend Technologies
- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React hooks and context
- **HTTP Client**: Built-in fetch API

### 5.2 Backend Technologies
- **Platform**: Supabase Cloud
- **Database**: PostgreSQL
- **Authentication**: Supabase Auth with OAuth
- **Serverless Functions**: Supabase Edge Functions
- **File Storage**: Supabase Storage
- **Real-time**: Supabase Realtime subscriptions

### 5.3 AI and Integration Technologies
- **AI APIs**: Gemini/Claude for content generation
- **Social Media APIs**: 
  - Facebook Graph API
  - Instagram Basic Display API
  - LinkedIn API
  - Twitter API v2
- **Authentication**: OAuth 2.0

### 5.4 Hosting and Deployment
- **Frontend Hosting**: Vercel
- **Backend Services**: Supabase Cloud
- **CDN**: Vercel Edge Network
- **SSL**: Automatic HTTPS

## 6. Security Considerations

### 6.1 Authentication Security
- OAuth 2.0 implementation for secure social media access
- JWT tokens for session management
- Secure token storage and refresh mechanisms

### 6.2 Data Security
- Encrypted storage of sensitive tokens
- HTTPS enforcement for all communications
- Input validation and sanitization
- SQL injection prevention through parameterized queries

### 6.3 API Security
- Rate limiting implementation
- API key management
- Secure environment variable handling

## 7. Future Scalability

### 7.1 Horizontal Scaling
- Supabase provides automatic scaling for database and authentication
- Vercel enables automatic frontend scaling
- Edge Functions scale based on demand

### 7.2 Performance Optimization
- Database query optimization with proper indexing
- Caching strategies for frequently accessed data
- CDN utilization for static assets
- Lazy loading for frontend components

### 7.3 Feature Extensibility
- Modular architecture allows easy addition of new social media platforms
- Plugin-based system for additional AI providers
- Configurable content generation templates
- API-first design for future mobile applications

### 7.4 Monitoring and Maintenance
- Application performance monitoring
- Error tracking and logging
- Database performance monitoring
- API usage and rate limit monitoring

## 8. Deployment Architecture

### 8.1 Production Environment
- **Frontend**: Deployed on Vercel with automatic deployments from Git
- **Backend**: Supabase Cloud with managed PostgreSQL
- **Environment Variables**: Secure storage of API keys and configuration
- **Domain Management**: Custom domain with SSL certificates

### 8.2 Development Workflow
- **Version Control**: Git-based workflow
- **CI/CD**: Automated testing and deployment pipeline
- **Environment Separation**: Development, staging, and production environments
- **Database Migrations**: Version-controlled schema changes