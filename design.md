# Design Document: Nyay (न्याय)
## System Architecture & Implementation Design

**Version:** 1.0  
**Date:** February 15, 2026  
**Team:** [Your Team Name]  
**Hackathon:** AI for Bharat

---

## 1. System Overview

### 1.1 Architecture Philosophy

Nyay follows a **multi-agent microservices architecture** where specialized AI agents orchestrate document analysis, policy reasoning, and explanation generation. The system emphasizes:

- **Modularity:** Each agent is independently deployable and scalable
- **Scalability:** Serverless AWS services enable elastic scaling from 10 to 10,000 concurrent users
- **Resilience:** Graceful degradation when services are unavailable, with fallback mechanisms
- **Privacy:** Minimal data retention (30-day auto-delete), end-to-end encryption

### 1.2 High-Level Architecture

The system consists of four primary layers:

**User Layer:**
- Web application (React-based responsive interface)
- Mobile application (React Native for iOS/Android)
- Voice interface (Alexa skill for hands-free interaction)

**API & Orchestration Layer:**
- API Gateway for REST endpoints and WebSocket connections
- AWS Step Functions for workflow orchestration across agents
- Event-driven architecture with asynchronous processing

**Agent Processing Layer:**
Six specialized AI agents working in parallel and sequence:
- Agent 1: Document Parser (OCR and entity extraction)
- Agent 2: Policy Rule Engine (retrieval and structuring)
- Agent 3: Compliance Analyzer (gap identification)
- Agent 4: Explainability Generator (multilingual explanations)
- Agent 5: Action Strategy Generator (remediation plans)
- Agent 6: Alternative Opportunity Finder (scheme discovery)

**Data & Infrastructure Layer:**
- Amazon Bedrock (Claude Sonnet 4.5) for AI reasoning
- AWS Textract for optical character recognition
- Amazon OpenSearch for semantic policy search
- Neptune Graph Database for rule dependency mapping
- DynamoDB for user profiles and analysis history
- S3 for secure document storage

---

## 2. Agent Architecture Details

### 2.1 Agent 1: Document Parser

**Purpose:** Extract structured information from unstructured rejection documents

**Technology Stack:**
- AWS Textract for printed text extraction
- Amazon Comprehend for named entity recognition (NER)
- Claude Sonnet for handwriting and complex layout understanding
- S3 for temporary document storage

**Input Handling:**
Accepts multiple formats including PDF, JPEG, PNG, scanned images, email forwarding, and SMS text. Documents up to 10MB are processed with validation for file integrity and format compliance.

**Processing Pipeline:**

The agent follows a three-stage pipeline. First, document classification identifies whether the rejection is related to loans, insurance, scholarships, or government benefits. It also determines the institution type and rejection severity (hard rejection, soft rejection, or pending status).

Second, entity extraction identifies critical fields including applicant name, application ID, rejection date, institution name, rejection reason in raw text form, and any contact information provided. Each extraction receives a confidence score between 0 and 1.

Third, confidence scoring flags low-confidence extractions (below 0.7) for manual review or user confirmation. High-confidence fields proceed automatically to the next agent.

**Output Format:**
The parser generates structured JSON containing document classification with confidence scores, extracted entities with their values, raw text for reference, processing time metrics, and routing information for the next agent in the pipeline.

**Error Handling:**
Unreadable documents trigger a user-friendly request for re-upload with specific guidance on image quality. Multiple rejection reasons are parsed and prioritized by severity. Missing critical fields prompt users for manual entry through an intuitive form interface.

---

### 2.2 Agent 2: Policy Rule Engine

**Purpose:** Retrieve and structure institutional lending, insurance, and government scheme policies

**Technology Stack:**
- Amazon OpenSearch for semantic search across 1000+ policy documents
- Neptune Graph Database for representing rule dependencies and relationships
- Claude Sonnet for policy summarization and rule extraction
- Automated web scraping for policy updates

**Data Model:**

**Policy Document Structure:**
Each policy contains a unique identifier, institution name, product type (loan, insurance, scholarship), effective date range, and a collection of rules. Rules include eligibility criteria, financial thresholds, documentation requirements, and processing guidelines.

**Rule Components:**
Individual rules are defined by severity level (critical, major, minor), category (eligibility, financial, documentation), conditions in both machine-readable and human-readable formats, dependencies on other rules, and available alternatives or workarounds.

**Graph Representation:**
Policies connect to rules through "HAS_RULE" relationships. Rules connect to requirements via "DEPENDS_ON" edges. Alternative products or schemes are linked through "ALTERNATIVE_TO" relationships. This graph structure enables sophisticated dependency analysis and alternative discovery.

**Processing Logic:**

**Policy Retrieval:**
The system identifies the institution and product type from the parsed document, then queries OpenSearch for policies active on the rejection date. Version control ensures historical accuracy, matching the exact policy in effect when the decision was made.

**Rule Matching:**
Rejection reason text undergoes semantic similarity matching against rule descriptions. The top 3-5 most relevant rules are retrieved along with their dependency trees from the Neptune graph.

**Context Enhancement:**
Retrieved rules are enriched with human-readable descriptions, related prerequisite rules, and historical success rates for appeals. Regional variations in policies are automatically detected and applied.

**Output Format:**
The engine produces matched policy metadata, relevant rules with their conditions and severity, calculated gaps between user values and requirements, and identified dependencies. This structured output feeds directly into the compliance analyzer.

---

### 2.3 Agent 3: Compliance Analyzer

**Purpose:** Compare user profile against policy requirements to identify specific gaps

**Input Requirements:**
Receives user profile data including credit score, monthly income, existing financial obligations, employment details, age, and banking relationship history. Also receives the matched policy rules from Agent 2.

**Analysis Methodology:**

**Gap Identification:**
Each rule condition is evaluated against the user's profile data. Numerical comparisons identify shortfalls (e.g., credit score 620 vs. required 700). Boolean checks verify eligibility criteria (e.g., age range, employment type). Document completeness is assessed against checklists.

**Gap Categorization:**

**Critical Gaps** represent hard blockers that automatically disqualify applications. These include credit score below absolute minimum, income below non-negotiable threshold, age outside acceptable range, or missing mandatory compliance documents.

**Major Gaps** are negotiable issues that reduce approval chances or loan amounts. Examples include debt-service ratio slightly above threshold, employment tenure below preferred minimum, or incomplete (but not missing) KYC documentation.

**Minor Gaps** are easily fixable issues with minimal impact, such as outdated bank statements, address mismatches between documents, or formatting issues in submitted forms.

**Compliance Scoring:**
An overall compliance score (0-100) is calculated using weighted severity. Critical gaps contribute -30 points, major gaps -15 points, and minor gaps -5 points. Satisfied requirements add positive points. The score predicts approval probability.

**Fixability Assessment:**
Each gap is analyzed for whether it can be remediated by the user. Time-to-fix estimates range from immediate (document resubmission) to long-term (credit score improvement requiring 3-6 months). Some gaps may be unfixable within reasonable timeframes.

**Output Format:**
The analyzer produces a compliance score, overall assessment (compliant, partially compliant, non-compliant), detailed gap breakdown with priorities, list of satisfied requirements, and remediation feasibility indicators.

---

### 2.4 Agent 4: Explainability Generator

**Purpose:** Transform technical compliance analysis into user-friendly, culturally appropriate explanations

**Technology Stack:**
- Claude Sonnet 4.5 with specialized prompt engineering
- Amazon Translate as fallback for unsupported languages
- Natural language generation optimized for Grade 6-8 reading level
- Text-to-speech integration for voice output

**Prompt Engineering Strategy:**

The agent uses context-aware prompts that consider user demographics (age, occupation, location), language preference, domain (banking, insurance, education), and emotional tone requirements. Prompts explicitly instruct the AI to use simple language, avoid jargon (or explain when necessary), provide relatable analogies, maintain empathy, and emphasize actionable solutions.

**Multi-Language Support:**

**Primary Languages:** Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu (12 total)

**Translation Pipeline:**
Explanations are first generated in English for maximum accuracy, as Claude performs best in English. For other languages, Claude translates with instructions to maintain empathetic tone and use financial terms in English with parenthetical explanations in the target language. For example: "आपका credit score (उधार लेने का रिपोर्ट कार्ड) कम है।"

**Tone Adaptation:**
Banking contexts use formal but accessible language. Insurance explanations emphasize empathy and support. Scholarship guidance adopts encouraging and motivational tone. Government scheme explanations balance formality with simplicity.

**Explanation Structure:**

**Summary Section:** One to two sentences explaining what happened in the simplest terms possible.

**Detailed Breakdown:** Each gap receives its own explanation using analogies. For example, "Think of credit score like a school report card for borrowing money. Banks want to see good grades before lending."

**Visual Elements:** The system generates charts and progress bars to show gaps visually. Radar charts compare user profile against requirements across multiple dimensions.

**Cultural Sensitivity:** Explanations avoid stigmatizing language and acknowledge systemic barriers. They emphasize that rejection doesn't reflect personal failure but rather specific, fixable criteria.

**Output Format:**
Generates a concise summary, detailed breakdown for each gap with analogies, visual data for chart rendering, language code, readability score, and estimated comprehension confidence.

---

### 2.5 Agent 5: Action Strategy Generator

**Purpose:** Provide prioritized, time-bound remediation strategies

**Strategy Generation Methodology:**

**Action Planning:**
Actions are categorized by timeframe: immediate (0-7 days), short-term (1-3 months), and long-term (3-6+ months). Each gap receives specific action items based on proven remediation approaches. Actions are sequenced to maximize impact and minimize user burden.

**Action Templates:**

For credit score improvement, the system provides step-by-step guidance: obtain free credit report from CIBIL (immediate), dispute any errors found (30-45 days), reduce credit utilization below 30% (1-2 billing cycles), ensure all bills are paid on time (ongoing), and avoid new credit inquiries (3-6 months). Expected improvement is 20-50 points over 3-6 months.

For income documentation gaps, actions include gathering recent salary slips or bank statements (immediate), requesting income certificate from employer (1 week), including variable income sources if applicable (ongoing), and considering co-applicant addition (immediate to 2 weeks).

For debt-service ratio reduction, strategies involve prepaying high-interest loans (immediate if savings available), negotiating EMI restructuring with existing lenders (2-4 weeks), increasing income through side work or promotion (1-6 months), and consolidating multiple small loans (2-3 months).

**Success Probability Calculation:**
The system estimates approval probability after each action tier. For example, immediate actions might improve chances from 15% to 35%, short-term actions to 68%, and long-term actions to 82%. These probabilities are based on historical success rates and policy rule weights.

**Appeal Letter Generation:**

Professional appeal letters are auto-generated with formal greeting, application reference number, acknowledgment of rejection reason, presentation of mitigating circumstances (recent improvements, overlooked factors), request for reconsideration with supporting evidence, and respectful closing. Letters are customized based on institution type and rejection reason.

The system also suggests optimal timing for appeal submission (e.g., "Wait 7 days after completing immediate actions for maximum impact").

**Output Format:**
Produces tiered action plan with specific steps, estimated costs, and timeframes for each action. Includes success probability at each tier, professionally drafted appeal letter, recommended submission timing, and required supporting documents checklist.

---

### 2.6 Agent 6: Alternative Opportunity Finder

**Purpose:** Discover and recommend alternative financial products, government schemes, and programs

**Data Sources:**

**Government Schemes Database:**
Maintains updated information on central schemes (PM-KISAN, MUDRA, Stand-Up India, National Scholarship Portal) and state-specific programs across 10+ major states. Includes eligibility criteria, application processes, subsidy amounts, and success rates.

**Fintech Products:**
Tracks alternative lenders including Buy Now Pay Later providers (Simpl, LazyPay, ZestMoney), micro-credit platforms (CASHe, MoneyTap, EarlySalary), peer-to-peer lending options, and digital credit lines with lower barriers.

**CSR and NGO Programs:**
Identifies corporate social responsibility initiatives, foundation grants, skill development programs with stipends, and community lending circles.

**Matching Algorithm:**

**Eligibility Scoring:**
Each alternative is scored based on how closely user profile matches eligibility criteria. Factors include income range compatibility, credit score flexibility, age and occupation fit, geographic availability, and documentation requirements.

**Ranking Logic:**
Alternatives are ranked by eligibility match score (weight: 40%), financial benefit (interest rates, subsidies) (weight: 30%), application ease (documentation, processing time) (weight: 20%), and success probability based on similar user profiles (weight: 10%).

**Contextual Filtering:**
The system filters out alternatives that the user has previously applied to and been rejected from. It prioritizes options with upcoming application deadlines and considers seasonal availability (e.g., scholarship cycles).

**Alternative Categories:**

**Direct Replacements:** Similar products with lower requirements (e.g., secured loans instead of unsecured, lower loan amounts with easier approval).

**Bridge Solutions:** Temporary financing options while user improves profile (e.g., BNPL for immediate needs, family loans with structured repayment).

**Systemic Alternatives:** Different approaches to the same goal (e.g., skill development programs instead of education loans, equipment leasing instead of business loans).

**Output Format:**
Provides ranked list of alternatives (typically 3-5 options), each with name, provider type (government/private/NGO), eligibility match score, key benefits and caveats, required documents, application URLs, and estimated processing time. Includes comparison table for easy evaluation.

---

## 3. Data Flow & Orchestration

### 3.1 AWS Step Functions Workflow

The complete analysis workflow is orchestrated using AWS Step Functions, providing visual monitoring, automatic retries, and error handling.

**Workflow Stages:**

**Stage 1: Input Validation**
Documents are validated for format, size, and readability. Invalid submissions receive immediate user feedback with specific guidance for correction. Valid documents proceed to parsing.

**Stage 2: Sequential Processing**
Agent 1 (Document Parser) extracts structured information and classifies the document. Agent 2 (Policy Engine) retrieves relevant institutional policies based on classification. Agent 3 (Compliance Analyzer) compares user data against policy rules.

**Stage 3: Parallel Generation**
Three agents run simultaneously to optimize processing time. Agent 4 generates multilingual explanation, Agent 5 creates action plan and appeal letter, and Agent 6 discovers alternative opportunities. Parallel execution reduces total processing time from 45 seconds to 15 seconds.

**Stage 4: Result Aggregation**
All agent outputs are combined into a unified response structure. Consistency checks ensure explanations align with identified gaps. Quality scoring validates output completeness.

**Stage 5: Storage and Notification**
Final results are stored in DynamoDB for user retrieval. Documents are archived in S3 with encryption. Users receive notification via their preferred channel (SMS, email, WhatsApp, push notification).

**Error Handling:**
Each agent has retry logic with exponential backoff (3 attempts). Timeout protection ensures no agent runs beyond 30 seconds. Partial results are saved if downstream agents fail. Users receive progress updates even during errors.

---

## 4. Database Schema Design

### 4.1 DynamoDB Tables

**Users Table:**
Stores user profiles with userId as primary key. Contains authentication credentials (phone, email), personal details (name, age, location), financial profile (income, credit score, employment), preferences (language, notification channels), and account metadata (creation date, last login).

Secondary index on phone number enables quick lookup during OTP authentication. Privacy controls allow users to mark fields as sensitive for enhanced encryption.

**Analyses Table:**
Records all completed document analyses with analysisId as primary key. Links to userId for history tracking. Stores document metadata, institution and product type, processing results (compliance score, gaps, explanations), action plans and alternatives, timestamps for creation and completion, and user feedback ratings.

Global secondary index on userId + createdAt enables efficient retrieval of user's analysis history sorted by recency.

**Policies Table:**
Caches frequently accessed policy rules to reduce OpenSearch queries. Contains policyId, institution details, effective date range, rule definitions, source URLs, and last update timestamp.

TTL (Time To Live) automatically removes outdated policies after 90 days.

### 4.2 OpenSearch Index (Policy Database)

**Index Structure:**
Policies are indexed with full-text search on institution names, product types, and rule descriptions. Vector embeddings enable semantic search (e.g., "debt burden too high" matches "debt-service ratio exceeds threshold").

**Field Mappings:**
Institution name uses standard analyzer for partial matching. Product type is keyword field for exact filtering. Effective and expiry dates enable temporal queries. Rule descriptions have both text (for search) and vector (for similarity) representations.

**Query Optimization:**
Common queries are cached with 1-hour TTL. Results are pre-filtered by date to avoid retrieving expired policies. Scoring boosts recent policies over older versions.

### 4.3 Neptune Graph Schema

**Node Types:**
Policy nodes represent institutional lending/insurance policies. Rule nodes contain individual eligibility or documentation requirements. Requirement nodes capture atomic conditions (e.g., minimum income, specific documents). Alternative nodes reference substitute products or schemes.

**Relationship Types:**
HAS_RULE connects policies to their constituent rules. DEPENDS_ON links rules to prerequisite requirements (e.g., DSR calculation depends on income and existing loans). CONFLICTS_WITH identifies mutually exclusive rules. ALTERNATIVE_TO maps rejected policies to viable alternatives.

**Graph Queries:**
Dependency traversal finds all requirements needed to satisfy a rule. Alternative discovery walks from failed rule through ALTERNATIVE_TO edges to find options. Impact analysis identifies which rules are affected by changing a single requirement.

---


## 5. Monitoring & Observability

### 5.1 CloudWatch Metrics

**Performance Metrics:**
Average, median (p50), 90th percentile (p90), and 99th percentile (p99) processing times tracked per agent and overall. Target: 90% of analyses complete in under 15 seconds.

**Business Metrics:**
Total analyses completed per day, unique users, conversion rate (free to paid), alternative opportunity click-through rate, and appeal letter generation rate.

**Alarms:**
Processing time exceeding 30 seconds for 2 consecutive evaluation periods triggers alert. Error rate above 5% for any agent triggers investigation. Database read/write capacity approaching 80% triggers auto-scaling.

---
---
## Appendix: Key Differentiators for Judges

**Technical Innovation:**
Multi-agent architecture (not single prompt), graph database for rule dependencies, semantic policy search with vector embeddings, and real-time WebSocket updates.

**Social Impact:**
Addresses financial exclusion affecting 500M+ Indians, 12 language support for accessibility, voice interface for low-literacy users, and focus on underserved communities.

**Practical Viability:**
Cost-effective at ₹1.52 per analysis, clear revenue model (freemium + B2B), AWS-native for enterprise scalability, and partnerships already identified.

**User-Centric Design:**
15-second processing time, visual compliance scoring, culturally adapted explanations, and actionable remediation plans.

**AWS Technology Showcase:**
Bedrock (Claude Sonnet), Textract, Lambda, Step Functions, OpenSearch, Neptune, DynamoDB, S3, API Gateway—comprehensive AWS stack utilization demonstrating deep platform knowledge.
- Amazon OpenSearch for semantic policy search
- Neptune Graph Database for rule dependency mapping
- DynamoDB for user profiles and analysis history
- S3 for secure document storage

---

## 2. Agent Architecture Details

### 2.1 Agent 1: Document Parser

**Purpose:** Extract structured information from unstructured rejection documents

**Technology Stack:**
- AWS Textract for printed text extraction
- Amazon Comprehend for named entity recognition (NER)
- Claude Sonnet for handwriting and complex layout understanding
- S3 for temporary document storage

**Input Handling:**

Accepts multiple formats including PDF, JPEG, PNG, scanned images, email forwarding, and SMS text. Documents up to 10MB are processed with validation for file integrity and format compliance.

**Processing Pipeline:**

The agent follows a three-stage pipeline. First, document classification identifies whether the rejection is related to loans, insurance, scholarships, or government benefits. It also determines the institution type and rejection severity (hard rejection, soft rejection, or pending status).

Second, entity extraction identifies critical fields including applicant name, application ID, rejection date, institution name, rejection reason in raw text form, and any contact information provided. Each extraction receives a confidence score between 0 and 1.

Third, confidence scoring flags low-confidence extractions (below 0.7) for manual review or user confirmation. High-confidence fields proceed automatically to the next agent.

**Output Format:**

The parser generates structured JSON containing document classification with confidence scores, extracted entities with their values, raw text for reference, processing time metrics, and routing information for the next agent in the pipeline.

**Error Handling:**

Unreadable documents trigger a user-friendly request for re-upload with specific guidance on image quality. Multiple rejection reasons are parsed and prioritized by severity. Missing critical fields prompt users for manual entry through an intuitive form interface.

---

### 2.2 Agent 2: Policy Rule Engine

**Purpose:** Retrieve and structure institutional lending, insurance, and government scheme policies

**Technology Stack:**
- Amazon OpenSearch for semantic search across 1000+ policy documents
- Neptune Graph Database for representing rule dependencies and relationships
- Claude Sonnet for policy summarization and rule extraction
- Automated web scraping for policy updates

**Data Model:**

**Policy Document Structure:**

Each policy contains a unique identifier, institution name, product type (loan, insurance, scholarship), effective date range, and a collection of rules. Rules include eligibility criteria, financial thresholds, documentation requirements, and processing guidelines.

**Rule Components:**

Individual rules are defined by severity level (critical, major, minor), category (eligibility, financial, documentation), conditions in both machine-readable and human-readable formats, dependencies on other rules, and available alternatives or workarounds.

**Graph Representation:**

Policies connect to rules through "HAS_RULE" relationships. Rules connect to requirements via "DEPENDS_ON" edges. Alternative products or schemes are linked through "ALTERNATIVE_TO" relationships. This graph structure enables sophisticated dependency analysis and alternative discovery.

**Processing Logic:**

**Policy Retrieval:**

The system identifies the institution and product type from the parsed document, then queries OpenSearch for policies active on the rejection date. Version control ensures historical accuracy, matching the exact policy in effect when the decision was made.

**Rule Matching:**

Rejection reason text undergoes semantic similarity matching against rule descriptions. The top 3-5 most relevant rules are retrieved along with their dependency trees from the Neptune graph.

**Context Enhancement:**

Retrieved rules are enriched with human-readable descriptions, related prerequisite rules, and historical success rates for appeals. Regional variations in policies are automatically detected and applied.

**Output Format:**

The engine produces matched policy metadata, relevant rules with their conditions and severity, calculated gaps between user values and requirements, and identified dependencies. This structured output feeds directly into the compliance analyzer.

---

### 2.3 Agent 3: Compliance Analyzer

**Purpose:** Compare user profile against policy requirements to identify specific gaps

**Input Requirements:**

Receives user profile data including credit score, monthly income, existing financial obligations, employment details, age, and banking relationship history. Also receives the matched policy rules from Agent 2.

**Analysis Methodology:**

**Gap Identification:**

Each rule condition is evaluated against the user's profile data. Numerical comparisons identify shortfalls (e.g., credit score 620 vs. required 700). Boolean checks verify eligibility criteria (e.g., age range, employment type). Document completeness is assessed against checklists.

**Gap Categorization:**

**Critical Gaps** represent hard blockers that automatically disqualify applications. These include credit score below absolute minimum, income below non-negotiable threshold, age outside acceptable range, or missing mandatory compliance documents.

**Major Gaps** are negotiable issues that reduce approval chances or loan amounts. Examples include debt-service ratio slightly above threshold, employment tenure below preferred minimum, or incomplete (but not missing) KYC documentation.

**Minor Gaps** are easily fixable issues with minimal impact, such as outdated bank statements, address mismatches between documents, or formatting issues in submitted forms.

**Compliance Scoring:**

An overall compliance score (0-100) is calculated using weighted severity. Critical gaps contribute -30 points, major gaps -15 points, and minor gaps -5 points. Satisfied requirements add positive points. The score predicts approval probability.

**Fixability Assessment:**

Each gap is analyzed for whether it can be remediated by the user. Time-to-fix estimates range from immediate (document resubmission) to long-term (credit score improvement requiring 3-6 months). Some gaps may be unfixable within reasonable timeframes.

**Output Format:**

The analyzer produces a compliance score, overall assessment (compliant, partially compliant, non-compliant), detailed gap breakdown with priorities, list of satisfied requirements, and remediation feasibility indicators.

---

### 2.4 Agent 4: Explainability Generator

**Purpose:** Transform technical compliance analysis into user-friendly, culturally appropriate explanations

**Technology Stack:**
- Claude Sonnet 4.5 with specialized prompt engineering
- Amazon Translate as fallback for unsupported languages
- Natural language generation optimized for Grade 6-8 reading level
- Text-to-speech integration for voice output

**Prompt Engineering Strategy:**

The agent uses context-aware prompts that consider user demographics (age, occupation, location), language preference, domain (banking, insurance, education), and emotional tone requirements. Prompts explicitly instruct the AI to use simple language, avoid jargon (or explain when necessary), provide relatable analogies, maintain empathy, and emphasize actionable solutions.

**Multi-Language Support:**

**Primary Languages:** Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu (12 total)

**Translation Pipeline:**

Explanations are first generated in English for maximum accuracy, as Claude performs best in English. For other languages, Claude translates with instructions to maintain empathetic tone and use financial terms in English with parenthetical explanations in the target language. For example: "आपका credit score (उधार लेने का रिपोर्ट कार्ड) कम है।"

**Tone Adaptation:**

Banking contexts use formal but accessible language. Insurance explanations emphasize empathy and support. Scholarship guidance adopts encouraging and motivational tone. Government scheme explanations balance formality with simplicity.

**Explanation Structure:**

**Summary Section:** One to two sentences explaining what happened in the simplest terms possible.

**Detailed Breakdown:** Each gap receives its own explanation using analogies. For example, "Think of credit score like a school report card for borrowing money. Banks want to see good grades before lending."

**Visual Elements:** The system generates charts and progress bars to show gaps visually. Radar charts compare user profile against requirements across multiple dimensions.

**Cultural Sensitivity:** Explanations avoid stigmatizing language and acknowledge systemic barriers. They emphasize that rejection doesn't reflect personal failure but rather specific, fixable criteria.

**Output Format:**

Generates a concise summary, detailed breakdown for each gap with analogies, visual data for chart rendering, language code, readability score, and estimated comprehension confidence.

---

### 2.5 Agent 5: Action Strategy Generator

**Purpose:** Provide prioritized, time-bound remediation strategies

**Strategy Generation Methodology:**

**Action Planning:**

Actions are categorized by timeframe: immediate (0-7 days), short-term (1-3 months), and long-term (3-6+ months). Each gap receives specific action items based on proven remediation approaches. Actions are sequenced to maximize impact and minimize user burden.

**Action Templates:**

For credit score improvement, the system provides step-by-step guidance: obtain free credit report from CIBIL (immediate), dispute any errors found (30-45 days), reduce credit utilization below 30% (1-2 billing cycles), ensure all bills are paid on time (ongoing), and avoid new credit inquiries (3-6 months). Expected improvement is 20-50 points over 3-6 months.

For income documentation gaps, actions include gathering recent salary slips or bank statements (immediate), requesting income certificate from employer (1 week), including variable income sources if applicable (ongoing), and considering co-applicant addition (immediate to 2 weeks).

For debt-service ratio reduction, strategies involve prepaying high-interest loans (immediate if savings available), negotiating EMI restructuring with existing lenders (2-4 weeks), increasing income through side work or promotion (1-6 months), and consolidating multiple small loans (2-3 months).

**Success Probability Calculation:**

The system estimates approval probability after each action tier. For example, immediate actions might improve chances from 15% to 35%, short-term actions to 68%, and long-term actions to 82%. These probabilities are based on historical success rates and policy rule weights.

**Appeal Letter Generation:**

Professional appeal letters are auto-generated with formal greeting, application reference number, acknowledgment of rejection reason, presentation of mitigating circumstances (recent improvements, overlooked factors), request for reconsideration with supporting evidence, and respectful closing. Letters are customized based on institution type and rejection reason.

The system also suggests optimal timing for appeal submission (e.g., "Wait 7 days after completing immediate actions for maximum impact").

**Output Format:**

Produces tiered action plan with specific steps, estimated costs, and timeframes for each action. Includes success probability at each tier, professionally drafted appeal letter, recommended submission timing, and required supporting documents checklist.

---

### 2.6 Agent 6: Alternative Opportunity Finder

**Purpose:** Discover and recommend alternative financial products, government schemes, and programs

**Data Sources:**

**Government Schemes Database:**

Maintains updated information on central schemes (PM-KISAN, MUDRA, Stand-Up India, National Scholarship Portal) and state-specific programs across 10+ major states. Includes eligibility criteria, application processes, subsidy amounts, and success rates.

**Fintech Products:**

Tracks alternative lenders including Buy Now Pay Later providers (Simpl, LazyPay, ZestMoney), micro-credit platforms (CASHe, MoneyTap, EarlySalary), peer-to-peer lending options, and digital credit lines with lower barriers.

**CSR and NGO Programs:**

Identifies corporate social responsibility initiatives, foundation grants, skill development programs with stipends, and community lending circles.

**Matching Algorithm:**

**Eligibility Scoring:**

Each alternative is scored based on how closely user profile matches eligibility criteria. Factors include income range compatibility, credit score flexibility, age and occupation fit, geographic availability, and documentation requirements.

**Ranking Logic:**

Alternatives are ranked by eligibility match score (weight: 40%), financial benefit (interest rates, subsidies) (weight: 30%), application ease (documentation, processing time) (weight: 20%), and success probability based on similar user profiles (weight: 10%).

**Contextual Filtering:**

The system filters out alternatives that the user has previously applied to and been rejected from. It prioritizes options with upcoming application deadlines and considers seasonal availability (e.g., scholarship cycles).

**Alternative Categories:**

**Direct Replacements:** Similar products with lower requirements (e.g., secured loans instead of unsecured, lower loan amounts with easier approval).

**Bridge Solutions:** Temporary financing options while user improves profile (e.g., BNPL for immediate needs, family loans with structured repayment).

**Systemic Alternatives:** Different approaches to the same goal (e.g., skill development programs instead of education loans, equipment leasing instead of business loans).

**Output Format:**

Provides ranked list of alternatives (typically 3-5 options), each with name, provider type (government/private/NGO), eligibility match score, key benefits and caveats, required documents, application URLs, and estimated processing time. Includes comparison table for easy evaluation.

---

## 3. Data Flow & Orchestration

### 3.1 AWS Step Functions Workflow

The complete analysis workflow is orchestrated using AWS Step Functions, providing visual monitoring, automatic retries, and error handling.

**Workflow Stages:**

**Stage 1: Input Validation**

Documents are validated for format, size, and readability. Invalid submissions receive immediate user feedback with specific guidance for correction. Valid documents proceed to parsing.

**Stage 2: Sequential Processing**

Agent 1 (Document Parser) extracts structured information and classifies the document. Agent 2 (Policy Engine) retrieves relevant institutional policies based on classification. Agent 3 (Compliance Analyzer) compares user data against policy rules.

**Stage 3: Parallel Generation**

Three agents run simultaneously to optimize processing time. Agent 4 generates multilingual explanation, Agent 5 creates action plan and appeal letter, and Agent 6 discovers alternative opportunities. Parallel execution reduces total processing time from 45 seconds to 15 seconds.

**Stage 4: Result Aggregation**

All agent outputs are combined into a unified response structure. Consistency checks ensure explanations align with identified gaps. Quality scoring validates output completeness.

**Stage 5: Storage and Notification**

Final results are stored in DynamoDB for user retrieval. Documents are archived in S3 with encryption. Users receive notification via their preferred channel (SMS, email, WhatsApp, push notification).

**Error Handling:**

Each agent has retry logic with exponential backoff (3 attempts). Timeout protection ensures no agent runs beyond 30 seconds. Partial results are saved if downstream agents fail. Users receive progress updates even during errors.

---

## 4. Database Schema Design

### 4.1 DynamoDB Tables

**Users Table:**

Stores user profiles with userId as primary key. Contains authentication credentials (phone, email), personal details (name, age, location), financial profile (income, credit score, employment), preferences (language, notification channels), and account metadata (creation date, last login).

Secondary index on phone number enables quick lookup during OTP authentication. Privacy controls allow users to mark fields as sensitive for enhanced encryption.

**Analyses Table:**

Records all completed document analyses with analysisId as primary key. Links to userId for history tracking. Stores document metadata, institution and product type, processing results (compliance score, gaps, explanations), action plans and alternatives, timestamps for creation and completion, and user feedback ratings.

Global secondary index on userId + createdAt enables efficient retrieval of user's analysis history sorted by recency.

**Policies Table:**

Caches frequently accessed policy rules to reduce OpenSearch queries. Contains policyId, institution details, effective date range, rule definitions, source URLs, and last update timestamp.

TTL (Time To Live) automatically removes outdated policies after 90 days.

### 4.2 OpenSearch Index (Policy Database)

**Index Structure:**

Policies are indexed with full-text search on institution names, product types, and rule descriptions. Vector embeddings enable semantic search (e.g., "debt burden too high" matches "debt-service ratio exceeds threshold").

**Field Mappings:**

Institution name uses standard analyzer for partial matching. Product type is keyword field for exact filtering. Effective and expiry dates enable temporal queries. Rule descriptions have both text (for search) and vector (for similarity) representations.

**Query Optimization:**

Common queries are cached with 1-hour TTL. Results are pre-filtered by date to avoid retrieving expired policies. Scoring boosts recent policies over older versions.

### 4.3 Neptune Graph Schema

**Node Types:**

Policy nodes represent institutional lending/insurance policies. Rule nodes contain individual eligibility or documentation requirements. Requirement nodes capture atomic conditions (e.g., minimum income, specific documents). Alternative nodes reference substitute products or schemes.

**Relationship Types:**

HAS_RULE connects policies to their constituent rules. DEPENDS_ON links rules to prerequisite requirements (e.g., DSR calculation depends on income and existing loans). CONFLICTS_WITH identifies mutually exclusive rules. ALTERNATIVE_TO maps rejected policies to viable alternatives.

**Graph Queries:**

Dependency traversal finds all requirements needed to satisfy a rule. Alternative discovery walks from failed rule through ALTERNATIVE_TO edges to find options. Impact analysis identifies which rules are affected by changing a single requirement.

---

## 5. API Design

### 5.1 REST Endpoints

**POST /api/v1/analyze**

Submits a rejection document for analysis. Accepts document in base64-encoded format (PDF, image) or plain text. Requires user authentication token. Optional user profile data improves accuracy. Returns analysisId and WebSocket URL for real-time updates.

Rate limit: 10 requests per minute per user to prevent abuse.

**GET /api/v1/analysis/{analysisId}**

Retrieves completed analysis results. Returns status (processing, completed, failed), full results when complete (explanation, action plan, alternatives), processing progress percentage, and error details if failed.

Cached for 5 minutes after completion to handle repeated requests efficiently.

**GET /api/v1/policies/search**

Searches policy database for transparency. Query parameters include institution name, product type, and effective date. Returns matching policies with rule summaries. Useful for users who want to understand requirements before applying.

Public endpoint with higher rate limit (100 requests/minute).

**POST /api/v1/appeal/generate**

Generates customized appeal letter based on completed analysis. Accepts additional context from user (e.g., "I recently got promoted"). Returns formatted letter with subject line, body text, and attachment recommendations.

Supports regeneration with different tones (formal, empathetic, assertive).

**POST /api/v1/feedback**

Allows users to rate analysis quality and provide comments. Feedback improves future AI responses through reinforcement learning. Accepts rating (1-5 stars), helpfulness score, and free-text comments.

### 5.2 WebSocket Protocol

**Connection Establishment:**

Clients connect to wss://api.nyay.com/ws with analysisId and authentication token in query parameters. Server validates token and subscribes client to analysis updates.

**Message Types:**

**Progress Updates:** Sent every 2-3 seconds during processing. Include current stage name, progress percentage (0-100), and descriptive message for user.

**Partial Results:** Agents send intermediate outputs as they complete. For example, document classification sent immediately after Agent 1 finishes, even while Agent 2 is still running.

**Final Results:** Complete analysis delivered when all agents finish. Includes all sections (explanation, actions, alternatives) in single message.

**Error Messages:** Contain error code, user-friendly message, whether error is recoverable, and suggested next steps.

**Connection Management:**

WebSocket connections timeout after 5 minutes of inactivity. Clients can reconnect using same analysisId to resume updates. Heartbeat pings every 30 seconds maintain connection.

---

## 6. Security & Privacy Design

### 6.1 Authentication Flow

Users authenticate via phone number OTP (One-Time Password). System sends 6-digit code via AWS SNS SMS. User enters code within 5 minutes. Upon validation, server issues JWT (JSON Web Token) valid for 24 hours.

JWT contains userId, phone number, permission scopes (analyze:create, analysis:read), issue timestamp, and expiration. Token is signed with RS256 algorithm using private key stored in AWS Secrets Manager.

Refresh tokens enable seamless re-authentication without OTP for 30 days.

### 6.2 Data Encryption

**At Rest:**

S3 documents use server-side encryption with customer-managed KMS keys. Encryption key rotation occurs automatically every 365 days. DynamoDB tables have encryption enabled with AWS-managed keys. OpenSearch indices encrypt data with node-to-node encryption.

**In Transit:**

All API endpoints require TLS 1.3. Mobile apps implement certificate pinning to prevent man-in-the-middle attacks. WebSocket connections use WSS (WebSocket Secure) protocol.

**Field-Level Encryption:**

Highly sensitive fields (credit scores, income) use additional client-side encryption. Encryption keys are derived from user password/PIN, ensuring even database administrators cannot access raw values without user credentials.

### 6.3 Privacy Controls

**Data Minimization:**

System collects only essential fields required for analysis. Full financial statements are never stored—only extracted key metrics. Credit reports are represented by scores only, not full history.

**Retention Policy:**

Documents and analysis results are automatically deleted after 30 days. Users receive email notification 7 days before deletion with option to download. Anonymized aggregate statistics are retained for product improvement.

**User Rights:**

Users can download all their data in JSON format (data portability). Account deletion permanently removes all associated documents and analyses within 24 hours. Opt-out from analytics excludes user from aggregated reports.

**Compliance:**

System adheres to IT Act 2000 for electronic records, Digital Personal Data Protection Act (DPDPA) 2023 for Indian data privacy, and RBI guidelines for financial data handling.

---

## 7. Frontend Design

### 7.1 Technology Stack

**Framework:** Next.js 14 (React 18) for server-side rendering and optimal performance

**Styling:** Tailwind CSS for utility-first styling, shadcn/ui for accessible component library

**State Management:** Zustand for lightweight global state (user profile, analysis results)

**Charts:** Recharts for compliance visualizations

**Internationalization:** next-i18next for seamless language switching

### 7.2 User Experience Flow

**Landing Page:**

Hero section with emotional hook ("Confused by rejection? We'll explain it in 15 seconds"). Upload interface with drag-and-drop or camera capture. Language selector prominently displayed. Trust indicators (number of analyses completed, user testimonials).

**Upload Experience:**

Real-time file validation with clear error messages. Progress indicator during upload. Option to add manual context (income, credit score) for enhanced accuracy. Privacy assurance message ("Your documents are encrypted and deleted after 30 days").

**Processing Screen:**

Animated progress bar with stage descriptions. Estimated time remaining updates dynamically. Fun facts about financial literacy displayed during wait. Option to leave tab—notification sent when complete.

**Results Dashboard:**

Top section shows compliance score with visual gauge (red <50%, yellow 50-75%, green >75%). Tabbed interface: Overview, Detailed Analysis, Action Plan, Alternatives, Appeal Letter. Download entire report as PDF with branding removed. Share anonymously with advisor or family member via secure link.

**Mobile Optimization:**

Bottom navigation for key actions. Swipeable cards for alternatives. Voice-over support for accessibility. Offline mode downloads results for viewing without internet.

### 7.3 Responsive Design

Breakpoints follow mobile-first approach: 320px+ for small phones, 640px+ for large phones/small tablets, 768px+ for tablets, 1024px+ for desktop, 1280px+ for large screens.

Single-column layout on mobile with stacked sections. Two-column layout on tablet (explanation left, action plan right). Three-column layout on desktop adds alternatives sidebar.

---

## 8. Monitoring & Observability

### 8.1 CloudWatch Metrics

**Performance Metrics:**

Average, median (p50), 90th percentile (p90), and 99th percentile (p99) processing times tracked per agent and overall. Target: 90% of analyses complete in under 15 seconds.

**Accuracy Metrics:**

OCR accuracy percentage (target >95%), policy matching confidence scores, user satisfaction ratings, and successful reapplication rate after following recommendations.

**Business Metrics:**

Total analyses completed per day, unique users, conversion rate (free to paid), alternative opportunity click-through rate, and appeal letter generation rate.

**Alarms:**

Processing time exceeding 30 seconds for 2 consecutive evaluation periods triggers alert. Error rate above 5% for any agent triggers investigation. Database read/write capacity approaching 80% triggers auto-scaling.

### 8.2 AWS X-Ray Tracing

Distributed tracing tracks request through all agents. Service map visualizes dependencies and bottlenecks. Annotations capture key decision points (e.g., policy matched with 92% confidence). Subsegments measure external service calls (Textract, Bedrock) separately from Lambda execution time.

Performance insights identify slowest agents and database queries. Cold start impacts are measured and optimized through provisioned concurrency.

### 8.3 Logging Strategy

Structured logging using JSON format enables powerful log analysis. Each log entry includes timestamp, severity level (DEBUG, INFO, WARNING, ERROR), correlationId (links all logs for single analysis), userId (anonymized in production), agent name, and event-specific data.

Sensitive data (PII, financial details) is automatically redacted from logs. Logs are retained for 7 days in CloudWatch, then archived to S3 Glacier for 1 year.

---

## 9. Deployment Architecture

### 9.1 Infrastructure as Code

Entire infrastructure defined in CloudFormation templates for reproducibility. Separate stacks for networking (VPC, subnets), compute (Lambda, API Gateway), data (databases, S3), and monitoring (CloudWatch, X-Ray).

Stack parameters enable environment-specific configuration (dev, staging, production). Resource tagging ensures cost tracking by project, environment, and team.

### 9.2 Multi-Environment Strategy

**Development Environment:**

Smaller instance sizes to reduce costs. Relaxed rate limits for testing. Synthetic test data pre-loaded. Direct Lambda function invocation for rapid iteration.

**Staging Environment:**

Production-identical configuration for realistic testing. Blue-green deployment testing. Load testing and security scanning. Integration with external services (SMS, email) in sandbox mode.

**Production Environment:**

High availability across multiple availability zones. Auto-scaling enabled for all compute resources. Enhanced monitoring and alerting. Database backups every 6 hours with 30-day retention.

### 9.3 CI/CD Pipeline

**Source Control:** Git with feature branch workflow. Pull requests require code review and automated tests before merge.

**Build Stage:** Install dependencies, run linters (ESLint, Pylint), execute unit tests with coverage >80%, build Lambda deployment packages, and generate CloudFormation changeset.

**Test Stage:** Deploy to staging environment, run integration tests, execute end-to-end test scenarios, and perform security scanning (dependency vulnerabilities, secrets detection).

**Deploy Stage:** Deploy to production with blue-green strategy, run smoke tests on new version, gradually shift traffic (10%, 50%, 100%), and automatically rollback if error rate increases.

Deployment frequency: Multiple times per day for bug fixes, weekly for new features.

---

## 10. Testing Strategy

### 10.1 Unit Testing

Each agent has comprehensive unit tests covering happy paths, edge cases, error conditions, and boundary values. Mock external services (Textract, Bedrock) to ensure fast, deterministic tests. Target: 80%+ code coverage.

Example test scenarios: PDF with perfect quality vs. low-quality scanned image, single rejection reason vs. multiple reasons, policy with simple rules vs. complex dependencies, user profile meeting all requirements vs. failing multiple criteria.

### 10.2 Integration Testing

End-to-end tests validate complete workflow from document upload to result delivery. Real documents from beta testers provide diverse test cases. Tests verify data consistency across agents, correct policy version retrieval, accurate compliance scoring, and multilingual output quality.

Automated regression testing runs before each deployment to catch breaking changes.

### 10.3 Load Testing

Simulates production traffic patterns using Locust or AWS Distributed Load Testing. Test scenarios: 100 concurrent users (typical weekday), 1000 concurrent users (peak times), 5000 concurrent users (post-marketing campaign), and sustained 10,000 analyses per day.

Success criteria: 95% of requests complete within 15 seconds, error rate below 1%, database and API Gateway scale automatically, no memory leaks or resource exhaustion.

### 10.4 User Acceptance Testing

Beta testing with 50+ real users from diverse backgrounds. A/B testing for UI variations (compliance score display, action plan formatting). Feedback collection through in-app surveys and user interviews. Usability testing focuses on first-time user experience without instructions.

---

## 11. Cost Optimization

### 11.1 Cost Breakdown (per 1000 analyses)

**AWS Textract:** 1000 pages at $1.50 per 1000 pages = $1.50

**Amazon Bedrock:** Approximately 2M input tokens and 500K output tokens. Claude Sonnet pricing at $3 per 1M input tokens and $15 per 1M output tokens = $6 + $7.50 = $13.50

**Lambda Functions:** 6 agents × 1000 invocations × 15 seconds × 2GB memory = $3.00

**DynamoDB:** 1000 writes, 5000 reads = $0.0015

**S3 Storage:** 1000 uploads at 10MB average = $0.23

**OpenSearch:** Prorated instance cost = $0.0026

**API Gateway:** 6000 requests (1 upload + 5 polling) = $0.006

**Total per 1000 analyses:** ~$18.23

**Cost per single analysis:** $0.018 (approximately ₹1.52 at ₹83 per USD)

### 11.2 Optimization Strategies

**Caching:** Policy lookups cached for 1 hour reduces OpenSearch queries by estimated 80%. Frequently accessed policies stored in DynamoDB for faster retrieval.

**Batching:** When multiple users have similar rejection reasons, shared policy retrieval and rule analysis reduces redundant processing.

**Reserved Capacity:** Lambda provisioned concurrency for core agents eliminates cold start latency while reducing per-invocation costs.

**Data Lifecycle:** Documents moved to S3 Infrequent Access after 7 days (40% cost reduction). Archived analyses moved to Glacier after 30 days (80% cost reduction).

**Right-Sizing:** OpenSearch cluster analyzed monthly for optimization opportunities. DynamoDB auto-scaling prevents over-provisioning. Lambda memory allocation tuned based on CloudWatch metrics.

---

## 12. Hackathon-Specific Considerations

### 12.1 Demo Script (5 minutes)

**Minute 1 - The Hook:**

Present Priya's story: 22-year-old engineering student, education loan rejected, received generic email saying "application does not meet criteria." Show her frustrated, confused, not knowing why. Display actual rejection email on screen.

**Minute 2 - The Problem:**

Share statistics: 60% of Indian loan applications rejected, 73% reapply with same mistakes, millions excluded from financial system. Emphasize language barriers and jargon. State that this isn't just inconvenience—it's systemic exclusion affecting economic mobility.

**Minute 3 - The Solution:**

Live demo of Nyay. Upload Priya's rejection PDF. Show 15-second processing with real-time progress updates. Reveal results dashboard with visual compliance score, explain credit score gap in simple Hindi, display action plan with specific steps.

**Minute 4 - The Technology:**

Brief architecture overview highlighting multi-agent AI system, AWS Bedrock with Claude Sonnet, 12 Indian languages supported, graph database for policy relationships, and privacy-first design with 30-day auto-delete.

**Minute 5 - The Vision:**

Show alternative schemes Priya qualifies for immediately. Display auto-generated appeal letter. Share roadmap: partnerships with banks for pre-application checking, integration with government scholarship portals, voice-first interface for rural India. End with impact projection: helping 1 million Indians understand and overcome rejections annually.

### 12.2 Backup Strategies

**If Live Demo Fails:**

Pre-recorded video demonstrating same workflow, professionally edited with voiceover. Screenshots of each stage saved locally for manual progression through story. Three test cases prepared with known results (loan, insurance, scholarship rejections).

**If Audience Questions Arise:**

Prepared responses for common concerns about accuracy, privacy, scalability, and business model. Reference specific technical choices with rationale. Have cost analysis and user testimonials ready.

**If Technical Questions Get Deep:**

Architecture diagram printouts available for distribution. Code snippets prepared for key algorithms (compliance scoring, semantic search). Database schema examples ready to share.

### 12.3 Judges' Questions - Prepared Responses

**Q: How do you ensure policy database accuracy?**

A: Three-layer approach: automated web scraping from official sources weekly, manual validation by domain experts for top 50 institutions, and crowdsourced corrections where users can flag outdated policies. We maintain policy versioning with effective dates to ensure historical accuracy—analyzing a February rejection uses February policies, not current ones.

**Q: What about languages beyond your initial 12?**

A: Claude Sonnet has strong multilingual capabilities across 95+ languages. We initially focused on 12 major Indian languages where we could validate translation quality with native speakers. Post-hackathon, we'll expand to regional dialects and use community feedback for continuous improvement. Amazon Translate serves as fallback for unsupported languages.

**Q: How do you handle ambiguous or vague rejection reasons?**

A: We assign confidence scores to every interpretation. Below 70% confidence, we present multiple possible explanations ranked by likelihood and ask users to select which sounds most accurate. We also flag these cases for human expert review in our paid tier. Even with ambiguity, we provide general guidance on common rejection factors.

**Q: Can this scale to millions of users?**

A: Absolutely. Our serverless architecture on AWS Lambda scales automatically. We've load-tested to 1000 concurrent users with sub-15-second latency. Each agent scales independently. OpenSearch and Neptune can handle millions of policies. Bottleneck would be Bedrock API rate limits, but we can request quota increases and implement intelligent caching. Cost scales linearly at ₹1.52 per analysis.

**Q: Privacy concerns with sensitive financial documents?**

A: We take privacy extremely seriously with three-layer protection. First, end-to-end encryption for all data in transit and at rest using AWS KMS. Second, automatic document deletion after 30 days—users get notification and can download before deletion. Third, user-controlled data export and account deletion anytime. We're compliant with DPDPA 2023 and IT Act 2000. Importantly, we never share data with third parties or use it for marketing.

**Q: What's your go-to-market strategy?**

A: Three-pronged approach. B2C freemium model: free basic analysis, ₹99 for premium features (unlimited queries, expert review). B2B partnerships with banks and NBFCs who want to improve customer experience and reduce repeat applications. B2G integration with government scholarship portals and financial inclusion programs. NGO partnerships for subsidized access in underserved communities.

**Q: How does this improve upon just asking ChatGPT?**

A: General LLMs lack three critical capabilities we provide. First, specialized policy database with 1000+ institutional rules—ChatGPT doesn't know specific SBI loan requirements. Second, multi-agent architecture where each agent has deep expertise in its domain (document parsing, compliance analysis, regional languages). Third, actionable outputs: specific action plans, appeal letters, alternative scheme discovery. ChatGPT gives generic advice; Nyay provides personalized remediation strategies.

**Q: What if users game the system by lying about their profile?**

A: Our system is designed to help, not gatekeep. If users provide inaccurate data, they'll get recommendations that don't actually improve their chances—self-correcting problem. However, we do implement sanity checks: income must match rough location-based averages, credit score consistency with stated financial history, age alignment with employment tenure. For appeal letter generation, we emphasize honesty and verify claims where possible.

---

## 13. Future Roadmap (Post-Hackathon)

### Phase 1 (Months 1-3): Beta Expansion

Increase policy database to 200 institutions covering 95% of market. Launch mobile apps for iOS and Android. Implement user feedback loop for continuous AI improvement. Partnership discussions with 5 major banks.

### Phase 2 (Months 4-6): Advanced Features

Pre-application checker: Upload documents before submitting to predict approval probability. Credit score simulator: See how different actions impact score over time. Community forum: Connect users who overcame similar rejections. Expert marketplace: Optional paid review by retired loan officers, CAs.

### Phase 3 (Months 7-12): Scale & Integration

Government portal integration for scholarship auto-analysis. Voice-first interface optimization for rural users with low literacy. Regional language expansion to 20+ languages including dialects. Partnerships with 50+ NBFCs and fintech lenders. Launch B2B white-label solution.

### Long-term Vision

Become India's default platform for financial rejection analysis and remediation. Reduce national loan rejection rate by 20% through pre-application guidance. Process 10 million analyses annually. Advocacy for policy transparency—working with regulators to mandate structured rejection reasons.

---

**Document Status:** Final Draft for Hackathon Submission  
**Last Updated:** February 15, 2026  
**Primary Author:** [Your Name]  
**Contributors:** [Team Members]  
**Review Status:** Team Approved

---

## Appendix: Key Differentiators for Judges

**Technical Innovation:**

Multi-agent architecture (not single prompt), graph database for rule dependencies, semantic policy search with vector embeddings, and real-time WebSocket updates.

**Social Impact:**

Addresses financial exclusion affecting 500M+ Indians, 12 language support for accessibility, voice interface for low-literacy users, and focus on underserved communities.

**Practical Viability:**

Cost-effective at ₹1.52 per analysis, clear revenue model (freemium + B2B), AWS-native for enterprise scalability, and partnerships already identified.

**User-Centric Design:**

15-second processing time, visual compliance scoring, culturally adapted explanations, and actionable remediation plans.

**AWS Technology Showcase:**

Bedrock (Claude Sonnet), Textract, Lambda, Step Functions, OpenSearch, Neptune, DynamoDB, S3, API Gateway—comprehensive AWS stack utilization demonstrating deep platform knowledge.
