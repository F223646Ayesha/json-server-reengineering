**README – JSON Server Software Re-Engineering Assignment**

I. Scanned Repository
For this assignment, the open-source project 'json-server' was selected from GitHub.

Repository Link: https://github.com/typicode/json-server

The project satisfies the assignment requirements:
- Contains more than 500 lines of source code
- Uses JavaScript (supported by SonarQube)
- Has a meaningful multi-file structure
- Suitable for static code analysis
II. Dockerization Steps
The project environment was containerized using Docker.

1. Build Docker Image:
docker build -t reeng-json-server .

2. Run Docker Container:
docker run --rm -p 3000:3000 --name reeng-json-server reeng-json-server

3. Verify Application:
http://localhost:3000/posts
http://localhost:3000/comments
http://localhost:3000/profile
III. SonarQube Setup
SonarQube was executed using Docker.

Run SonarQube Container:
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community

Access SonarQube:
http://localhost:9000

Default Login:
Username: admin
Password: admin
IV. SonarQube Analysis Steps
Static code analysis was performed using SonarScanner CLI.

1. Configure Project (sonar-project.properties):
sonar.projectKey=json-server
sonar.projectName=json-server
sonar.sources=src
sonar.host.url=http://localhost:9000
sonar.token=sqp_1476ae3dcc44ece738b1fd6c9110d0d0a1f39d52

2. Run SonarScanner:
sonar-scanner.bat -D"sonar.projectKey=json-server" -D"sonar.sources=." -D"sonar.host.url=http://localhost:9000" -D"sonar.login=sqp_1476ae3dcc44ece738b1fd6c9110d0d0a1f39d52"

3. View Results:
Analysis results are available in SonarQube dashboard.
V. Observations
SonarQube detected maintainability and quality issues such as:
- Missing HTML metadata
- Accessibility issues
- Code smells

These findings indicate refactoring opportunities to improve readability and maintainability.
VI. Conclusion
The repository was successfully containerized and analyzed using Docker and SonarQube. The analysis demonstrates how static code analysis tools help identify code smells and maintainability issues in real-world projects.
