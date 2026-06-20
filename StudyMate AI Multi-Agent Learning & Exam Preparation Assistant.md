# Product Requirements Document (PRD): StudyMate AI

## 1. Executive Summary
StudyMate AI is an advanced, AI-powered learning assistant designed to help students interact with their personal study materials. By leveraging a multi-agent orchestration framework (Mastra) and Retrieval-Augmented Generation (RAG), the platform transforms static documents (PDFs, PPTs, notes) into interactive learning hubs. The system provides grounded answers, automated quiz generation, and concise revision tools, all secured by enterprise-grade AI guardrails.

## 2. Problem Statement
Students are often overwhelmed by the volume of study materials, including lecture slides, textbooks, and personal notes. Traditional search methods are keyword-based and fail to provide synthesized answers or context-aware study aids. There is a significant gap in tools that can:
*   Provide instant, accurate answers grounded specifically in a student's unique curriculum.
*   Automatically generate active learning tools (quizzes/summaries) from raw notes.
*   Ensure AI safety and data privacy in an educational context.

## 3. Goals & Objectives
*   **Accuracy:** Deliver RAG-based answers with 100% source transparency via citations.
*   **Efficiency:** Reduce the time students spend searching through documents by providing a centralized semantic search interface.
*   **Engagement:** Foster active learning through automated MCQ and quiz generation.
*   **Safety:** Implement robust guardrails to prevent prompt injection and PII leakage.
*   **Scalability:** Build a modular architecture capable of handling high-concurrency document processing.

## 4. Target Users / Stakeholders
*   **University Students:** Primary users needing help with complex course materials and exam prep.
*   **High School Students:** Users seeking simplified explanations and revision notes.
*   **Educators:** Secondary users who may use the tool to generate quizzes from their own lecture notes.
*   **System Administrators:** Responsible for monitoring AI safety and system performance.

## 5. Functional Requirements

### 5.1 Document Management
*   **Material Upload:** Support for PDF, PPT, and raw text notes.
*   **Ingestion Pipeline:** Automatic extraction, semantic chunking, and metadata enrichment.
*   **Storage:** Raw files must be stored in object storage, while processed chunks are vectorized.

### 5.2 AI-Powered Learning Tools
*   **Doubt Solving (RAG):** Natural language interface to ask questions about uploaded materials.
*   **Source Citations:** Every AI response must include specific references/page numbers from the source documents.
*   **Quiz Generation:** Automated creation of MCQs and short-answer questions based on document content.
*   **Revision Notes:** Generation of concise, bulleted summaries focusing on key concepts.
*   **Exam Trend Analysis:** Identification of frequently repeated topics or potential exam questions within question banks.

### 5.3 User Experience & Tracking
*   **Learning Dashboard:** A web-based interface to manage documents and view progress.
*   **History Tracking:** Persistence of previous conversations and generated quizzes.
*   **Analytics:** Visual tracking of learning progress and document coverage.

## 6. Non-Functional Requirements
*   **Performance:** RAG query responses should return within < 3 seconds.
*   **Scalability:** The system must support horizontal scaling of individual agents via the Mastra orchestrator.
*   **Reliability:** 99.9% uptime for the API Gateway and Orchestration layer.
*   **Security:** Mandatory PII masking and prompt injection filtering on all LLM inputs/outputs.

## 7. System Architecture Overview
The system follows a **Multi-Agent Microservices Architecture** coordinated by a central orchestrator.
1.  **Client Layer:** React-based Web Dashboard.
2.  **Security Layer:** API Gateway and Enkrypt AI Guardrails.
3.  **Orchestration Layer:** Mastra Orchestrator managing state and routing to specialized agents.
4.  **Agent Layer:** Specialized agents for Processing, Retrieval, Doubt Solving, Quiz Gen, and Revision.
5.  **Data Layer:** Qdrant (Vectors), PostgreSQL (Relational), and AWS S3 (Objects).

## 8. Tech Stack
*   **Frontend:** React, Next.js, Tailwind CSS, Lucide React.
*   **Orchestration:** Mastra, Python, LangGraph.
*   **AI Security:** Enkrypt AI.
*   **Vector Database:** Qdrant.
*   **Relational Database:** PostgreSQL (with Prisma ORM).
*   **Object Storage:** AWS S3.
*   **LLMs:** OpenAI GPT-4o (Reasoning), Claude 3.5 Sonnet (Quiz Gen), GPT-4o-mini (Summarization).
*   **Infrastructure:** AWS, Kong/Nginx (API Gateway).

## 9. Data Requirements
*   **Vector Data:** High-dimensional embeddings of document chunks stored in Qdrant for semantic retrieval.
*   **Structured Data:** User profiles, document metadata, quiz scores, and conversation logs stored in PostgreSQL.
*   **Unstructured Data:** Original PDF/PPT files stored in S3.
*   **Data Flow:** Documents flow from Frontend -> Doc Agent -> S3/Qdrant. Queries flow from Frontend -> Orchestrator -> Retrieval Agent -> LLM.

## 10. API Specifications (Key Endpoints)
*   `POST /api/v1/ingest`: Uploads a document and triggers the Document Processing Agent.
*   `POST /api/v1/ask`: Submits a student doubt; returns a grounded answer with citations.
*   `GET /api/v1/quiz/generate/{doc_id}`: Triggers the Quiz Gen Agent for a specific document.
*   `GET /api/v1/revision/summarize/{doc_id}`: Triggers the Revision Notes Agent.
*   `GET /api/v1/history`: Retrieves user interaction and learning history.

## 11. Security Requirements
*   **Authentication:** JWT-based user authentication.
*   **AI Guardrails (Enkrypt AI):**
    *   **Input Filtering:** Detect and block prompt injection attacks.
    *   **Output Sanitization:** Mask PII and ensure educational tone.
    *   **Hallucination Check:** Validate LLM responses against retrieved context.

## 12. Deployment & Infrastructure
*   **Cloud Provider:** AWS.
*   **Containerization:** All agents and the orchestrator to be containerized using Docker.
*   **CI/CD:** Automated pipelines for testing agent logic and guardrail configurations.
*   **Monitoring:** Real-time logging of agent latencies and LLM token usage.

## 13. Success Metrics
*   **Answer Accuracy:** > 90% accuracy as rated by student feedback.
*   **User Retention:** Weekly Active Users (WAU) growth.
*   **Engagement:** Average number of quizzes generated per user per month.
*   **Latency:** Mean response time for the Doubt Solving Agent.

## 14. Timeline & Milestones
*   **Phase 1 (MVP):** Document ingestion, Qdrant integration, and basic Doubt Solving Agent (RAG).
*   **Phase 2:** Integration of Enkrypt AI guardrails and Quiz Generation Agent.
*   **Phase 3:** Revision Notes Agent and Exam Trend Analysis features.
*   **Phase 4:** Advanced Analytics Dashboard and multi-modal support (PPT/Images).

## 15. Open Questions & Risks
*   **Cost Management:** High token usage for long document processing; need to implement aggressive caching.
*   **Context Window:** Handling extremely large textbooks that exceed LLM context limits during synthesis.
*   **Multi-modal Content:** Extracting meaningful data from complex diagrams and equations in PDFs.