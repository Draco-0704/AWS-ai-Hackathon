# Requirements Document

## Introduction

Neural Archaeologist is a multi-agent AI system for code history excavation that analyzes git repositories and generates narrative reports about code evolution. The system uses 4 specialized AI agents working together to investigate repository history, detect patterns, gather external context, and synthesize findings into compelling narratives.

## Glossary

- **Neural_Archaeologist**: The complete multi-agent AI system for code history excavation
- **Scout_Agent**: AI agent responsible for gathering data from git repositories and web sources
- **Analyst_Agent**: AI agent that analyzes patterns and forms hypotheses using LLM
- **Coordinator_Agent**: AI agent that orchestrates multi-agent workflow using LangGraph
- **Narrator_Agent**: AI agent that transforms findings into narrative reports
- **Investigation**: A complete analysis session for a single repository
- **Confidence_Score**: Numerical assessment (0-100%) of analysis reliability
- **Repository_URL**: GitHub or git repository URL to be analyzed
- **Web_Search**: External context gathering from blogs, articles, and documentation
- **Round_Trip**: Complete cycle through Scout → Analyst → Coordinator decision loop
- **Excavation_Report**: Final narrative document with timeline and recommendations

## Requirements

### Requirement 1: User Authentication and Session Management

**User Story:** As a user, I want to create an account and securely access the system, so that I can manage my investigations privately.

#### Acceptance Criteria

1. WHEN a user provides valid email and password, THE Neural_Archaeologist SHALL create a new user account
2. WHEN a user attempts to register with an existing email, THE Neural_Archaeologist SHALL prevent duplicate registration and return an error
3. WHEN a user provides valid credentials, THE Neural_Archaeologist SHALL authenticate them and return a JWT token
4. WHEN a user provides invalid credentials, THE Neural_Archaeologist SHALL reject authentication and return an error
5. WHEN an authenticated user makes API requests, THE Neural_Archaeologist SHALL validate the JWT token and authorize access

### Requirement 2: Repository Investigation Management

**User Story:** As a user, I want to submit repository URLs for analysis, so that I can understand the history and evolution of codebases.

#### Acceptance Criteria

1. WHEN a user submits a valid repository URL, THE Neural_Archaeologist SHALL create a new investigation record
2. WHEN a user submits an invalid repository URL, THE Neural_Archaeologist SHALL reject the request and return an error
3. WHEN an investigation is created, THE Neural_Archaeologist SHALL queue it for background processing
4. WHEN a user requests investigation details, THE Neural_Archaeologist SHALL return the current status and findings
5. WHEN a user requests their investigation history, THE Neural_Archaeologist SHALL return a paginated list of their investigations

### Requirement 3: Multi-Agent Git Repository Analysis

**User Story:** As the system, I want to analyze git repositories using specialized agents, so that I can extract meaningful patterns from commit history.

#### Acceptance Criteria

1. WHEN the Scout_Agent receives a repository URL, THE Scout_Agent SHALL clone the repository and extract commit history
2. WHEN git analysis is complete, THE Scout_Agent SHALL detect activity patterns including spikes, sudden stops, and gradual decay
3. WHEN the Analyst_Agent receives git data, THE Analyst_Agent SHALL analyze patterns using LLM and assign a confidence score
4. WHEN confidence is below 70%, THE Coordinator_Agent SHALL request additional evidence gathering
5. WHEN the maximum round limit is reached, THE Coordinator_Agent SHALL proceed to report generation regardless of confidence

### Requirement 4: External Context Gathering

**User Story:** As the system, I want to gather external context from web sources, so that I can provide comprehensive analysis beyond git history.

#### Acceptance Criteria

1. WHEN confidence is insufficient, THE Scout_Agent SHALL search web sources for repository context
2. WHEN web search is performed, THE Scout_Agent SHALL scrape full content from relevant articles and blog posts
3. WHEN web evidence is found, THE Analyst_Agent SHALL incorporate external sources into hypothesis formation
4. WHEN web search fails, THE Scout_Agent SHALL continue with git-only analysis
5. WHEN web sources are used, THE Narrator_Agent SHALL include proper citations in the final report

### Requirement 5: LangGraph Multi-Agent Orchestration

**User Story:** As the system, I want to coordinate multiple agents dynamically, so that I can adapt the investigation process based on evidence quality.

#### Acceptance Criteria

1. WHEN an investigation starts, THE Coordinator_Agent SHALL route execution to the Scout_Agent for initial data gathering
2. WHEN Scout_Agent completes, THE Coordinator_Agent SHALL route to Analyst_Agent for pattern analysis
3. WHEN Analyst_Agent reports low confidence, THE Coordinator_Agent SHALL loop back to Scout_Agent for web search
4. WHEN confidence meets threshold or max rounds reached, THE Coordinator_Agent SHALL route to Narrator_Agent
5. WHEN Narrator_Agent completes, THE Coordinator_Agent SHALL mark the investigation as finished

### Requirement 6: Real-Time Progress Tracking

**User Story:** As a user, I want to see real-time progress of my investigation, so that I can understand what the agents are doing and track completion.

#### Acceptance Criteria

1. WHEN agents perform actions, THE Neural_Archaeologist SHALL emit progress messages with agent identification
2. WHEN progress messages are generated, THE Neural_Archaeologist SHALL store them in the database with timestamps
3. WHEN users request investigation logs, THE Neural_Archaeologist SHALL return chronological agent activity
4. WHEN investigation status changes, THE Neural_Archaeologist SHALL update the investigation record
5. WHEN the frontend polls for updates, THE Neural_Archaeologist SHALL return current logs and status

### Requirement 7: Narrative Report Generation

**User Story:** As a user, I want to receive comprehensive narrative reports, so that I can understand the story behind repository evolution.

#### Acceptance Criteria

1. WHEN the Narrator_Agent receives analysis data, THE Narrator_Agent SHALL generate a three-act narrative structure
2. WHEN generating reports, THE Narrator_Agent SHALL create interactive timelines with key events
3. WHEN web sources were used, THE Narrator_Agent SHALL include specific citations and source references
4. WHEN generating reports, THE Narrator_Agent SHALL provide salvageability assessment and migration recommendations
5. WHEN reports are complete, THE Narrator_Agent SHALL format them as structured markdown with metadata

### Requirement 8: Interactive Dashboard Interface

**User Story:** As a user, I want an interactive dashboard to monitor investigations, so that I can track progress and view results in real-time.

#### Acceptance Criteria

1. WHEN a user accesses the dashboard, THE Neural_Archaeologist SHALL display investigation status and progress metrics
2. WHEN agents are active, THE Neural_Archaeologist SHALL show real-time agent status indicators
3. WHEN confidence scores update, THE Neural_Archaeologist SHALL display animated confidence visualization
4. WHEN investigations complete, THE Neural_Archaeologist SHALL provide navigation to detailed reports
5. WHEN displaying progress, THE Neural_Archaeologist SHALL show commit counts, sources found, and rounds completed

### Requirement 9: Data Persistence and Caching

**User Story:** As the system, I want to persist investigation data and cache repository information, so that I can provide reliable storage and avoid redundant processing.

#### Acceptance Criteria

1. WHEN investigations are created, THE Neural_Archaeologist SHALL store them in PostgreSQL database
2. WHEN agent logs are generated, THE Neural_Archaeologist SHALL persist them with investigation relationships
3. WHEN repositories are analyzed, THE Neural_Archaeologist SHALL cache git data to improve performance
4. WHEN users delete investigations, THE Neural_Archaeologist SHALL cascade delete all related logs and data
5. WHEN database operations fail, THE Neural_Archaeologist SHALL handle errors gracefully and maintain data integrity

### Requirement 10: API Integration and External Services

**User Story:** As the system, I want to integrate with external APIs, so that I can leverage LLM capabilities and web search functionality.

#### Acceptance Criteria

1. WHEN analysis is required, THE Neural_Archaeologist SHALL integrate with Groq API for LLM processing
2. WHEN web search is needed, THE Neural_Archaeologist SHALL integrate with SerpAPI for search results
3. WHEN API calls fail, THE Neural_Archaeologist SHALL implement retry logic and graceful degradation
4. WHEN API rate limits are hit, THE Neural_Archaeologist SHALL handle throttling appropriately
5. WHEN external services are unavailable, THE Neural_Archaeologist SHALL continue with available functionality