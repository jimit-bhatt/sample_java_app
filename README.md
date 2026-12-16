# Sample Java 8 Hello World Project

Use this minimal Maven project to test the GitHub Java Upgrade PR Agent end-to-end:

1. Create a new empty repository on GitHub (e.g., `your-user/hello-world-java`).
2. Push this folder to your new repository:
   ```bash
   cd sample-java-hello-world
   git init -b main
   git add .
   git commit -m "Initial Java 8 hello world project"
   git remote add origin https://github.com/<your-user>/hello-world-java.git
   git push -u origin main
   ```
3. Connect with GitHub in the Agent UI, select `hello-world-java`, choose **Java 21 LTS** (or **17 LTS**), and run the upgrade agent.
