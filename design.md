# Design Document

## Overview

Neural Archaeologist is a sophisticated multi-agent AI system designed for code history excavation and narrative generation. The system employs a microservices architecture with a FastAPI backend orchestrating four specialized AI agents using LangGraph, and a React frontend providing real-time visualization of the investigation process.

The core innovation lies in the dynamic, confidence-driven multi-agent workflow where agents collaborate iteratively until sufficient evidence is gathered to generate comprehensive repository analysis reports.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Dashboard]
        WS[WebSocket Client]
    end
    
    subgraph "API Layer"
        API[FastAPI Server]
        AUTH[JWT Authentication]
        ROUTES[REST Endpoints]
    end
    
    subgraph "Multi-Agent System"
        COORD[Coordinator Agent]
        SCOUT[Scout Agent]
        ANALYST[Analyst Agent]
        NARRATOR[Narrator Agent]
        LG[LangGraph Orchestrator]
    end
    
    subgraph "External Services"
        GROQ[Groq LLM API]
        SERP[SerpAPI Web Search]
        GIT[Git Repositories]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL)]
        CACHE[Repository Cache]
    end
    
    UI --> API
    WS --> API
    API --> AUTH
    API --> ROUTES
    ROUTES --> COORD
    COORD --> LG
    LG --> SCOUT
    LG --> ANALYST
    LG --> NARRATOR
    SCOUT --> GIT
    SCOUT --> SERP
    ANALYST --> GROQ
    NARRATOR --> GROQ
    API --> DB
    SCOUT --> CACHE
```

### Multi-Agent Workflow

```mermaid
stateDiagram-v2
    [*] --> Scout_Git : Investigation Start
    Scout_Git --> Analyst_Initial : Git Data Collected
    Analyst_Initial --> Confidence_Check : Analysis Complete
    
    Confidence_Check --> Scout_Web : Confidence < 70%
    Confidence_Check --> Narrator : Confidence ≥ 70%
    
    Scout_Web --> Analyst_Enhanced : Web Data Collected
    Analyst_Enhanced --> Final_Check : Re-analysis Complete
    
    Final_Check --> Narrator : Confidence ≥ 70% OR Max Rounds
    Final_Check --> Scout_Web : Confidence < 70% AND Rounds < 3
    
    Narrator --> [*] : Report Generated
```

## Components and Interfaces

### 1. FastAPI Backend Server

**Purpose**: Central API server handling authentication, request routing, and WebSocket communication.

**Key Components**:
- **Authentication Middleware**: JWT token validation and user session management
- **REST API Routes**: CRUD operations for investigations and user management
- **WebSocket Handler**: Real-time progress updates to frontend clients
- **Background Task Manager**: Asynchronous investigation processing

**Interfaces**:
```python
# Authentication
POST /api/auth/register
POST /api/auth/login

# Investigations
POST /api/investigations/
GET /api/investigations/{id}
GET /api/investigations/
DELETE /api/investigations/{id}
GET /api/investigations/{id}/logs

# WebSocket
/socket.io - Real-time agent progress updates
```

### 2. Coordinator Agent

**Purpose**: Orchestrates the multi-agent workflow using LangGraph state management.

**Key Responsibilities**:
- Route execution between agents based on confidence scores
- Manage investigation state and round counting
- Implement decision logic for evidence gathering loops
- Handle error conditions and timeout scenarios

**State Management**:
```python
class InvestigationState(TypedDict):
    repo_url: str
    scout_data: dict
    analysis: dict
    report: dict
    confidence: int
    needs_web_search: bool
    web_search_done: bool
    current_round: int
    max_rounds: int
```

### 3. Scout Agent

**Purpose**: Information gathering from git repositories and external web sources.

**Git Analysis Capabilities**:
- Repository cloning and commit history extraction
- Contributor analysis and activity pattern detection
- Timeline construction with key events identification
- Pattern detection: activity spikes, sudden stops, gradual decay

**Web Search Capabilities**:
- SerpAPI integration for contextual search
- Content scraping from relevant articles and blog posts
- Source validation and relevance scoring
- Citation preparation for narrative generation

### 4. Analyst Agent

**Purpose**: Pattern analysis and hypothesis formation using Groq LLM integration.

**Analysis Process**:
- Commit pattern interpretation using advanced prompting
- Confidence score calculation based on evidence strength
- Hypothesis formation with supporting reasoning
- Evidence quality assessment and gap identification

**LLM Integration**:
- Groq Llama 3.3 70B model for analysis
- Structured JSON response parsing
- Temperature optimization for consistent analysis
- Error handling and fallback responses

### 5. Narrator Agent

**Purpose**: Narrative synthesis and report generation with citation management.

**Report Generation**:
- Three-act narrative structure (Birth → Growth → Decline)
- Interactive timeline creation with key events
- Contributor profile generation
- Salvageability assessment and recommendations

**Citation Management**:
- Automatic source attribution when web evidence exists
- Proper academic-style citation formatting
- Content compliance with licensing restrictions
- Distinction between git-only and web-enhanced reports

### 6. React Frontend Dashboard

**Purpose**: Real-time investigation monitoring and report visualization.

**Key Features**:
- Live agent status indicators with animated transitions
- Confidence score visualization with progress animations
- Real-time log feed with agent-specific styling
- Interactive timeline and report navigation

**State Management**:
- Zustand for lightweight global state
- WebSocket integration for real-time updates
- Polling fallback for reliable data synchronization
- Optimistic UI updates with backend reconciliation

## Data Models

### User Model
```python
class User:
    id: UUID (Primary Key)
    email: str (Unique, Indexed)
    password_hash: str
    created_at: datetime
    investigations: List[Investigation] (Relationship)
```

### Investigation Model
```python
class Investigation:
    id: UUID (Primary Key)
    user_id: UUID (Foreign Key)
    repo_url: str
    status: str  # pending, processing, completed, failed
    findings: dict (JSONB)  # Scout and Analyst data
    report: str  # Final narrative markdown
    confidence: float
    created_at: datetime
    completed_at: datetime (Optional)
    agent_logs: List[AgentLog] (Relationship)
```

### Agent Log Model
```python
class AgentLog:
    id: int (Primary Key)
    investigation_id: UUID (Foreign Key)
    agent_name: str  # scout, analyst, narrator, coordinator
    message: str
    data: dict (JSONB)  # Additional context
    timestamp: datetime
```

### Repository Cache Model
```python
class RepoCache:
    repo_url: str (Primary Key)
    git_data: dict (JSONB)  # Cached commit analysis
    last_updated: datetime
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

### Property Reflection

After analyzing all acceptance criteria, I identified several redundant properties that can be combined:
- Authentication properties (1.1, 1.3, 1.5) → Combined into authentication round-trip property
- Investigation CRUD properties (2.1, 2.4, 2.5) → Combined into data persistence properties
- Agent routing properties (5.1, 5.2, 5.4, 5.5) → Combined into workflow orchestration properties
- Progress tracking properties (6.1, 6.2, 6.3) → Combined into comprehensive logging property
- Citation properties (4.5, 7.3) → Redundant, testing same behavior
- Database persistence properties (9.1, 9.2) → Combined into comprehensive persistence property

### Correctness Properties

**Property 1: Authentication Round-Trip Integrity**
*For any* valid user credentials, registering then authenticating should return a valid JWT token that authorizes API access
**Validates: Requirements 1.1, 1.3, 1.5**

**Property 2: Duplicate Registration Prevention**
*For any* existing user email, attempting to register again should be rejected with an error
**Validates: Requirements 1.2**

**Property 3: Invalid Authentication Rejection**
*For any* invalid credentials, authentication attempts should be rejected with appropriate errors
**Validates: Requirements 1.4**

**Property 4: Investigation Lifecycle Management**
*For any* valid repository URL, creating an investigation should result in a retrievable record that can be queried and deleted
**Validates: Requirements 2.1, 2.4, 2.5**

**Property 5: Invalid Repository URL Rejection**
*For any* invalid repository URL, investigation creation should be rejected with an error
**Validates: Requirements 2.2**

**Property 6: Background Processing Queue**
*For any* created investigation, it should be automatically queued for background processing
**Validates: Requirements 2.3**

**Property 7: Git Analysis Completeness**
*For any* accessible repository, Scout_Agent should successfully extract commit history and detect activity patterns
**Validates: Requirements 3.1, 3.2**

**Property 8: Confidence-Driven Analysis**
*For any* git data, Analyst_Agent should assign a confidence score and trigger additional evidence gathering when confidence is below 70%
**Validates: Requirements 3.3, 3.4**

**Property 9: Investigation Termination**
*For any* investigation reaching maximum rounds, Coordinator_Agent should proceed to report generation regardless of confidence level
**Validates: Requirements 3.5**

**Property 10: Web Search Integration**
*For any* insufficient confidence scenario, Scout_Agent should perform web search and scrape relevant content
**Validates: Requirements 4.1, 4.2**

**Property 11: Evidence Integration**
*For any* web evidence found, Analyst_Agent should incorporate it into hypothesis formation
**Validates: Requirements 4.3**

**Property 12: Graceful Web Search Degradation**
*For any* web search failure, Scout_Agent should continue with git-only analysis
**Validates: Requirements 4.4**

**Property 13: Multi-Agent Workflow Orchestration**
*For any* investigation, Coordinator_Agent should route execution through Scout → Analyst → (optional loop) → Narrator sequence
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

**Property 14: Comprehensive Progress Logging**
*For any* agent action, progress messages should be emitted, persisted with timestamps, and retrievable in chronological order
**Validates: Requirements 6.1, 6.2, 6.3**

**Property 15: Investigation Status Tracking**
*For any* investigation status change, the investigation record should be updated and reflected in polling responses
**Validates: Requirements 6.4, 6.5**

**Property 16: Narrative Structure Generation**
*For any* analysis data, Narrator_Agent should generate a three-act narrative with interactive timeline
**Validates: Requirements 7.1, 7.2**

**Property 17: Citation Management**
*For any* web sources used, Narrator_Agent should include specific citations and source references in the final report
**Validates: Requirements 4.5, 7.3**

**Property 18: Report Completeness**
*For any* generated report, it should include salvageability assessment, migration recommendations, and structured markdown formatting with metadata
**Validates: Requirements 7.4, 7.5**

**Property 19: Database Persistence Integrity**
*For any* investigation and related logs, data should be persisted with proper relationships and cascade deletion behavior
**Validates: Requirements 9.1, 9.2, 9.4**

**Property 20: Repository Caching**
*For any* analyzed repository, git data should be cached to improve subsequent analysis performance
**Validates: Requirements 9.3**

**Property 21: Database Error Handling**
*For any* database operation failure, the system should handle errors gracefully while maintaining data integrity
**Validates: Requirements 9.5**

**Property 22: External API Integration**
*For any* analysis or web search requirement, the system should correctly integrate with Groq and SerpAPI respectively
**Validates: Requirements 10.1, 10.2**

**Property 23: API Failure Resilience**
*For any* external API failure or rate limiting, the system should implement retry logic and graceful degradation
**Validates: Requirements 10.3, 10.4, 10.5**

## Error Handling

### Agent-Level Error Handling

**Scout Agent Errors**:
- Repository access failures: Graceful degradation with error reporting
- Git clone timeouts: Configurable timeout with retry logic
- Web search API failures: Continue with git-only analysis
- Content scraping errors: Skip failed sources, continue with available data

**Analyst Agent Errors**:
- LLM API failures: Retry with exponential backoff, fallback to default analysis
- JSON parsing errors: Return structured error response with default confidence
- Timeout handling: Configurable analysis timeout with partial results

**Narrator Agent Errors**:
- Report generation failures: Return error report with available data
- Citation formatting errors: Include raw source data as fallback
- Timeline generation errors: Provide basic timeline from git data

**Coordinator Agent Errors**:
- State management errors: Reset to known good state with error logging
- Routing failures: Implement circuit breaker pattern
- Infinite loop prevention: Hard limits on round counts and execution time

### System-Level Error Handling

**Database Errors**:
- Connection failures: Connection pooling with automatic retry
- Transaction failures: Rollback with detailed error logging
- Constraint violations: Graceful error responses with user-friendly messages

**External API Errors**:
- Rate limiting: Exponential backoff with jitter
- Service unavailability: Circuit breaker with fallback functionality
- Authentication failures: Token refresh with error escalation

**WebSocket Errors**:
- Connection drops: Automatic reconnection with exponential backoff
- Message delivery failures: Fallback to polling mechanism
- Client disconnection: Graceful cleanup of resources

## Testing Strategy

### Dual Testing Approach

The Neural Archaeologist system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of agent behavior with known inputs
- Integration points between components
- Edge cases and error conditions
- Database schema validation
- API endpoint functionality

**Property Tests** focus on:
- Universal properties that hold for all inputs
- Multi-agent workflow correctness
- Data integrity across system boundaries
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Testing Framework**: Use Hypothesis for Python backend property tests
- Minimum 100 iterations per property test
- Each property test references its design document property
- Tag format: **Feature: neural-archaeologist, Property {number}: {property_text}**

**Test Data Generation**:
- Repository URLs: Generate valid/invalid GitHub URLs
- User credentials: Generate valid email/password combinations
- Git data: Mock repository structures with various patterns
- Investigation states: Generate all possible workflow states

**Integration Testing**:
- End-to-end workflow testing with real repositories
- WebSocket communication testing
- Database transaction testing
- External API integration testing

### Testing Environments

**Unit Test Environment**:
- In-memory SQLite database
- Mocked external APIs (Groq, SerpAPI)
- Isolated agent testing with dependency injection

**Integration Test Environment**:
- PostgreSQL test database
- Sandboxed external API calls
- Full multi-agent workflow testing

**Property Test Environment**:
- Configurable test database
- Controlled external API responses
- Comprehensive input space exploration