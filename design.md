# Design Document: VidhikAI Legal Document Analysis Platform

## Overview

VidhikAI is a privacy-centric web application that transforms complex legal documents into clear, actionable insights for non-legal professionals. The system leverages AWS Bedrock's Claude 3.5 Sonnet model for intelligent document processing, providing structured analysis, conversational chat capabilities, and document comparison features through a modern Next.js interface.

The architecture follows a serverless-first approach using AWS services for scalability, security, and cost-effectiveness. The system processes documents through a multi-stage pipeline: upload and OCR, AI analysis, structured report generation, and interactive chat capabilities, all while maintaining strict privacy and security standards.

## Architecture

### Process Flow Diagram

```mermaid
flowchart TD
    A[User Visits VidhikAI] --> B{Authenticated?}
    B -->|No| C[Login/Register]
    B -->|Yes| D[Dashboard]
    C --> D
    
    D --> E[Upload Document]
    E --> F{Document Type?}
    F -->|Text/PDF| G[Extract Text]
    F -->|Scanned Image| H[OCR Processing]
    
    G --> I[Document Analysis]
    H --> J{OCR Review?}
    J -->|Yes| K[User Reviews/Edits Text]
    J -->|No| I
    K --> I
    
    I --> L[AI Analysis via Bedrock]
    L --> M[Generate Structured Report]
    M --> N[Display Multi-Tab Results]
    
    N --> O{User Action?}
    O -->|View Analysis| P[Browse Report Tabs]
    O -->|Chat| Q[Document Q&A]
    O -->|Compare| R[Upload Second Document]
    O -->|Export| S[Generate Downloads]
    O -->|Organize| T[Manage Document Library]
    
    P --> U[Adjust Risk Levels]
    U --> V[Add Annotations]
    V --> W[Save Changes]
    
    Q --> X[Ask Questions]
    X --> Y[AI Grounded Responses]
    Y --> Z[Highlight Document Sections]
    Z --> X
    
    R --> AA[Document Comparison Analysis]
    AA --> BB[Show Changes & Impact]
    BB --> CC[Export Comparison Report]
    
    S --> DD[PDF Reports]
    S --> EE[Calendar Files]
    S --> FF[JSON Export]
    
    T --> GG[Search Documents]
    T --> HH[Create Folders]
    T --> II[Share Secure Links]
    
    W --> JJ[Auto-Save Progress]
    Y --> JJ
    BB --> JJ
    DD --> JJ
    EE --> JJ
    FF --> JJ
    GG --> JJ
    HH --> JJ
    II --> JJ
    
    JJ --> KK[Session Persistence]
    KK --> LL[Data Encryption & Storage]
    LL --> MM[Privacy Compliance]
```

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Next.js 15 Frontend]
        PWA[Progressive Web App]
    end
    
    subgraph "API Gateway Layer"
        AG[AWS API Gateway]
        ALB[Application Load Balancer]
    end
    
    subgraph "Application Layer"
        AR[AWS App Runner]
        LF[Lambda Functions]
    end
    
    subgraph "AI/ML Layer"
        BR[AWS Bedrock]
        CL[Claude 3.5 Sonnet]
        TR[Amazon Textract]
    end
    
    subgraph "Storage Layer"
        S3[Amazon S3]
        DB[DynamoDB]
        ES[ElastiCache]
    end
    
    subgraph "Security Layer"
        COG[Amazon Cognito]
        WAF[AWS WAF]
        KMS[AWS KMS]
    end
    
    UI --> AG
    AG --> AR
    AR --> BR
    AR --> S3
    AR --> DB
    AR --> COG
    BR --> CL
    AR --> TR
    AR --> ES
```

### Component Architecture

The system is organized into distinct layers with clear separation of concerns:

**Presentation Layer**: Next.js 15 application with TypeScript, providing responsive UI components, real-time updates, and progressive web app capabilities.

**API Layer**: AWS App Runner hosting the backend API with automatic scaling, health monitoring, and container-based deployment.

**Business Logic Layer**: Core services handling document processing, analysis orchestration, user session management, and data transformation.

**AI/ML Layer**: AWS Bedrock integration with Claude 3.5 Sonnet for document analysis, Amazon Textract for OCR processing, and custom prompt engineering for legal document understanding.

**Data Layer**: DynamoDB for session and metadata storage, S3 for document storage with lifecycle policies, and ElastiCache for performance optimization.

**Security Layer**: Amazon Cognito for authentication, AWS KMS for encryption key management, and AWS WAF for application protection.

## Components and Interfaces

### Frontend Components

**DocumentUploadComponent**
- Handles file uploads, text paste, and drag-drop functionality
- Integrates with Amazon Textract for OCR processing
- Provides upload progress tracking and error handling
- Supports multiple file formats: PDF, DOC, DOCX, TXT, images

**AnalysisReportComponent**
- Renders structured analysis results in tabbed interface
- Supports markdown rendering for formatted content
- Provides export functionality for PDF and calendar files
- Implements responsive design for mobile and desktop

**ChatInterfaceComponent**
- Real-time conversational interface with document context
- Voice input integration using Web Speech API
- Suggested questions based on document type and content
- Message history with pagination and search

**DocumentComparisonComponent**
- Side-by-side document comparison visualization
- Change highlighting with impact categorization
- Interactive diff viewer with expandable sections
- Export capabilities for comparison reports

### Backend Services

**DocumentProcessingService**
```typescript
interface DocumentProcessingService {
  uploadDocument(file: File, userId: string): Promise<DocumentMetadata>
  extractText(documentId: string): Promise<ExtractedText>
  analyzeDocument(documentId: string): Promise<AnalysisResult>
  generateReport(analysisId: string): Promise<StructuredReport>
}
```

**AIAnalysisService**
```typescript
interface AIAnalysisService {
  analyzeDocumentStructure(text: string): Promise<DocumentStructure>
  extractRisks(text: string): Promise<RiskAnalysis[]>
  identifyObligations(text: string): Promise<Obligation[]>
  generateSummary(text: string): Promise<DocumentSummary>
  answerQuestion(question: string, context: string): Promise<ChatResponse>
}
```

**UserSessionService**
```typescript
interface UserSessionService {
  createSession(userId: string, documentId: string): Promise<Session>
  updateSession(sessionId: string, data: SessionData): Promise<void>
  getSessionHistory(userId: string): Promise<Session[]>
  deleteSession(sessionId: string): Promise<void>
}
```

**ComparisonService**
```typescript
interface ComparisonService {
  compareDocuments(doc1Id: string, doc2Id: string): Promise<ComparisonResult>
  identifyChanges(original: string, modified: string): Promise<Change[]>
  categorizeImpact(changes: Change[]): Promise<ImpactAnalysis>
}
```

### External Service Integrations

**AWS Bedrock Integration**
- Claude 3.5 Sonnet model for document analysis and chat
- Structured prompting for consistent output formatting
- Token management and cost optimization
- Error handling and retry mechanisms

**Amazon Textract Integration**
- OCR processing for scanned documents and images
- Table and form detection capabilities
- Confidence scoring for extracted text
- Multi-language text extraction support

**Amazon Cognito Integration**
- User registration and authentication
- Social login providers (Google, Microsoft)
- JWT token management and refresh
- Multi-factor authentication support

## Data Models

### Core Data Structures

**User Model**
```typescript
interface User {
  userId: string
  email: string
  profile: UserProfile
  preferences: UserPreferences
  createdAt: Date
  lastLoginAt: Date
  subscriptionTier: 'free' | 'premium' | 'enterprise'
}

interface UserProfile {
  firstName: string
  lastName: string
  organization?: string
  language: string
  timezone: string
}

interface UserPreferences {
  emailNotifications: boolean
  dataRetentionDays: number
  exportFormat: 'pdf' | 'json' | 'both'
  riskThreshold: 'low' | 'medium' | 'high'
}
```

**Document Model**
```typescript
interface Document {
  documentId: string
  userId: string
  fileName: string
  fileSize: number
  mimeType: string
  uploadedAt: Date
  s3Key: string
  extractedText?: string
  ocrConfidence?: number
  documentType: DocumentType
  language: string
  status: 'uploaded' | 'processing' | 'analyzed' | 'error'
}

type DocumentType = 'rental_agreement' | 'employment_contract' | 
                   'service_terms' | 'loan_document' | 'other'
```

**Analysis Model**
```typescript
interface AnalysisResult {
  analysisId: string
  documentId: string
  userId: string
  createdAt: Date
  summary: DocumentSummary
  risks: RiskAnalysis[]
  obligations: Obligation[]
  jargonTerms: JargonTerm[]
  metadata: AnalysisMetadata
}

interface DocumentSummary {
  title: string
  purpose: string
  keyPoints: string[]
  parties: Party[]
  effectiveDate?: Date
  expirationDate?: Date
}

interface RiskAnalysis {
  riskId: string
  category: 'financial' | 'legal' | 'operational' | 'compliance'
  level: 'high' | 'medium' | 'low'
  description: string
  impact: string
  mitigation?: string
  documentSection: string
  userAdjusted: boolean
}

interface Obligation {
  obligationId: string
  description: string
  responsibleParty: string
  dueDate?: Date
  recurring: boolean
  priority: 'high' | 'medium' | 'low'
  status: 'pending' | 'completed' | 'overdue'
  documentSection: string
}

interface JargonTerm {
  term: string
  definition: string
  context: string
  documentSection: string
}
```

**Session Model**
```typescript
interface Session {
  sessionId: string
  userId: string
  documentId: string
  analysisId?: string
  createdAt: Date
  lastAccessedAt: Date
  chatHistory: ChatMessage[]
  userAnnotations: Annotation[]
  exportHistory: ExportRecord[]
}

interface ChatMessage {
  messageId: string
  role: 'user' | 'assistant'
  content: string
  timestamp: Date
  documentReferences?: DocumentReference[]
  voiceInput?: boolean
}

interface Annotation {
  annotationId: string
  type: 'risk_adjustment' | 'note' | 'highlight'
  content: string
  documentSection: string
  createdAt: Date
}
```

**Comparison Model**
```typescript
interface ComparisonResult {
  comparisonId: string
  userId: string
  originalDocumentId: string
  modifiedDocumentId: string
  createdAt: Date
  changes: Change[]
  impactAnalysis: ImpactAnalysis
  summary: ComparisonSummary
}

interface Change {
  changeId: string
  type: 'added' | 'modified' | 'deleted'
  section: string
  originalText?: string
  modifiedText?: string
  impact: 'high' | 'medium' | 'low'
  explanation: string
}

interface ImpactAnalysis {
  overallImpact: 'high' | 'medium' | 'low'
  riskChanges: RiskChange[]
  obligationChanges: ObligationChange[]
  recommendations: string[]
}
```

### Database Schema Design

**DynamoDB Table Structure**

Primary table: `vidhik-ai-main`
- Partition Key: `PK` (string) - Entity type and ID
- Sort Key: `SK` (string) - Sub-entity type and ID
- GSI1: `GSI1PK` / `GSI1SK` - User-based queries
- GSI2: `GSI2PK` / `GSI2SK` - Time-based queries

**Access Patterns**:
1. Get user profile: `PK=USER#{userId}`, `SK=PROFILE`
2. Get user documents: `GSI1PK=USER#{userId}`, `SK` begins with `DOC#`
3. Get document analysis: `PK=DOC#{documentId}`, `SK=ANALYSIS#{analysisId}`
4. Get session data: `PK=SESSION#{sessionId}`, `SK=DATA`
5. Get chat history: `PK=SESSION#{sessionId}`, `SK` begins with `CHAT#`

**S3 Bucket Structure**
```
vidhik-ai-documents/
├── users/{userId}/
│   ├── documents/{documentId}/
│   │   ├── original.{ext}
│   │   ├── extracted-text.txt
│   │   └── analysis-{analysisId}.json
│   └── exports/{exportId}/
│       ├── report.pdf
│       └── obligations.ics
└── temp/{uploadId}/
    └── processing.{ext}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Input Validation Consistency
*For any* file upload or text input, the system should accept inputs within specified limits (files ≤10MB, text ≤50,000 characters) and reject inputs exceeding these limits with appropriate error messages.
**Validates: Requirements 1.1, 1.2**

### Property 2: Document Analysis Completeness
*For any* successfully uploaded document, the analysis result should contain all required components: summary with key purposes, risk categorization with explanations, obligation extraction with dates and parties, and jargon term definitions.
**Validates: Requirements 2.2, 2.3, 2.4, 2.5**

### Property 3: Markdown Formatting Consistency
*For any* analysis output, the generated content should be valid markdown that renders consistently across all report tabs and export formats.
**Validates: Requirements 2.6, 3.4**

### Property 4: Document-Grounded Responses
*For any* AI-generated response (analysis or chat), the content should reference only information present in the uploaded document and not incorporate external knowledge that could contradict document-specific terms.
**Validates: Requirements 2.7, 4.2**

### Property 5: User State Persistence
*For any* user interaction that modifies data (risk adjustments, annotations, chat messages), the changes should be preserved when switching between tabs, refreshing the page, or resuming sessions after re-authentication.
**Validates: Requirements 3.2, 3.5, 6.5**

### Property 6: Export Functionality Completeness
*For any* analysis result, all export formats (PDF reports, .ics calendar files, JSON data) should contain complete information from the analysis while maintaining proper formatting and including all user modifications.
**Validates: Requirements 3.3, 3.6, 9.1, 9.2, 9.5**

### Property 7: Chat Response Appropriateness
*For any* user question in the chat interface, if the question cannot be answered from document content, the system should explicitly state this limitation rather than providing potentially inaccurate information.
**Validates: Requirements 4.3**

### Property 8: Suggested Questions Relevance
*For any* document analysis, the chat interface should provide 3-5 suggested questions that are relevant to the document type and content.
**Validates: Requirements 4.5**

### Property 9: Chat History Management
*For any* chat session exceeding 50 messages, the system should maintain conversation context while properly archiving older messages without losing important information.
**Validates: Requirements 4.6**

### Property 10: Document Reference Highlighting
*For any* chat response that references specific document sections, the system should provide proper section references and highlighting to help users locate the referenced content.
**Validates: Requirements 4.7**

### Property 11: Document Comparison Completeness
*For any* two documents submitted for comparison, the system should identify all types of changes (added, modified, deleted clauses) and categorize each change by impact level with clear explanations.
**Validates: Requirements 5.1, 5.2, 5.4**

### Property 12: Authentication Security
*For any* user registration or login attempt, the system should enforce proper security measures including password complexity requirements and secure session management.
**Validates: Requirements 6.6**

### Property 13: Session Restoration Consistency
*For any* user login, the system should restore all previous document analysis sessions with complete data integrity including chat history, annotations, and analysis results.
**Validates: Requirements 6.3**

### Property 14: Auto-Save Reliability
*For any* active user session, analysis progress should be automatically saved at regular intervals (every 30 seconds) to prevent data loss.
**Validates: Requirements 6.4**

### Property 15: Data Encryption Compliance
*For any* document or user data stored in the system, the content should be encrypted at rest using AES-256 encryption to ensure privacy and security.
**Validates: Requirements 7.1**

### Property 16: PII Masking Effectiveness
*For any* document processing or logging operation, personally identifiable information should be detected and properly masked in logs and metadata while preserving document analysis functionality.
**Validates: Requirements 7.3**

### Property 17: Data Retention Policy Enforcement
*For any* document stored in the system, automatic deletion should occur after 90 days of inactivity unless the user explicitly opts for longer retention.
**Validates: Requirements 7.4**

### Property 18: Document Deduplication Integrity
*For any* duplicate document upload, the system should deduplicate storage while maintaining separate user analysis sessions and ensuring no data loss or cross-contamination.
**Validates: Requirements 7.6**

### Property 19: Geographic Data Compliance
*For any* user data storage operation, the data should be stored in the user-specified geographic region to comply with data residency requirements.
**Validates: Requirements 7.7**

### Property 20: Document History Search Functionality
*For any* user's document collection, the search functionality should work across all documents and analyses, returning relevant results based on document titles, content, and analysis data.
**Validates: Requirements 8.1, 8.4**

### Property 21: Document Organization Flexibility
*For any* user document, the system should allow organization into custom folders or categories while maintaining proper access controls and data integrity.
**Validates: Requirements 8.3**

### Property 22: Complete Data Deletion
*For any* user-initiated document deletion, all associated data (original document, analysis results, chat history, annotations) should be completely removed within 24 hours.
**Validates: Requirements 8.5**

### Property 23: Secure Sharing Functionality
*For any* analysis result shared via secure link, the link should work correctly for authorized access and automatically expire after 7 days for security.
**Validates: Requirements 8.6**

### Property 24: API Authentication and Rate Limiting
*For any* API request, proper authentication should be enforced and rate limiting (100 requests per hour per user) should be applied consistently.
**Validates: Requirements 9.3, 9.6**

### Property 25: Bulk Export Integrity
*For any* bulk export operation, multiple document analyses should be properly packaged in ZIP format with all data integrity maintained and proper file organization.
**Validates: Requirements 9.4**

### Property 26: Multi-Language Processing Consistency
*For any* document containing text in supported languages (Spanish, French, German, Hindi), the system should process the content correctly and provide English analysis output.
**Validates: Requirements 10.4**

### Property 27: Voice Input Language Support
*For any* voice input in supported languages (English, Spanish, French), the system should correctly detect the language and convert speech to text with appropriate accuracy.
**Validates: Requirements 10.5**

### Property 28: Error Message Clarity
*For any* system error or failure condition, the system should provide specific, actionable error messages that help users understand the problem and potential solutions.
**Validates: Requirements 12.1**

### Property 29: Session Recovery Robustness
*For any* interrupted user session, the system should automatically save progress and allow seamless resumption from the last completed step without data loss.
**Validates: Requirements 12.3**

### Property 30: Upload Retry Mechanism
*For any* failed file upload, the system should automatically retry up to 3 times before displaying an error message to handle temporary network issues.
**Validates: Requirements 12.4**

### Property 31: Secure Error Logging
*For any* system error, logging should capture sufficient detail for debugging while excluding sensitive document content to maintain privacy.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories and Responses

**Input Validation Errors**
- File size exceeded: Clear message with size limit and compression suggestions
- Invalid file format: List of supported formats with conversion recommendations
- Text length exceeded: Character count display with editing suggestions
- Malformed input: Specific validation error with correction guidance

**Processing Errors**
- OCR failure: Option to manually input text or try different image
- AI service unavailable: Queue request with estimated wait time
- Analysis timeout: Partial results with option to retry
- Memory limitations: Document chunking with progress indication

**Authentication and Authorization Errors**
- Invalid credentials: Clear login guidance with password reset option
- Session expired: Automatic re-authentication with data preservation
- Insufficient permissions: Upgrade prompts with feature explanations
- Rate limit exceeded: Wait time indication with usage statistics

**Data Storage Errors**
- Storage quota exceeded: Usage dashboard with cleanup suggestions
- Backup failure: Retry mechanism with user notification
- Corruption detected: Data recovery options with integrity verification
- Network connectivity: Offline mode with sync when reconnected

### Recovery Mechanisms

**Automatic Recovery**
- Failed uploads retry with exponential backoff
- Interrupted analysis resumes from last checkpoint
- Network disconnections trigger offline mode
- Corrupted sessions restore from last valid state

**User-Initiated Recovery**
- Manual retry buttons for failed operations
- Data export before attempting risky operations
- Session reset with data preservation options
- Support contact with detailed error context

**Graceful Degradation**
- Reduced functionality when AI services unavailable
- Cached results when real-time processing fails
- Basic text analysis when advanced features fail
- Read-only mode when write operations fail

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage and correctness validation.

**Unit Testing Focus:**
- Specific examples demonstrating correct behavior
- Edge cases and boundary conditions
- Integration points between components
- Error conditions and recovery mechanisms
- User interface interactions and workflows

**Property-Based Testing Focus:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Correctness validation across diverse scenarios
- Regression prevention through automated property verification

### Property-Based Testing Configuration

**Testing Framework:** fast-check for TypeScript/JavaScript components
**Minimum Iterations:** 100 per property test to ensure statistical confidence
**Test Organization:** Each correctness property implemented as a single property-based test
**Tagging Convention:** **Feature: vidhik-ai, Property {number}: {property_text}**

**Example Property Test Structure:**
```typescript
// Feature: vidhik-ai, Property 1: Input Validation Consistency
test('file upload validation', () => {
  fc.assert(fc.property(
    fc.record({
      size: fc.integer(0, 20_000_000), // 0 to 20MB
      type: fc.constantFrom('pdf', 'doc', 'txt', 'jpg')
    }),
    (file) => {
      const result = validateFileUpload(file);
      if (file.size <= 10_000_000) {
        expect(result.valid).toBe(true);
      } else {
        expect(result.valid).toBe(false);
        expect(result.error).toContain('size limit');
      }
    }
  ));
});
```

### Integration Testing Strategy

**API Integration Tests:**
- AWS Bedrock integration with mock responses
- DynamoDB operations with test data
- S3 upload/download with temporary buckets
- Cognito authentication with test users

**End-to-End Testing:**
- Complete document analysis workflows
- Multi-user session management
- Cross-browser compatibility
- Mobile responsiveness validation

**Performance Testing:**
- Load testing with concurrent users
- Document processing time validation
- Memory usage monitoring
- API response time verification

**Security Testing:**
- Authentication bypass attempts
- Data encryption verification
- PII masking validation
- Access control enforcement

### Test Data Management

**Synthetic Test Documents:**
- Generated legal documents with known content
- Multi-language test documents
- Various document formats and sizes
- Documents with specific legal terms and clauses

**Privacy-Compliant Testing:**
- No real user documents in test environments
- Synthetic PII for masking tests
- Anonymized document structures
- Compliance with data protection regulations

**Test Environment Isolation:**
- Separate AWS accounts for testing
- Isolated databases and storage
- Mock external service integrations
- Automated test data cleanup