# Run Instructions — WebGoat (Quick)

## Option A: Run using Docker (recommended)
1. Install Docker.
2. Pull and run WebGoat container:
```bash
docker pull webgoat/webgoat-8.0
docker run -p 8080:8080 webgoat/webgoat-8.0
```
3. Open the application in your browser:
```
http://127.0.0.1:8080/WebGoat/start.mvc
```

## Option B: Run from JAR (Java)
1. Ensure Java 11+ installed.
2. Download WebGoat jar from official repo.
3. Run:
```bash
java -jar webgoat-server-8.0.0.jar
```
4. Visit `http://127.0.0.1:8080/WebGoat/start.mvc`

## Notes
- Use Firefox on the VM for lessons.
- Ensure port 8080 is free.
