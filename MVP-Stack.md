## DevOps / Deployment
### CI/CD - [GitHub Actions](https://github.com/features/actions)
**Why?** Git-based deployments bake deploy control into standard development cycle, removes overhead/friction. GH Actions are a great way to bake in git-based webhooks into a dev cycle without adding additional services into the architecture. That being said, their risks are:
A) Its a convenient Microsoft product, best believe its not here for our benefit despite what marketing may want us to think
B) Actions can run slow, particularly in the free tier
C) Scaling up can be costly
 
**Fallback:** [CircleCI](https://circleci.com/) - Gold standard in CI/CD offerings. Slightly more setup and management, if we hit scale and/or GH Actions are a giant PITA, this is a good fallback.

### Hosting - [Digital Ocean](https://www.digitalocean.com/)
**Why?** Big corp cloud platform features without big corp cloud lock-in. Basically, because they offer the same level of convenience that Azure, GCP, and AWS do, but aren't those 3 and don't lock us into a DO-specific workflow.

**Fallback:** [Hetzner](https://www.hetzner.com/)- cheap, reliable, without many frills. DO is better from a holistic cloud service management perspective, but Hetzner is dead-simple and cheap. Its not first choice as we're optimizing for speed and ease. We should move here if DO ends up being too expensive or too much of a PITA.


## Data Layer


## Backend


## Frontend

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


