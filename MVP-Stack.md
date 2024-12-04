## DevOps / Deployment
---
### CI/CD - [GitHub Actions](https://github.com/features/actions)
**Why?** Git-based deployments bake deploy control into standard development cycle, removes overhead/friction. GH Actions are a great way to bake in git-based webhooks into a dev cycle without adding additional services into the architecture. That being said, their risks are:
A) Its a convenient Microsoft product, best believe its not here for our benefit despite what marketing may want us to think
B) Actions can run slow, particularly in the free tier
C) Scaling up can be costly
 
**Fallback:** [CircleCI](https://circleci.com/) - Gold standard in CI/CD offerings. Slightly more setup and management, if we hit scale and/or GH Actions are a giant PITA, this is a good fallback.

### Hosting - [Hetzner](https://www.hetzner.com/) 
**Why?** Cheap and available hosting with no big-cloud lock-in. Essentially, learning the underlying tech, not the marketing features.

**Fallback:** [Digital Ocean](https://www.digitalocean.com/) - If Hetzner is too much of a PITA, we should try DO as a more convenient fallback that will cost a bit more, but provides Big corp cloud platform features without big corp cloud lock-in.

### Containerization - [k3s](https://k3s.io/)
**Why?** Same API as kubernetes, but remarkably less expensive and lighter-weight. Gives us access to fantastic tools for container orchestration management, its FOSS, and hey, hetzner guide to make sure its still cheap: https://github.com/vitobotta/hetzner-k3s

**Fallback:** [Docker](https://www.docker.com/)- I don't like it, but it does work. Meh.


## Backend
---
### Data Layer
Postgres or some other SQL - we want relational DB experience, chance to write sql

### Backend Language

### Backend Web Framework

## Frontend
---

### Build System

### Component Language: Typescript
Why?

**Fallback** - None, proven tech we're here to learn.

### Component Library: [React.js](https://react.dev/)
**Why?**

**Fallback** - None, proven tech we're here to learn.

### State Management

### Styling Language: PostCSS

**Fallback** - None, proven tech we're here to learn.

### Styling Library: Tailwind CSS
**Why?**

**Fallback** - None, proven tech we're here to learn.

### UI Framework: ShadCN/ui
**Why?**

**Fallback** - Tailwind UI


