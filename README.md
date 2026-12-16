# IPAC Documentation

Technical documentation for the IPAC operations system, covering three connected components:

- **[IPAC Website](https://github.com/iamhashir/Ipac-Website)** — web application, architecture, features and business logic.
- **[IPAC Mobile](https://github.com/iamhashir/ipac-mobile)** — mobile application, operational workflows and implementation.
- **Supabase** — shared backend, database schema, relationships, functions, triggers and security policies.

## Purpose

Document what we have built, how it works, why certain technical decisions were made, and what is currently under development.

## Documentation standards

**No AI slop.**

- Write in plain, concise, human language.
- Avoid buzzwords, filler, repetition and unnecessary explanations.
- Document actual implementation rather than assumptions.
- Explain technical decisions where they matter.
- Clearly distinguish implemented, planned and unresolved work.
- Reference source code and database objects wherever relevant.
- Use diagrams and tables when they communicate information better than paragraphs.
- AI-generated documentation requires explicit approval before being committed.

Every section must serve a purpose. If removing a paragraph causes no loss of useful information, remove it.

## Local development

Built with Docusaurus, TypeScript, MDX and Mermaid. Deployed through Vercel.

Requires Node.js 22.

```bash
npm ci
npm start
```

Before opening a pull request:

```bash
npm run validate
```

Never include credentials, tokens or secret values in the documentation.
