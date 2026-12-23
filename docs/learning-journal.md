# Learning Journal

## Day 1 
### Jenkins Installation and Build Fundamentals

### Objectives

- Set up a local Jenkins environment using Docker Compose.
- Understand CI/CD fundamentals.
- Create and execute a Freestyle job.
- Investigate build failures and recovery.

### Completed

- Configured Jenkins LTS with Java 21.
- Created persistent storage using Docker volumes.
- Restricted Jenkins access to localhost.
- Configured Jenkins administrator credentials and plugins.
- Created my first Freestyle job.
- Explored Jenkins environment variables.
- Tested shell exit codes and build failure detection.

### Build History

| Build | Result | Description |
|-------|--------|-------------|
| #1 | SUCCESS | Initial shell execution |
| #2 | FAILURE | Intentional failure using exit 1 |
| #3 | SUCCESS | Successful subsequent execution |

![First Jenkins build history](screenshots/first-build-history.webp)

### Experiments

I experimented with printing a success message before
an intentional failure to understand how Jenkins determines
the outcome of a build.

I learned that printed messages do not determine the
build result. The shell's exit status determines whether
the execution succeeds or fails.

### Challenges and Solutions

#### Git Repository Isolation

I accidentally committed project files to an existing
parent repository. I backed up my work, restored the
original repository and initialized an independent
Git repository for this project.

#### GitHub Authentication

Resolved an HTTPS authentication issue by configuring
the repository to use SSH authentication.

### Key Takeaways

- Jenkins can run independently inside a Docker container.
- Docker volumes preserve configuration and build history.
- Jenkins administrator and shell execution identities differ.
- Exit codes are essential for reliable automation.
- Always verify the repository root and remote before pushing.

### Next Steps

- Explore Jenkins Pipelines.
- Learn declarative pipeline syntax.
- Create my first Jenkinsfile.