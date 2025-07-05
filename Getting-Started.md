# 🛠️ Getting Started

Welcome to the **LifeHub** Wiki!

LifeHub is a personal, modular, full-stack productivity and wellness platform powered by AI. This Wiki will document everything about the project as it grows — from setup to design, development, and deployment.

---

## 📌 Project Goals

- Build a modular, full-stack platform to manage productivity, journaling, wellness, and personal learning.
- Integrate AI/ML features (RAG, goal planning, prioritization).
- Deploy across web, mobile, and desktop with a shared codebase.
- Learn and demonstrate full-stack, cloud, infra, DevOps, and AI engineering.

---

## 🧱 Initial Structure

We’re using a **monorepo with Nx** for better modularity and developer experience.

```

lifehub/
├── apps/
│   ├── web/         # Frontend app
│   ├── api/         # Backend service
│   ├── desktop/     # Electron wrapper
│   ├── mobile/      # Flutter/React Native (planned)
├── libs/
│   ├── task/        # Task domain logic
│   ├── journal/     # Journal and mood tracking
│   ├── auth/        # Auth logic shared between apps
│   ├── ai/          # AI and RAG services
│   ├── types/       # Global types/interfaces

````

> 🧠 More detailed pages will explain each folder and library soon.

---

## 🚀 Getting Started with Development

> 💻 These are the first steps to set up the monorepo and begin development.

### 1. Install Nx CLI

Install the Nx CLI globally to manage the monorepo:

```bash
npm install -g nx
````

---

### 2. Create the Workspace

Create your Nx workspace with an empty `apps` preset to organize services manually:

```bash
npx create-nx-workspace@latest lifehub
```

Select the following options when prompted:

* Workspace name: `lifehub`
* Preset: `apps`
* Package manager: `npm` or `pnpm` (recommended: `pnpm`)
* Nx Cloud: Optional (great for caching in teams)

---

### 3. Create Your First Apps

To scaffold your backend and frontend apps:

```bash
npx nx g @nx/express:app api      # For Node.js backend
npx nx g @nx/react:app web        # For frontend app
```

💡 You can use a custom backend (e.g., FastAPI) manually and just treat it as a separate app inside `/apps/api`.

---

### 4. Create Libraries

Create domain-specific libraries to separate concerns and allow code sharing:

```bash
npx nx g @nx/js:lib task
npx nx g @nx/js:lib journal
npx nx g @nx/js:lib auth
npx nx g @nx/js:lib ai
npx nx g @nx/js:lib types
```

✅ Libraries live in `libs/` and can be imported in apps as `@lifehub/task`, `@lifehub/journal`, etc.

---

## ✅ Todo This Week

Here’s the initial checklist to get the project off the ground:

* [ ] Setup GitHub repo and push initial Nx workspace
* [ ] Create README and Wiki
* [ ] Create `web` and `api` apps
* [ ] Create `task`, `auth`, and `journal` libraries
* [ ] Add a `.env.example` and initial config structure
* [ ] Setup basic Nx lint/format/test commands
* [ ] Use `nx graph` to visualize dependencies

---

## 📌 Upcoming Wiki Pages

We’ll expand this wiki with deeper documentation over time:

* Architecture Overview
* Feature Planning and Domain Design
* AI Assistant Design and RAG Flow
* Mobile & Desktop Integration
* CI/CD and Infrastructure as Code
* API Contract & Docs

---

## 🙌 Contributing (Future)

Once the MVP stabilizes, the project will open for contributors. Until then, feel free to:

* Suggest ideas in Issues or Discussions
* Fork and experiment with your own modules
* Watch the repo for updates

---

## 🧠 Notes

This is a **learning + showcase** project meant to demonstrate real-world skills:

* Full-stack development
* Microservice thinking
* AI integration
* CI/CD and infrastructure
* Testing and observability
* Clean, modular architecture

The goal is to build something meaningful that also teaches and demonstrates the depth of software engineering across domains.

> 💡 *Document everything as you go. The journey is as valuable as the destination.*