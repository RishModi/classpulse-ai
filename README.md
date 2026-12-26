# ClassPulse AI 📚🤖
### Your Personal Academic Intelligence System

**Never miss an assignment. Never forget a deadline. Understand every subject with AI.**

---

## 1. Project Overview

ClassPulse AI is an AI-powered academic management and learning assistant designed to simplify how students manage their academic responsibilities and study.

It integrates Google Classroom, WhatsApp, cloud storage and Generative AI into one unified platform.

The system automatically monitors academic announcements, assignments and course materials, notifies students about new work, tracks pending tasks, sends deadline reminders and provides an intelligent AI tutor that can explain academic concepts directly from a student's own study materials.

Students can interact with ClassPulse AI through WhatsApp or a dedicated web dashboard.

Unlike ordinary notification bots, ClassPulse AI doesn't stop at informing students about academic work. It helps them understand, organize and complete it.

**The central idea: Transform academic information into actionable tasks and personalized learning assistance.**

---

## 2. Core Objectives

- Automate academic announcement monitoring.
- Ensure students never miss important assignments or deadlines.
- Provide intelligent reminders for pending academic work.
- Allow students to search their academic history using natural language.
- Use AI to understand and summarize academic announcements.
- Enable students to learn directly from their Google Classroom materials.
- Provide accurate, source-referenced AI explanations.
- Build a multi-user platform where every student has a separate, secure academic workspace.
- Provide both WhatsApp-based interaction and a comprehensive web dashboard.

---

# 3. Major Features

## A. Smart Google Classroom Integration

Connect a student's Google account and retrieve authorized academic information.

Features:
- Google OAuth 2.0 authentication.
- Google Classroom course discovery.
- Automatic announcement synchronization.
- Assignment and coursework retrieval.
- Assignment submission-status retrieval where available.
- Classroom material discovery.
- Google Drive integration for accessing authorized documents.
- Periodic synchronization to detect new or updated information.
- Multiple course and subject management.

The system will maintain an organized academic record for every connected student.

## B. Intelligent WhatsApp Notifications

WhatsApp will act as the primary notification and conversational interface.

Whenever new academic work arrives, ClassPulse AI will send a notification containing:

- Course and subject name.
- Announcement or assignment title.
- Teacher's instructions.
- Important dates and deadlines.
- AI-generated summary.
- Priority classification.
- Link to the original Classroom item.

Example:

**New Assignment Received!**

Subject: Database Management Systems  
Topic: Database Normalization  
Deadline: 29 December

AI Summary: Complete the normalization exercises covering 1NF, 2NF and 3NF.

## C. Smart Assignment and Deadline Management

ClassPulse AI will maintain a centralized assignment tracker.

Every assignment can have a status:

- New
- Pending
- In Progress
- Completed
- Overdue

Features:
- Automatic assignment tracking.
- Deadline extraction.
- Upcoming deadline notifications.
- Configurable reminder schedules.
- Overdue assignment alerts.
- Pending-work summaries.
- Assignment status updates through WhatsApp or dashboard.
- Automatic reminder cancellation when work is completed.
- Detection of changed deadlines and updated instructions.

## D. Conversational Academic Search

Students can ask ClassPulse AI questions about their academic information in natural language.

Example queries:

- Did any new assignment arrive today?
- Has my Java teacher posted anything?
- Are there any new DBMS announcements?
- What assignments are pending?
- Which assignment has the nearest deadline?
- Did the teacher change the submission date?
- Show me all announcements from last week.
- Did any new study material get uploaded?

The AI will search the student's own academic database and return relevant results.

## E. AI Announcement Intelligence

Every new announcement can be analyzed using Generative AI.

Capabilities:

- Automatic announcement summarization.
- Identification of important instructions.
- Assignment and task detection.
- Deadline and date extraction.
- Subject identification.
- Priority classification.
- Duplicate announcement detection.
- Important-information extraction.
- Detection of changes in existing announcements.
- Multilingual summaries.

The AI will convert lengthy announcements into concise, actionable information.

## F. AI Study Assistant — Learn From Your Classroom

One of the most important features of ClassPulse AI.

Students will be able to ask the AI to explain any topic using their own Google Classroom study materials.

Example:

Student: "Explain normalization in DBMS using my notes."

ClassPulse AI will:

1. Identify the student's question and subject.
2. Search connected Google Classroom materials.
3. Retrieve relevant PDFs, documents and other supported files.
4. Extract and process the document content.
5. Find the most relevant sections using semantic search.
6. Send the retrieved content to Gemini.
7. Generate an understandable explanation.
8. Provide references to the original study materials.

Supported learning capabilities:

- Explain concepts step by step.
- Simplify difficult topics.
- Provide examples.
- Explain topics in Hindi or English.
- Generate short revision notes.
- Create practice questions.
- Conduct topic-based quizzes.
- Compare two concepts.
- Explain specific sections of uploaded PDFs.
- Summarize entire chapters.
- Answer follow-up questions using conversational context.

## G. SourceTrace AI — Transparent AI Citations

Every document-based explanation should identify where the information came from.

For example:

**Sources used:**

- DBMS Unit 2 Notes.pdf — Pages 12–15.
- Normalization Assignment.pdf — Question 3.

Students should be able to access the original material through available document links.

The AI will distinguish between:

- Information directly supported by classroom materials.
- Additional explanations provided using general knowledge.
- Information that could not be found in the connected materials.

This helps prevent fabricated citations and makes AI-generated answers more trustworthy.

## H. Document Intelligence and RAG

ClassPulse AI will implement Retrieval-Augmented Generation (RAG).

The document-processing pipeline:

1. Discover authorized Classroom materials.
2. Retrieve accessible documents using Google Drive APIs.
3. Extract text from supported file formats.
4. Preserve metadata such as filenames, page numbers and course information.
5. Divide documents into smaller text chunks.
6. Generate vector embeddings.
7. Store chunks and embeddings in a searchable vector database.
8. Retrieve relevant chunks when students ask questions.
9. Generate answers using Gemini with the retrieved context.
10. Attach source references to the response.

Document indexing will be reusable, so unchanged documents do not need to be processed repeatedly.

Supported formats will depend on the available extraction tools and Google API permissions.

## I. Daily Academic Digest

Students can receive a consolidated daily academic summary.

It can include:

- New announcements.
- Newly posted assignments.
- Pending tasks.
- Upcoming deadlines.
- Overdue work.
- Important teacher instructions.
- Recently uploaded study materials.

Students will be able to customize their notification preferences.

## J. Multilingual AI Assistant

ClassPulse AI will support natural-language interaction in multiple languages.

Initial languages:
- English
- Hindi

Future possibilities:
- Voice-based questions.
- Spoken explanations.
- Audio summaries.
- Speech-to-text interaction.

## K. Academic Intelligence and Insights

The platform can analyze a student's academic activity and present useful observations.

Examples:
- Number of pending assignments.
- Upcoming workload.
- Subjects with the most pending work.
- Weekly academic activity.
- Potential deadline conflicts.
- Assignment completion trends.

Insights will be based on actual recorded academic information rather than unsupported predictions about student performance.

---

# 4. Web Dashboard

In addition to WhatsApp, ClassPulse AI will have a dedicated React-based web application.

### Dashboard Modules

**1. Overview Dashboard**
- Total courses.
- New announcements.
- Pending assignments.
- Completed assignments.
- Upcoming deadlines.
- Recent academic activity.

**2. Announcements**
- Centralized announcement feed.
- Search and filters.
- AI-generated summaries.
- Original Classroom links.
- Priority indicators.

**3. Assignment Manager**
- All assignments.
- Subject-wise filtering.
- Deadline tracking.
- Assignment status management.
- Reminder settings.

**4. Academic Calendar**
- Assignment deadlines.
- Upcoming academic events.
- Important dates.
- Calendar integration where supported.

**5. Document Library**
- Connected academic materials.
- Course-wise organization.
- Document search.
- Processing/indexing status.
- Source-linked AI answers.

**6. AI Study Assistant**
- Conversational AI interface.
- Document-based question answering.
- Source citations.
- Revision notes.
- Practice questions.
- Multilingual explanations.

**7. Analytics and Insights**
- Academic activity overview.
- Assignment completion statistics.
- Upcoming workload.
- Subject-wise insights.

**8. Account and Integration Settings**
- Google account connection.
- WhatsApp number verification.
- Notification preferences.
- Language settings.
- Privacy controls.
- Disconnect and data deletion options.

---

# 5. WhatsApp AI Assistant Commands

Students will interact with the system naturally rather than memorizing commands.

Examples:

| Student message | ClassPulse response |
|---|---|
| Any new work today? | Shows new assignments and announcements. |
| Pending assignments? | Lists incomplete assignments. |
| Explain normalization. | Teaches from relevant study materials. |
| Summarize Unit 2. | Creates a chapter summary. |
| Quiz me on Java. | Generates a practice quiz. |
| My next deadline? | Finds the nearest upcoming deadline. |
| Any new DBMS notes? | Searches newly uploaded materials. |
| Explain in Hindi. | Provides a Hindi explanation. |
| Mark assignment complete. | Updates the student's tracked status. |
| Give today's summary. | Generates a daily academic digest. |

---

# 6. System Architecture

ClassPulse AI will initially use a **modular monolithic architecture** to keep development manageable while maintaining clear separation between components.

### Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js + Vite |
| Styling | Tailwind CSS |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB Atlas |
| ODM | Mongoose |
| Authentication | Google OAuth 2.0 |
| Academic Integration | Google Classroom API |
| Document Integration | Google Drive API |
| AI Engine | Google Gemini API |
| Messaging | WhatsApp Business Cloud API |
| Embeddings | Gemini embedding model |
| Vector Search | MongoDB Atlas Vector Search |
| PDF Processing | PDF parsing libraries |
| Background Jobs | BullMQ + Redis |
| Version Control | Git + GitHub |
| Deployment | Vercel + Render or equivalent |

### High-Level Data Flow

Google Classroom → Backend Synchronization → AI Processing → MongoDB → Notification Scheduler → WhatsApp

Student Question → WhatsApp Webhook → Backend → AI Orchestrator → Academic Database / Vector Search → Gemini → WhatsApp Response

Web Dashboard → Backend APIs → Shared Academic Database and AI Services

Both interfaces will use the same backend services and student data.

---

# 7. Backend Modules

The backend will be divided into independent logical modules:

- Authentication Module
- User Management Module
- Google Integration Module
- Classroom Synchronization Module
- WhatsApp Integration Module
- Announcement Intelligence Module
- Assignment Management Module
- Deadline and Reminder Module
- Document Processing Module
- Vector Search Module
- AI Orchestration Module
- Conversational Assistant Module
- Notification Management Module
- Analytics Module

Each module will have a clearly defined responsibility and communicate through internal services and APIs.

---

# 8. Database Design

MongoDB will store the platform's information.

Proposed collections:

| Collection | Purpose |
|---|---|
| users | Student profiles |
| connections | Google and WhatsApp connections |
| courses | Connected Classroom courses |
| announcements | Retrieved announcements |
| assignments | Assignment records and status |
| documents | Document metadata |
| documentChunks | Extracted text and embeddings |
| conversations | AI conversation history |
| notifications | Sent and scheduled notifications |
| aiInsights | Generated academic insights |
| syncStates | Synchronization history |

All student academic records will be associated with the correct user account to maintain strict data isolation.

---

# 9. Security and Reliability

Security will be considered throughout development.

Important safeguards:

- Secure Google OAuth authentication.
- Minimum necessary Google API permissions.
- Encrypted storage of sensitive tokens.
- No API secrets in frontend code.
- User-level database access restrictions.
- Webhook verification.
- Input validation.
- Rate limiting.
- Retry mechanisms for failed background jobs.
- Duplicate notification prevention.
- Secure document access.
- User-controlled account disconnection.
- Data deletion and privacy controls.

WhatsApp messaging will follow Meta's opt-in, template and messaging-window requirements.

Google Classroom synchronization will initially use periodic polling where appropriate, rather than promising instant updates for every change.

---

# 10. Development Roadmap

The project will be developed in the following phases.

| Phase | Development |
|---|---|
| 01 | Environment setup and project initialization |
| 02 | Node.js and Express backend foundation |
| 03 | MongoDB connection and database models |
| 04 | Google OAuth authentication |
| 05 | Google Classroom integration |
| 06 | Google Drive and document retrieval |
| 07 | WhatsApp Cloud API integration |
| 08 | Gemini AI integration |
| 09 | Announcement summarization and classification |
| 10 | Assignment and deadline extraction |
| 11 | Notification and reminder automation |
| 12 | Document processing and RAG |
| 13 | SourceTrace AI and document citations |
| 14 | Conversational AI study assistant |
| 15 | Academic search and daily digest |
| 16 | Backend testing and integration |
| 17 | React frontend development |
| 18 | Dashboard and feature integration |
| 19 | Deployment and production configuration |
| 20 | Documentation and portfolio presentation |

Each phase will be implemented, executed and tested before moving to the next.

---

# 11. Project Goals

ClassPulse AI aims to demonstrate practical knowledge of:

- Full-stack web development.
- REST API development.
- Database architecture.
- OAuth 2.0 and third-party integrations.
- Webhook-based communication.
- Background job processing.
- Generative AI integration.
- Prompt engineering and structured AI outputs.
- Retrieval-Augmented Generation (RAG).
- Vector embeddings and semantic search.
- Document processing.
- Automation and notification systems.
- Multi-user application security.
- Deployment and production configuration.

---

# 12. Future Scope

Potential future extensions:

- Gmail integration for academic emails.
- Google Calendar synchronization.
- Additional learning-management-system integrations.
- University ERP integration where APIs are available.
- Advanced voice-based tutoring.
- More language support.
- Intelligent timetable assistance.
- Study planning based on syllabus and deadlines.
- Additional messaging platforms.

These will be considered after the core product is stable.

---

# 13. Final Vision

ClassPulse AI is designed to become more than an academic notification system.

It will be a student's personal academic intelligence platform: monitoring classroom activity, organizing assignments, tracking deadlines, retrieving learning resources and acting as an AI tutor that understands the student's own academic materials.

**From receiving an assignment to understanding the subject — ClassPulse AI brings the entire academic journey together.**

### Project Identity

**Project Name:** ClassPulse AI  
**Category:** AI-powered EdTech / Full-Stack Application  
**Primary Interfaces:** WhatsApp AI Assistant + Web Dashboard  
**Architecture:** Multi-user, modular backend  
**Core AI Technology:** Gemini + Retrieval-Augmented Generation  
**Primary Integration:** Google Classroom and WhatsApp

**Tagline: Your Classroom. Your Deadlines. Your AI.**