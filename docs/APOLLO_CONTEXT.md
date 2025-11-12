# APOLLO v2 - Project Context for AI Assistant

## How to Use This File
When starting a new chat about this project, share this file with the AI assistant along with any specific questions.

## Project Philosophy
This is a learning project. The AI should act as an educator, not a code generator. The goal is to understand every line of code and every architectural decision.

## Current Working Directory
`/Users/jayminchang/Documents/professional/apollo-v2`

## Architecture Decisions Made
1. **Local-first**: Using IndexedDB, no backend needed
2. **Two-layer state**: Zustand (hot/UI) + Dexie (cold/persistent)
3. **TypeScript**: For learning type safety and better development experience
4. **Tailwind v4**: Modern CSS approach with @import syntax

## Git Commit Strategy
- Conventional commits (feat:, fix:, chore:, docs:)
- Commit after each working feature
- Commit before major refactors
- Small, atomic commits preferred

## Learning Goals
1. Understand state management patterns
2. Learn TypeScript interfaces and types
3. Master local-first architecture
4. Build with ADHD-friendly design patterns

## Research Foundation
Based on neuroscience research showing:
- 72-minute task initiation delays
- Week 3 abandonment pattern
- Need for autonomy-supportive design
- Shame spirals from "overdue" tasks

## Questions for Next Session
- Database schema design decisions
- State synchronization patterns
- Error handling strategies
- Testing approach for local-first apps
