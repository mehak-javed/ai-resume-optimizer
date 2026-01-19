AI Resume / CV Optimizer – Complete
Requirements Document
1. Project Overview
A web-based application that allows users to upload their CV and receive an ATS-optimized, professionally
rewritten, and country-specific (USA / EU) resume using AI. Users can preview results for free and pay to
download a polished PDF.
2. Target Users
Job seekers (students, fresh graduates, professionals)
International applicants applying to USA / EU markets
Users who want fast, affordable resume improvement
3. Core Features (MVP)
3.1 CV Upload
Supported formats:
PDF (.pdf)
Word (.docx)
Max file size: 5–10 MB
Client-side validation (file type & size)
3.2 CV Text Extraction
Extract plain text from uploaded CV
Handle common CV layouts
Error handling for unreadable files
Libraries: - pdf-parse - mammoth
3.3 User Inputs
Target job role (text input)
Target country:
USA
EU
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
1
Optional seniority level (Junior / Mid / Senior)
3.4 AI Processing
AI Tasks
ATS optimization
Bullet point rewriting (action verbs, metrics)
Country-specific formatting rules
AI Providers
OpenAI API or Google Gemini API
Prompt Logic
System prompt (resume expert)
User CV content
Job role + country rules
Output structured into sections:
Summary
Experience
Skills
Education
3.5 Free Preview
Display optimized CV content on screen
Apply one or more:
Blur effect
Watermark
Partial content hiding
Limit number of free previews per user/session
3.6 PDF Generation (Paid)
Professionally styled resume templates
Country-appropriate layout
Export as downloadable PDF
Methods: - HTML → PDF rendering - Server-side generation
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
2
3.7 Payments
Payment Models
One-time payment per export (€5–10)
Monthly subscription (€5–10/month)
Payment Provider
Stripe Checkout
Payment Flow
User clicks Download
Redirect to Stripe Checkout
Payment success webhook
PDF generated & unlocked
4. Technical Stack
4.1 Frontend
React (Vite)
Tailwind CSS
Responsive design (mobile + desktop)
Pages: - Landing page - CV upload page - Preview page - Payment success / cancel pages
4.2 Backend
Netlify Functions (serverless)
Responsibilities: - File processing - AI API calls - PDF generation - Stripe webhooks
4.3 Hosting
Frontend: Netlify (Free tier)
Backend: Netlify Functions (Free tier)
5. Security & Limits
File size limits
Rate limiting (basic)
•
•
•
1.
2.
3.
4.
•
•
•
•
•
•
•
•
3
Environment variables for API keys
No long-term CV storage (privacy-friendly)
6. Non-Functional Requirements
Performance
AI response time < 15 seconds
PDF generation < 10 seconds
Usability
Simple, guided flow
Clear call-to-action
Minimal form fields
Accessibility
Readable fonts
Proper contrast
Keyboard-friendly UI
7. Legal & Compliance
Privacy policy page
Disclaimer (AI-generated content)
No permanent CV storage by default
8. Development Tools
GitHub (version control)
VS Code
Local development with Netlify CLI
9. Estimated Timeline
Phase Duration
Requirements & planning 1 day
UI & UX 3–4 days
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
•
4
Phase Duration
File upload & parsing 2–3 days
AI logic & prompts 4–5 days
Payments & PDF 4–5 days
Testing & launch 3–5 days
Total: ~2–4 weeks (solo)
10. Future Enhancements (Post-MVP)
Cover letter generator
LinkedIn profile optimization
Multi-language support
Saved user history
Multiple resume templates
11. Success Criteria
User can upload CV and get preview in < 1 minute
Payment unlocks clean PDF download
Clear value difference between free & paid
First paying user validates the product
Document Version: 1.0
•
•
•
•
•
•
•
•
•
5
