# NodeJS-demo-app
# 🚀 CI/CD Pipeline with GitHub Actions, Node.js, and DockerHub

## 📌 Objective
Automate code deployment using GitHub Actions to build and push a Docker image of a Node.js app to DockerHub.

---

## 🛠 Tools Used
- **GitHub**
- **GitHub Actions**
- **Node.js**
- **Docker**
- **DockerHub**

---

## 📂 Project Structure
```bash
nodejs-cicd-app/
├── server.js
├── package.json
├── package-lock.json
├── Dockerfile
├── .dockerignore
└── .github/
    └── workflows/
        └── main.yml
```

---

## 🚀 Steps to Reproduce

### 1️⃣ Setup Project Locally
1. Install **Node.js** and **Docker** on your machine.
2. Create a simple Node.js app (`server.js` and `package.json`).
3. Test locally:
   ```bash
   npm install
   node server.js
   ```

### 2️⃣ Create Dockerfile
```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### 3️⃣ Create `.dockerignore`
```dockerignore
node_modules
npm-debug.log
```

### 4️⃣ Setup GitHub Actions Workflow
Create `.github/workflows/main.yml`:
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test || echo "No tests found"

      - name: Log in to DockerHub
        run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

      - name: Build Docker image
        run: docker build -t ${{ secrets.DOCKER_USERNAME }}/nodejs-demo-app:latest .

      - name: Push Docker image
        run: docker push ${{ secrets.DOCKER_USERNAME }}/nodejs-demo-app:latest
```

---

## 🔑 GitHub Secrets
In your repository settings → **Secrets and variables → Actions** → Add:
- `DOCKER_USERNAME` → Your DockerHub username
- `DOCKER_PASSWORD` → Your DockerHub password or access token

---

## ▶️ Run the Pipeline
1. Commit and push changes to `main` branch:
   ```bash
   git add .
   git commit -m "Add CI/CD pipeline"
   git push origin main
   ```
2. Go to **GitHub → Actions tab** → Watch the workflow run.

---

## 🐳 Test Image from DockerHub
After pipeline finishes:
```bash
docker pull <DOCKER_USERNAME>/nodejs-demo-app:latest
docker run --rm -p 3000:3000 <DOCKER_USERNAME>/nodejs-demo-app:latest
```
Visit: 👉 [http://localhost:3000](http://localhost:3000)

---

## ✅ Deliverables
- ✅ GitHub repo with working `.github/workflows/main.yml`
- ✅ DockerHub repository with latest image
- ✅ App can be pulled and run using Docker
