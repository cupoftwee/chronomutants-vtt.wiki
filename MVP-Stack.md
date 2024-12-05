# DevOps / Deployment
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

**Fallback:** [Docker](https://www.docker.com/) - It works, proven tech, just not as cool or as useful as kubernetes.

---
# Backend
### Data Layer: [SQLite](https://www.sqlite.org/)
**Why?** Easy, portable, peformant. Great tooling & integrations. Gets out of our way and gets the job done w/ minimal dependencies and overhead.

**Fallback:** [PostgreSQL](https://www.postgresql.org/) - Powerful and robust, industry standard. If we need to scale up and roll our own search functionality, would help. But in early stages of things, adds way more overhead than sqlite.

### Backend Language & Web Framework: [Typescript / Bun](https://bun.sh/)
**Why?** Types are arguably far more useful when doing backend work, and staying in the same language as the frontend makes it easier to do full-stack work. Bun gives us first-class typescript support for frontend and backend, and a nice performance boost compared to Node. Bun simplifies our entire stack, especially as it handles [React SSR](https://bun.sh/guides/ecosystem/ssr-react) just as easily as it handles [interacting with SQLite](https://bun.sh/docs/api/sqlite) or making [an endpoint with Express](https://bun.sh/guides/ecosystem/express). It is newer tech, however, and its still in the early stages of its life (its between v1 and v2).

**Fallback:** [Python / Flask](https://flask.palletsprojects.com/en/stable/) - We're not planning for a seriously robust backend, so we mostly need something that will get out of our way and work with the rest of the stack while providing useful experience. Python 100% hits that mark. If Bun is too unstable/unreliable, we pivot to Python/Flask and keep it moving.


---
# Frontend

### Build System: [Bun.sh](https://bun.sh/)
**Why?**

**Fallback:** 

### Component Language: [Typescript]()
**Why?**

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


