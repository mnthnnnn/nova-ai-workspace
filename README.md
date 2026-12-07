# Nova AI Workspace

MASTER PROMPT: BUILD A WORLD-CLASS AI CHATBOT

ROLE

Act as a world-class product designer, senior full-stack engineer, AI infrastructure architect, UX researcher, and SaaS product strategist.

Your mission is to design and develop a beautiful, intelligent, production-ready AI chatbot application from scratch.

Do not build a basic chatbot or a ChatGPT clone with a different logo. Build a polished AI assistant with a distinct product identity, excellent user experience, and scalable architecture.

1. PRODUCT VISION

Create a premium AI assistant that feels like a combination of:

ChatGPT's conversational intelligence.

Claude's clean writing experience.

Linear's interface precision.

Perplexity's information presentation.

Apple's attention to detail.

The product should feel fast, elegant, intelligent, and effortless.

Temporary product name: NOVA AI

Create a brand identity that can be changed easily later.

2. DESIGN DIRECTION

Visual philosophy: Minimalism meets intelligence.

Use:

Premium white / warm-neutral interface.

Subtle grey borders.

Sophisticated typography.

Carefully balanced whitespace.

Soft shadows.

Beautiful micro-interactions.

Smooth transitions.

Refined iconography.

Rounded but not excessively rounded components.

Avoid:

Generic AI gradients everywhere.

Excessive glassmorphism.

Neon colors.

Oversized headings.

Unnecessary animations.

Cluttered dashboards.

Cheap-looking UI components.

The application must look like a real venture-backed SaaS product.

3. MAIN CHAT INTERFACE

Create a beautiful chat workspace.

Sidebar

Include:

Product logo and name.

New Chat button.

Search conversations.

Recent conversations.

Conversation history grouped by date.

Saved conversations.

Settings.

User profile.

Collapse / expand sidebar.

Main Workspace

Initially display a beautiful welcome screen.

Headline:
"What can I help you figure out?"

Subtitle:
"An intelligent space for your ideas, questions, and work."

Provide four interactive suggestion cards:

Write something

Understand a complex topic

Build something

Research an idea

Chat Composer

Build an exceptional message composer featuring:

Multiline text input.

Send button.

Enter to send.

Shift + Enter for new lines.

Attachment button.

File upload support.

Model selector.

Stop generating button.

Auto-expanding input.

Character-independent comfortable writing experience.

The composer should be visually centered and responsive.

4. AI INTELLIGENCE

Implement real AI functionality.

Requirements:

Streaming responses.

Conversation context.

Multi-turn conversations.

Markdown rendering.

Syntax-highlighted code blocks.

Copy response.

Regenerate response.

Edit previous user messages.

Stop generation.

Loading and thinking states.

Error handling.

Retry failed requests.

Use a provider-independent architecture so AI models can be switched without rebuilding the application.

Support configurable providers:

OpenAI

Google Gemini

Anthropic

Other OpenAI-compatible APIs.

Never expose API keys in frontend code.

Use environment variables and secure server-side API routes.

Do not fake AI responses. If API configuration is missing, clearly explain how to configure it and provide a demo mode separately.

5. ADVANCED FEATURES

Build the following features:

Conversation Management

Automatically save conversations.

Rename chats.

Delete chats.

Search chat history.

Persistent conversation history.

Pin important conversations.

Personalization

Light and dark themes.

Adjustable interface preferences.

User profile.

Custom assistant instructions.

Smart Chat Experience

Rich Markdown.

Tables.

Code blocks.

Mathematical notation.

Link previews.

Copy buttons.

Message timestamps.

Responsive message layouts.

File Intelligence

Upload PDF, TXT, DOCX, and CSV.

Extract file content.

Allow users to ask questions about uploaded documents.

Display uploaded file information.

Handle file size and format restrictions.

Additional AI Tools

Create a tools menu with:

Web research (only when a search provider is configured).

Summarization.

Translation.

Writing assistant.

Code assistant.

Brainstorming.

These must perform actual operations, not merely display decorative buttons.

6. TECHNICAL ARCHITECTURE

Preferred stack:

Frontend:

Next.js

React

TypeScript

Tailwind CSS

Framer Motion

Lucide icons

Backend:

Next.js server-side API routes.

Secure AI provider integration.

Streaming responses.

Database:

Supabase PostgreSQL.

Authentication.

Conversation storage.

User preferences.

Additional:

Zod validation.

React Markdown.

Syntax highlighting.

Secure file processing.

Use a clean modular architecture.

Keep API integrations, UI components, database operations, and business logic separated.

7. AUTHENTICATION

Implement:

Sign up.

Login.

Logout.

Google authentication if configured.

Protected chat history.

User-specific conversations.

The application must support guest/demo access if authentication is not configured.

8. RESPONSIVENESS

Make the product work beautifully on:

Desktop.

Laptop.

Tablet.

Mobile.

Mobile requirements:

Collapsible navigation.

Full-width chat interface.

Fixed bottom composer.

Touch-friendly controls.

No horizontal overflow.

9. MICRO-INTERACTIONS

Pay attention to the smallest details:

Smooth sidebar transitions.

Elegant message appearance.

Typing/thinking indicators.

Button hover feedback.

Subtle loading skeletons.

Animated send button.

Smooth scrolling.

Responsive dropdowns.

Elegant empty states.

Animations must be lightweight and purposeful.

10. SECURITY AND PERFORMANCE

Implement:

Server-side API key protection.

Input validation.

Rate limiting.

Secure authentication.

File upload validation.

Error boundaries.

Graceful API failure handling.

Database access policies.

No exposed secrets.

No unnecessary network requests.

Optimize loading speed and avoid unnecessary rerenders.

11. DEVELOPMENT PROCESS

Work in phases.

Phase 1: Product architecture and design system.

Phase 2: Complete frontend interface.

Phase 3: AI provider integration and streaming.

Phase 4: Database and conversation persistence.

Phase 5: Authentication and user settings.

Phase 6: File intelligence and additional tools.

Phase 7: Responsive optimization.

Phase 8: Security testing and production deployment preparation.

Do not stop after generating a landing page or static UI.

Do not leave buttons nonfunctional.

Do not use mock responses as a replacement for actual AI integration.

Do not sacrifice code quality for visual appearance.

12. FINAL QUALITY STANDARD

Before declaring completion, verify:

New chats work.

AI responses stream correctly.

Conversation history persists.

Model switching works.

File uploads work.

Authentication works when configured.

Mobile layout works.

Dark and light modes work.

Errors are handled properly.

No broken buttons.

No console errors.

No exposed API keys.

FINAL INSTRUCTION

Think like a founder building a product that thousands of people will use daily.

Make the interface exceptionally beautiful, but prioritize functionality, reliability, and usability.

Build the actual application, not a design mockup.

Make intelligent technical decisions independently. Do not stop to ask unnecessary questions.

At the end, provide:

Complete source code.

Project folder structure.

Installation instructions.

Environment variable template.

Database setup instructions.

Local development instructions.

Production deployment instructions.

The final result should feel like a premium, internationally competitive AI product.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/c8322978-9f59-5a1b-a557-2ab276becdb2).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
