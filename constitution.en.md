# Speckit Project Constitution

> A warm and practical development guide that helps us build software with quality, testability, and user-friendliness in mind.

---

## 🎯 Core Principles

We believe the purpose of software development is to **solve real problems**. With that in mind, we follow three balanced principles:

### 1. Code Quality - Let Code Speak

Good code quality is not about perfection, but about **maintainability and readability**.

- **Clear Intent**: Code should intuitively express its purpose, making it easy for colleagues or our future selves to understand
- **Moderate Complexity**: We choose simple, practical solutions over over-engineering; we avoid stacking unnecessary layers for the sake of "flexibility"
- **Consistent Style**: We follow established coding standards, so code written by different developers looks like it came from one person
- **Modular Thinking**: We separate code by responsibility, making it easy to test and reuse

### 2. Medium Test Standards - Pragmatic Assurance

Testing aims to **increase our confidence in code**, not to pursue the illusion of 100% coverage.

- **Critical Paths First**: Prioritize testing the most important business logic, data handling, and user flows
- **Pragmatic Coverage**: 80% test coverage often delivers more value than forcing 100%; focus on edge cases that actually impact user experience
- **Maintainable Tests**: Test code is code too—it should be equally clear and readable, avoiding excessive mocking
- **Layered Testing**: Appropriately mix unit tests, integration tests, and end-to-end tests rather than focusing on a single approach
- **Fast Feedback**: Tests should execute quickly in the development workflow, helping us discover issues promptly

### 3. User Experience Consistency - The Power of Familiarity

Consistent user experience creates comfort. We strive to provide predictable and orderly interfaces.

- **Visual Consistency**: Unified design system, colors, fonts, spacing—making users feel at home
- **Interaction Patterns**: Same features presented the same way; similar actions produce similar results
- **Response Time**: Application responsiveness should be predictable, avoiding unexpected stuttering
- **Error Messages**: Tell users what went wrong in friendly, clear language and how to fix it
- **State Transparency**: Make users understand the current application state—loading, saved, error, etc.

**Note**: We value UX consistency but do not mandate full accessibility standards (WCAG). However, we welcome and support efforts to improve accessibility.

---

## 📋 Practice Guidelines

### Code Review

- **Respectful and Constructive**: Comments should address code, not the coder
- **Focus on What Matters**: Ask "Why did you do it this way?" and "What impact will this have?" rather than getting hung up on style issues
- **Share Knowledge**: View review as a learning opportunity, freely sharing best practices

### Documentation and Comments

- **Documentation Language**: Project documentation and code comments are primarily in **Traditional Chinese**
- **Keep Technical Terms in English**: Terms like API, Component, State remain in English for accuracy
- **The Art of Comments**:
  - Explain **why**, not **what** (code already shows what it does)
  - Document non-obvious decisions or constraints
  - Avoid outdated comments; maintain them like you maintain code
- **README and API Docs**: Clear and concise—new members should get up to speed in 5 minutes

### Naming Conventions

- **Variables and Functions**: Use meaningful names, even if slightly longer
  - ✅ `getUserProfileById(id)`
  - ❌ `getUP(id)`
- **Constants and Configuration**: Uppercase with underscores, like `MAX_RETRY_ATTEMPTS`
- **Classes and Modules**: Use PascalCase, clearly expressing their responsibility
  - ✅ `UserAuthenticationService`
  - ❌ `Service`

### Version Control and Commits

- **Meaningful Commit Messages**: Use present tense, explaining what was done and why
  - ✅ `Add user login validation`
  - ❌ `Fix stuff`
- **Atomic Commits**: One commit should contain one logical change
- **Branch Naming**: Clear and descriptive
  - ✅ `feature/user-authentication`
  - ✅ `fix/login-page-crash`

### Performance and Optimization

- **Measure First, Optimize Later**: Don't optimize what you haven't measured
- **User-Centered**: Optimization should improve actual user experience
- **Balance Trade-offs**: Sometimes readability matters more than a 0.1ms performance gain

---

## 🛠️ Technical Decisions

### When to Choose Simplicity

- When simple solutions already meet requirements
- When additional complexity provides no clear benefit
- When nobody can fully understand a complex solution

### When to Choose Structure

- When code will be used in multiple places
- When business logic is complex enough to warrant layers
- When new members need time to understand the codebase

### Dependency Management

- Carefully evaluate each new dependency; each one is a maintenance liability
- Prefer mature, well-documented, actively maintained packages
- Regularly review and update dependencies, balancing new features and stability

---

## 📌 Quick Reference

| Aspect | Guiding Principle |
|--------|------------------|
| **Complexity** | No over-engineering; simple beats complex |
| **Testing** | Focus on critical paths; 80% coverage is often enough |
| **Documentation** | Primarily Traditional Chinese; keep technical terms in English |
| **Review** | Constructive, respectful, knowledge-oriented |
| **Naming** | Clear and explicit, even if longer |
| **UX** | Consistent, predictable, friendly |
| **Accessibility** | Supported but not mandatory; improvements welcome |

---

## 🤝 Shared Responsibility

This constitution is our **shared commitment**. It's not a fixed law, but a living document we use to **guide decisions, facilitate dialogue, and maintain quality**.

When you find it needs adjustment, speak up. When you have questions, ask. When you see someone straying from these principles, remind them kindly.

**Let's build software that's both practical and delightful together.** ✨

---

Last Updated: October 18, 2025
