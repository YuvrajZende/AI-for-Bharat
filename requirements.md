# Requirements Document: Nyay (न्याय)
## Justice Through Clarity - AI-Powered Rejection Analysis System
 
**Team:** Stellar

---

## 1. Executive Summary

Nyay is a multi-agent AI system that transforms opaque rejection notices (loans, insurance, scholarships, government benefits) into clear, actionable guidance. By reverse-engineering institutional decision logic and providing personalized remediation strategies, Nyay addresses financial exclusion affecting millions of Indians.

**Target Impact:** Enable 60%+ successful reapplications by providing clarity, compliance gap analysis, and actionable recommendations in regional languages.

---

## 2. Problem Statement

### 2.1 Current Challenges

**Opacity in Rejections:**
- Generic rejection messages: "Application does not meet criteria"
- No structured breakdown of specific deficiencies
- Technical jargon inaccessible to average users
- Language barriers (English notices for non-English speakers)

**Consequences:**
- **Financial Exclusion:** 60%+ loan rejection rate with no guidance (RBI reports)
- **Repeated Failures:** 70%+ reapply with identical mistakes
- **Lost Opportunities:** Eligible applicants miss alternative schemes
- **Trust Erosion:** Distrust in formal financial systems
- **Economic Impact:** MSMEs unable to access credit due to fixable gaps

### 2.2 Affected Domains

1. **Banking & NBFC Lending** - Personal loans, home loans, business credit
2. **Insurance** - Claim rejections, policy denials
3. **Government Schemes** - Scholarships, subsidies, welfare programs
4. **Education** - Admission rejections, financial aid denials

### 2.3 User Personas

**Persona 1: Rural Entrepreneur (Rajesh)**
- Age: 35, runs small dairy business
- Needs: MUDRA loan for expansion
- Challenge: Credit score issues, incomplete KYC, unfamiliar with banking jargon
- Language: Hindi primary, limited English

**Persona 2: Urban Student (Priya)**
- Age: 22, pursuing engineering
- Needs: Education loan for masters abroad
- Challenge: Co-applicant income documentation issues
- Language: English comfortable, prefers Hindi for complex topics

**Persona 3: Insurance Claimant (Lakshmi)**
- Age: 45, filed health insurance claim
- Challenge: Claim rejected for "non-disclosure," doesn't understand what she didn't disclose
- Language: Tamil primary, no English

---

## 3. Functional Requirements

### 3.1 Core Capabilities

#### FR-1: Multi-Format Document Ingestion

**Priority:** MUST HAVE

- **FR-1.1:** Accept rejection documents in PDF, JPEG, PNG formats
- **FR-1.2:** Support email forwarding to dedicated address (nyay@domain.com)
- **FR-1.3:** Accept SMS text paste for mobile-first users
- **FR-1.4:** Process scanned documents with handwritten annotations
- **FR-1.5:** Support voice note upload in Hindi, English, Tamil, Bengali, Marathi (min 5 languages)
- **FR-1.6:** Handle documents up to 10MB in size
- **FR-1.7:** Extract text with 95%+ accuracy (OCR quality threshold)

**Acceptance Criteria:**
- System processes 95%+ of submitted documents without manual intervention
- Processing time < 15 seconds per document
- Maintains audit trail of all uploaded documents

#### FR-2: Policy Rule Intelligence

**Priority:** MUST HAVE

- **FR-2.1:** Maintain structured database of policies for:
  - Top 20 banks/NBFCs (SBI, HDFC, ICICI, etc.)
  - Top 10 insurance providers (LIC, HDFC Life, etc.)
  - Central government schemes (PM-KISAN, MUDRA, Scholarships)
  - State-specific schemes (Maharashtra, Karnataka, Tamil Nadu initially)
- **FR-2.2:** Automatically extract policy criteria from official documents
- **FR-2.3:** Version control policies with effective dates
- **FR-2.4:** Build rule graph showing dependencies (e.g., "Credit score > 700 OR collateral required")
- **FR-2.5:** Update policy database weekly via automated scraping

**Acceptance Criteria:**
- Database covers 80%+ of common rejection scenarios
- Policy extraction accuracy > 90% when validated against source
- System flags when policy version may have changed since rejection date

#### FR-3: Compliance Gap Analysis

**Priority:** MUST HAVE

- **FR-3.1:** Compare applicant data against policy requirements
- **FR-3.2:** Identify specific violations/missing criteria
- **FR-3.3:** Categorize gaps by severity (Critical, Major, Minor)
- **FR-3.4:** Calculate "compliance score" (0-100%)
- **FR-3.5:** Highlight which requirements are satisfied vs. failed

**Acceptance Criteria:**
- Identifies 90%+ of actual rejection reasons when compared to institutional feedback
- Provides specific requirement references (e.g., "RBI Master Direction Section 3.2")

#### FR-4: Explainability Generation

**Priority:** MUST HAVE

- **FR-4.1:** Generate plain-language explanation of rejection
- **FR-4.2:** Use ELI5 (Explain Like I'm Five) approach for complex financial jargon
- **FR-4.3:** Provide visual breakdown (charts/graphs) of gaps
- **FR-4.4:** Support 12+ Indian languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu)
- **FR-4.5:** Adjust tone based on domain (empathetic for insurance, formal for banking)
- **FR-4.6:** Readability score target: Grade 6-8 level

**Acceptance Criteria:**
- 85%+ users report understanding explanation on first read (user survey)
- Translation accuracy validated by native speakers
- Visual elements render correctly on mobile screens

#### FR-5: Remediation Strategy

**Priority:** MUST HAVE

- **FR-5.1:** Provide prioritized action items (immediate, short-term, long-term)
- **FR-5.2:** Include specific document checklists with templates
- **FR-5.3:** Estimate timeline for reapplication readiness
- **FR-5.4:** Calculate probability of approval after fixes (confidence score)
- **FR-5.5:** Generate professional appeal letter draft
- **FR-5.6:** Suggest alternative schemes/products user qualifies for

**Acceptance Criteria:**
- Provides 3-5 concrete action items per rejection
- Appeal letter includes specific policy references
- Alternative suggestions are actually accessible to user (location/eligibility matched)

#### FR-6: Alternative Opportunity Discovery

**Priority:** SHOULD HAVE

- **FR-6.1:** Cross-reference government scheme databases
- **FR-6.2:** Identify fintech alternatives (BNPL, micro-credit)
- **FR-6.3:** Match user profile to CSR programs
- **FR-6.4:** Rank alternatives by eligibility fit

**Acceptance Criteria:**
- Suggests 2-5 relevant alternatives per rejection
- Alternatives have 70%+ eligibility match based on user data

### 3.2 User Interface Requirements

#### FR-7: Web Dashboard

**Priority:** MUST HAVE

- **FR-7.1:** Responsive design (mobile-first, works on 320px+ screens)
- **FR-7.2:** Upload interface with drag-and-drop
- **FR-7.3:** Real-time processing progress indicator
- **FR-7.4:** Results dashboard with tabbed sections:
  - Overview (summary)
  - Detailed Analysis
  - Action Plan
  - Appeal Letter Generator
  - Alternatives
- **FR-7.5:** Download results as PDF
- **FR-7.6:** Share results via WhatsApp/Email
- **FR-7.7:** Dark mode support

**Acceptance Criteria:**
- Page load time < 3 seconds on 3G connection
- Passes WCAG 2.1 AA accessibility standards
- Works on Chrome, Firefox, Safari (mobile & desktop)

#### FR-8: Voice Interface

**Priority:** SHOULD HAVE

- **FR-8.1:** Voice input for rejection details (speech-to-text)
- **FR-8.2:** Voice output for explanation (text-to-speech)
- **FR-8.3:** Support conversation flow: "Tell me more about requirement 3"

**Acceptance Criteria:**
- Speech recognition accuracy > 85% for Indian English and Hindi
- Voice output sounds natural (not robotic)

### 3.3 Data & Privacy Requirements

#### FR-9: Security & Compliance

**Priority:** MUST HAVE

- **FR-9.1:** End-to-end encryption for document uploads
- **FR-9.2:** User authentication via OTP (phone/email)
- **FR-9.3:** No storage of sensitive documents beyond 30 days (auto-delete)
- **FR-9.4:** Anonymize data for analytics (PII removed)
- **FR-9.5:** Compliance with IT Act 2000, DPDPA 2023 (India Data Protection)
- **FR-9.6:** Audit logging for all document access

**Acceptance Criteria:**
- Zero data breaches during hackathon demo
- Pass security review checklist
- User consent captured before processing

#### FR-10: Data Management

**Priority:** MUST HAVE

- **FR-10.1:** Store user profile data (income, credit score, location) securely
- **FR-10.2:** Maintain history of past analyses for logged-in users
- **FR-10.3:** Export user data on request (data portability)
- **FR-10.4:** Allow users to delete their account and all associated data

---

## 4. Non-Functional Requirements

### 4.1 Performance

**NFR-1: Response Time**
- Document processing: < 15 seconds (90th percentile)
- Dashboard page load: < 3 seconds
- API response time: < 2 seconds

**NFR-2: Throughput**
- Support 1000 concurrent users
- Process 10,000 documents/day

**NFR-3: Availability**
- 99.5% uptime during demo period
- Graceful degradation if AI service is slow (show cached results)

### 4.2 Scalability

**NFR-4:** Horizontal scaling via AWS Lambda (serverless)  
**NFR-5:** Database can handle 1M+ policy rules  
**NFR-6:** Storage scales to 100GB+ documents

### 4.3 Usability

**NFR-7:** First-time users complete flow without instructions (90%+ success rate)  
**NFR-8:** Mobile-friendly (70%+ traffic expected from mobile)  
**NFR-9:** Support for low-bandwidth areas (< 1 Mbps connections)

### 4.4 Reliability

**NFR-10:** AI explanation accuracy validated at 85%+ by domain experts  
**NFR-11:** Fallback to English if regional language translation fails  
**NFR-12:** Retry logic for transient failures (3 attempts with exponential backoff)

### 4.5 Maintainability

**NFR-13:** Modular architecture (agents can be updated independently)  
**NFR-14:** Comprehensive logging for debugging  
**NFR-15:** API versioning for backward compatibility

### 4.6 Localization

**NFR-16:** UI text externalized for easy translation  
**NFR-17:** Date/currency formatting per Indian standards  
**NFR-18:** Support right-to-left languages (Urdu)

---

## 5. Technical Constraints

### 5.1 Platform Constraints
- **Must use AWS services** (per hackathon rules)
- **Must use Amazon Bedrock** for AI capabilities
- **Must deploy as cloud-native application**

### 5.2 Budget Constraints
- Hackathon free tier limits for AWS services
- Cost per analysis target: < ₹5

### 5.3 Time Constraints
- MVP must be demo-ready within 4 days
- Focus on 3-5 core user journeys

### 5.4 Data Constraints
- Initial policy database limited to 50 institutions
- Training data for validation: 100 sample rejections

---

## 6. Assumptions & Dependencies

### 6.1 Assumptions

1. Users have smartphone with camera (for document scanning)
2. Internet connectivity available (even if slow)
3. Rejection notices contain minimum information (institution name, rejection reason)
4. Users willing to provide basic profile data (income, location)

### 6.2 Dependencies

1. **AWS Services Availability:** Bedrock, Textract, Lambda, S3
2. **Third-Party APIs:** Google Translate (fallback), WhatsApp Business API (sharing)
3. **Policy Data Sources:** Public government portals, bank websites (for scraping)
4. **Test Data:** Sample rejection letters from volunteers

---

## 7. Success Criteria (Hackathon Evaluation)

### 7.1 Technical Excellence
- Multi-agent system demonstrably operational
- Handles 3+ document types correctly
- Processes documents in under 15 seconds

### 7.2 Innovation
- Novel approach to policy reverse-engineering
- Multilingual voice interface (differentiator)
- Graph-based rule matching (not just keyword search)

### 7.3 Impact & Scalability
- Clear path to 1M+ users
- Partnerships identified (banks, NGOs, government)
- Unit economics favorable (< ₹5 per analysis)

### 7.4 User Experience
- 85%+ demo audience understands value proposition immediately
- Live demo works flawlessly (or backup video ready)
- Emotional resonance (judges feel the impact)

### 7.5 Completeness
- All core features (FR-1 to FR-5) implemented
- Documentation complete (README, architecture diagrams)
- Code quality (clean, commented, deployable)

---

## 8. Out of Scope (Post-Hackathon Features)

The following are valuable but excluded from MVP to ensure core functionality:

1. **Advanced Features:**
   - Chatbot for follow-up questions
   - Integration with credit bureaus (CIBIL API)
   - Predictive modeling (rejection probability before applying)
   - Community forum for peer support

2. **Extended Coverage:**
   - International policies (focus on India only for MVP)
   - Cryptocurrency/DeFi products
   - Legal document analysis beyond financial domain

3. **Enterprise Features:**
   - White-label solution for banks
   - Admin dashboard for NGOs
   - Bulk processing for agents/consultants

---

## 9. Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| AWS service outage during demo | Low | High | Prepare backup video demo |
| OCR accuracy < 90% | Medium | High | Manual review fallback, use multiple OCR engines |
| Policy database incomplete | High | Medium | Focus on top 10 institutions, clearly state coverage limits |
| Regional language translation errors | Medium | Medium | Native speaker validation, confidence scores |
| User data privacy concerns | Low | High | Transparent privacy policy, optional anonymous mode |
| Complex rejections unresolvable | Medium | Low | Escalate to "human expert needed" category |

---

## 10. Appendix

### 10.1 Sample Test Cases

**Test Case 1: Loan Rejection - Low Credit Score**
- Input: PDF with "Credit score below minimum threshold"
- Expected: Explanation of credit score impact, steps to improve (dispute errors, reduce utilization), timeline (3-6 months)

**Test Case 2: Insurance Claim - Missing Documentation**
- Input: Email stating "Claim rejected due to incomplete medical records"
- Expected: Checklist of required documents, template request letter to hospital

**Test Case 3: Scholarship - Income Ceiling Exceeded**
- Input: SMS "Not eligible - family income exceeds limit"
- Expected: Alternative scholarships with higher income limits, merit-based options

### 10.2 Glossary

- **NBFC:** Non-Banking Financial Company
- **KYC:** Know Your Customer (identity verification)
- **DSR:** Debt Service Ratio
- **OCR:** Optical Character Recognition
- **RAG:** Retrieval-Augmented Generation
- **ELI5:** Explain Like I'm Five (simplification technique)
- **DPDPA:** Digital Personal Data Protection Act

### 10.3 References

1. RBI Master Directions on Lending
2. IRDAI Guidelines on Claim Settlement
3. Government of India - National Scholarship Portal documentation
4. AWS Well-Architected Framework
5. WCAG 2.1 Accessibility Guidelines

---

**Document Control:**
- **Author:** Yuvraj Zende
- **Reviewers:** Yuvraj,Nevil,Vinay
- **Next Review:** Post-Hackathon (for production roadmap)
