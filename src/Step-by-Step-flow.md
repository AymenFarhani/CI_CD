Now let’s explain each numbered step in the diagram (CI_CD component.png)

(1) Commit Code:
- Developer → Local Git
- The developer writes code
- Runs git commit
- Changes are saved locally
✅ This is the start of the CI/CD process.

(2) Push Repository
- Local Git → GitHub/Bitbucket
- The developer runs git push
- Code is sent to GitHub/Bitbucket
✅ Code becomes visible to the team and automation tools.

(3) Webhook Trigger
- GitHub/Bitbucket → Jenkins
- GitHub/Bitbucket sends a webhook event
- Jenkins is notified automatically
✅ This removes the need to manually start builds.

(4) Checkout
- Jenkins → GitHub/Bitbucket
- Jenkins pulls the latest source code
- Uses checkout scm
✅ Jenkins now has the exact code version to build.

(5) Build & Test
- Jenkins (internal)
- Compiles the application
- Runs unit tests
- Optionally runs integration tests
✅ Ensures the code works before moving forward.

(6) Code Quality Scan
- Jenkins → SonarQube
- Jenkins sends the code to SonarQube:
SonarQube analyzes:
- Bugs
- Code smells
- Security vulnerabilities
- Test coverage
✅ Quality is checked automatically.

(7) Quality Gate Result
- SonarQube → Jenkins
- SonarQube returns a result:
- Pass ✅ → continue pipeline
- Fail ❌ → stop pipeline
✅ Prevents bad-quality code from being deployed.

(8) Build Image
- Jenkins → Docker
- Jenkins builds a Docker image
- Uses the Dockerfile
- ✅ Application is now containerized.

(9) Push Image
- Docker → Docker Registry
- Docker image is pushed to a registry
- Stored centrally
✅ Image becomes available for deployment.

(10) Pull Image
- Docker Registry → OpenShift
- OpenShift pulls the image from the registry
- Ensures the correct version is used
✅ Deployment uses a trusted, immutable artifact.

(11) Deploy Application
- Jenkins → OpenShift
- Jenkins triggers deployment
- OpenShift creates or updates pods
- Rolling update occurs
✅ New version goes live with minimal downtime.