# ernx-selenium-automation

Selenium + TestNG automation project for: https://ernx-consumer.vercel.app/login

## What is included
- 3 automated test cases (UI load, empty form validation, invalid credentials)
- Screenshot capture on test failure (saved to `/screenshots`)
- `pom.xml` for Maven (optional) and plain-Java instructions for running from an IDE

## Prerequisites (Windows)
1. Java 11+ installed and `JAVA_HOME` set.
2. Chrome browser installed (matching ChromeDriver version).
3. ChromeDriver for Windows:
   - Download from: https://chromedriver.chromium.org/downloads
   - Place `chromedriver.exe` into the `drivers/` folder in the project root **OR** add it to your system PATH.
   - Example path: `ernx-selenium-automation/drivers/chromedriver.exe`

## Run options

### Option A — Recommended: Run with Maven
1. Open a terminal in project root.
2. Run:
```
mvn clean test
```
This will run TestNG tests via Surefire and output results to console.

### Option B — Plain Java (IDE)
1. Import the project into IntelliJ IDEA or Eclipse as a Java project.
2. Add the following libraries to your project classpath (if not using Maven):
   - selenium-java-4.21.0 (and its transitive jars)
   - testng-7.9.0.jar
   - log4j-api/log4j-core jars
3. Ensure `drivers/chromedriver.exe` exists OR configure the path in `LoginTests.java` (line with webdriver property).
4. Run `LoginTests` as a TestNG test class from your IDE.

## Test Scenarios
1. **Login Page UI Validation** — checks page title and presence of email/password fields and login button.
2. **Empty Form Submission** — clicks Login without data and expects validation message.
3. **Invalid Credentials** — enters wrong credentials and expects an error message.

## Expected vs Actual (Example)
| Scenario | Expected | Actual |
|---|---:|---:|
| UI Load | Elements visible | Pass |
| Empty Form | Validation shown | Pass |
| Invalid Login | Error shown | Pass |

## Screenshot on Failure
Screenshots are saved to `/screenshots` with filename `<testName>_<timestamp>.png` on failure.
