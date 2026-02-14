# System Design – BharatRetail AI

## 1. High-Level Architecture

Frontend (Next.js / React)
        |
API Gateway
        |
Lambda / Backend Services
        |
-----------------------------------------
|        |          |          |        |
Bedrock  Textract   Forecast   RDS      S3
LLM      OCR        Demand     Database  Storage

-----------------------------------------
QuickSight (Analytics Dashboard)
Amazon Q (Dev productivity)
CloudWatch (Monitoring)

---

## 2. Architecture Components

### 2.1 Frontend
- Next.js dashboard
- Role-based login
- AI chat interface
- Inventory management UI
- Analytics dashboards

---

### 2.2 Backend Layer
- REST API using AWS Lambda
- Handles:
  - Inventory CRUD
  - Sales ingestion
  - AI orchestration
  - GST calculations
  - Report generation

---

### 2.3 Database Design

Primary Database: Amazon RDS (PostgreSQL)

Tables:

Users
Stores
Products (HSN-based ID)
Inventory
Sales
Suppliers
Invoices
GST_Reports
Forecast_Results
AI_Insights_Log

---

### 2.4 AI Layer

#### A. Amazon Bedrock
Used for:
- Business insight generation
- Copilot responses
- Pricing suggestions
- Actionable recommendations

Prompt includes:
- Inventory state
- Sales trends
- Margin data
- Forecast outputs

---

#### B. Amazon Textract
Used for:
- Invoice parsing
- GST extraction
- Structured document conversion

Pipeline:
Upload → S3 → Textract → Structured JSON → DB

---

#### C. Amazon Forecast
Used for:
- SKU-level demand prediction
- Seasonal modeling
- Reorder quantity estimation

Training Data:
- Sales history
- Regional patterns
- SKU category

---

### 2.5 Analytics Layer

Amazon QuickSight:
- Revenue charts
- Margin breakdown
- Stock aging
- Expiry heatmaps
- Supplier comparison

---

## 3. AI Copilot Workflow

User Query →
Backend →
Aggregate business data →
Send structured context to Bedrock →
LLM generates:
    - Insight
    - Justification
    - Recommended action →
Response displayed in UI

---

## 4. Expiry Risk Engine Logic

Inputs:
- Expiry date
- Current stock
- Sales velocity
- Forecasted demand

Model:
Risk Score = (Days to expiry / Forecasted sales rate)

Output:
- High Risk
- Medium Risk
- Safe

AI suggests:
- Discount %
- Bundle strategy
- Return supplier

---

## 5. Pricing Intelligence Model

Inputs:
- Cost price
- Current selling price
- Competitor avg (future phase)
- Sales velocity
- Stock age

LLM + logic hybrid approach:
- Ensure margin floor
- Recommend dynamic discounting
- Provide reasoning

---

## 6. Security Design

- IAM-based role access
- JWT authentication
- Encrypted S3 buckets
- RDS encryption
- HTTPS-only APIs

---

## 7. Scalability Design

- Stateless Lambda functions
- Multi-tenant architecture
- Horizontal scaling via AWS managed services
- Modular AI service orchestration

---

## 8. Deployment Strategy

- CI/CD via GitHub Actions
- Infrastructure as Code (AWS CDK)
- Staging + Production environments

---

## 9. MVP Scope (Hackathon-Ready)

MVP Must Include:

- Inventory management
- Sales tracking
- Textract invoice parsing
- Bedrock-powered Copilot
- Basic demand forecasting
- Dashboard analytics

---

## 10. Differentiation

Unlike traditional ERPs:
- AI-first architecture
- Decision-making engine
- Natural language business interface
- India-specific GST + pharmacy workflow

---

