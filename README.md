# CI/CD Pipeline with Jenkins, Docker & AWS EC2
A simple CI/CD project where every `git push` automatically builds a Docker image and deploys a web app using Jenkins on AWS EC2.
## 📌 What This Project Does
1. You push code to GitHub
2. GitHub webhook triggers Jenkins
3. Jenkins builds a Docker image
4. Jenkins tests the container
5. Jenkins deploys the app on port 80
**No manual steps — fully automated.**
## 🧰 Tools Used
| Tool | Purpose |
|------|---------|
| Jenkins | Runs the CI/CD pipeline |
| Docker | Builds & runs the app |
| AWS EC2 (Amazon Linux) | Hosts Jenkins + Docker |
| GitHub | Stores code + triggers pipeline |
| Nginx | Serves the webpage |
