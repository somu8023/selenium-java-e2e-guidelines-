# Selenium-Java E2E Guidelines – Strict & AI-Optimized

**Strict Selenium-Java E2E testing guidelines optimized for reliable AI-assisted code review**  
(Copilot, Cursor, Claude, and similar tools)

These rules are intentionally strict to give AI tools clear, deterministic signals and reduce ambiguity.

## Why these guidelines?

- Minimize flaky tests (no Thread.sleep, no implicit waits, no missing WebDriverWait)
- Enforce maximum consistency in large teams
- Make tests easy for AI to understand, generate, and refactor correctly
- Focus only on project-specific conventions (generic Java rules are left to linters)

## Quick start

1. Read the full rules below  
2. Use them as a reference when writing or reviewing Selenium-Java tests  
3. Share with your team / add to your Confluence / Notion / wiki  
4. (Optional) Configure checkstyle or PMD rules to enforce parts of it

## Table of Contents

- [Design Principles](#design-principles)
- [✅ Required Patterns](#-required-patterns)
- [❌ Prohibited Patterns](#-prohibited-patterns)
- [🧪 Test Verification Best Practices](#-test-verification-best-practices)
- [📝 Naming Conventions](#-naming-conventions)
- [🎨 Code Quality](#-code-quality)
- [🔗 Resources](#-resources)

# Selenium-Java E2E Testing Guidelines

## ✅ Required Patterns

### Maven Project Setup

- **Project Structure**: Follow standard Maven directory structure:

  ```
  project-root/
  ├── pom.xml
  ├── src/
  │   ├── main/
  │   │   └── java/
  │   └── test/
  │       ├── java/
  │       │   ├── pages/
  │       │   ├── tests/
  │       │   ├── utils/
  │       │   └── config/
  │       └── resources/
  │           ├── testng.xml
  │           └── log4j2.xml
  ```

- **Maven Dependencies**: Include essential dependencies in pom.xml:

  ```xml
  <dependencies>
      <!-- Selenium -->
      <dependency>
          <groupId>org.seleniumhq.selenium</groupId>
          <artifactId>selenium-java</artifactId>
          <version>4.18.0</version>
      </dependency>
      
      <!-- TestNG -->
      <dependency>
          <groupId>org.testng</groupId>
          <artifactId>testng</artifactId>
          <version>7.9.0</version>
      </dependency>
      
      <!-- WebDriverManager -->
      <dependency>
          <groupId>io.github.bonigarcia</groupId>
          <artifactId>webdrivermanager</artifactId>
          <version>5.7.0</version>
      </dependency>
      
      <!-- AssertJ -->
      <dependency>
          <groupId>org.assertj</groupId>
          <artifactId>assertj-core</artifactId>
          <version>3.25.3</version>
      </dependency>
      
      <!-- SLF4J + Log4j2 -->
      <dependency>
          <groupId>org.apache.logging.log4j</groupId>
          <artifactId>log4j-slf4j2-impl</artifactId>
          <version>2.23.0</version>
      </dependency>
  </dependencies>
  ```

- **Maven Surefire Plugin**: Configure for parallel execution:

  ```xml
  <build>
      <plugins>
          <plugin>
              <groupId>org.apache.maven.plugins</groupId>
              <artifactId>maven-surefire-plugin</artifactId>
              <version>3.2.5</version>
              <configuration>
                  <suiteXmlFiles>
                      <suiteXmlFile>src/test/resources/testng.xml</suiteXmlFile>
                  </suiteXmlFiles>
                  <parallel>methods</parallel>
                  <threadCount>3</threadCount>
              </configuration>
          </plugin>
      </plugins>
  </build>
  ```

### Dependency Injection & Test Setup

- **Use Dependency Injection**: Never instantiate page objects or helpers manually in tests.
Inject everything via TestNG or dependency injection frameworks (Guice, Spring):

  ```java
  // ✅ Good: Dependencies are injected via @Inject or test parameters
  @Test
  public void testSubmitForm() {
      LoginPage loginPage = testContext.getLoginPage();
      DashboardPage dashboardPage = testContext.getDashboardPage();
  }
  
  // ❌ Bad: Manual instantiation
  @Test
  public void testSubmitForm() {
      WebDriver driver = new ChromeDriver();
      LoginPage loginPage = new LoginPage(driver);
  }
  ```

- **WebDriver Lifecycle**: Always manage WebDriver lifecycle through @BeforeMethod/@AfterMethod (TestNG).
Never create/quit WebDriver inside test methods:

  ```java
  // ✅ Good: Proper lifecycle management
  public class BaseTest {
      protected WebDriver driver;
      
      @BeforeMethod
      public void setUp() {
          WebDriverManager.chromedriver().setup();
          driver = new ChromeDriver();
          driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(0)); // disabled
      }
      
      @AfterMethod
      public void tearDown() {
          if (driver != null) {
              driver.quit();
          }
      }
  }
  ```

### Test Structure

- **Test Organization**: Every test class must be organized by feature/module with clear @Test grouping:

  ```java 
  @Test(groups = {"smoke", "resource-management"})
  public class ResourceManagementTests extends BaseTest {
      
      @Test(description = "TICKET-123 Create new resource with valid data")
      public void testCreateNewResource() {
          // Test code
      }
  }
  ```
  
- **User Context**: Every test class that needs authentication must set the authenticated user context in @BeforeMethod or @BeforeClass:

  ```java  
  public class ResourceManagementTests extends BaseTest {
      
      @BeforeMethod
      public void setUpAuthentication() {
          authHelper.loginAs(TestUsers.ADMIN);
      }
  }
  ```
  
- **Step Documentation**: Every UI/API action sequence must be documented with clear step comments or using Allure @Step annotations. Maximum 4 actions per step:

  ```java
  @Step("Fill and submit the registration form")
  public void fillAndSubmitRegistrationForm(UserData userData) {
      registrationPage.fillDetails(userData);
      registrationPage.submit();
  }
  ```
  
- **Test Groups/Tags**: Every test must have TestNG groups (e.g., smoke, regression, featureX):

  ```java
  @Test(groups = {"smoke", "featureX"}, description = "Verify resource creation")
  public void testResourceCreation() { 
      // Test code
  }
  ```
  
- **TestNG XML Configuration**: Use testng.xml for test suite configuration:

  ```xml
  <!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
  <suite name="E2E Test Suite" parallel="methods" thread-count="3">
      <test name="Smoke Tests">
          <groups>
              <run>
                  <include name="smoke"/>
              </run>
          </groups>
          <packages>
              <package name="com.example.tests"/>
          </packages>
      </test>
  </suite>
  ```
  
- **Test Isolation**: Tests must be completely independent and atomic. No test should depend on the state, data, or side effects created by another test:

  ```java 
  // ✅ Good: self-contained
  @Test
  public void testCreateAndVerifyResource() {
      String resourceId = apiHelper.createResource(authenticatedUser, testData);
      // Test code
      apiHelper.deleteResource(resourceId); // or rely on @AfterMethod cleanup
  }

  // ❌ Bad: cross-test dependency
  @Test(priority = 1)
  public void testCreateResource() {
      // Creates resource
  }
  
  @Test(priority = 2, dependsOnMethods = "testCreateResource")
  public void testEditResource() {
      // Depends on previous test - ANTI-PATTERN
  }
  ```

### Test Data Management

- **Unique Test Data**: Every created entity name/title must contain a unique suffix (timestamp or UUID) identifier:

  ```java
  String resourceName = "Test Resource " + System.currentTimeMillis();
  // or
  String resourceName = "Test Resource " + UUID.randomUUID();
  ```
  
- **Test Data Builder Pattern**: Use Builder pattern for complex test data creation:

  ```java
  UserData testUser = UserData.builder()
      .withUsername("testuser_" + System.currentTimeMillis())
      .withEmail("test_" + System.currentTimeMillis() + "@example.com")
      .withRole(Role.ADMIN)
      .build();
  ```
  
- **Test Data Cleanup**: Always clean up test data in @AfterMethod or use a dedicated cleanup registry:

  ```java
  private List<String> createdResourceIds = new ArrayList<>();
  
  @Test
  public void testResourceCreation() {
      String resourceId = apiHelper.createResource(testData);
      createdResourceIds.add(resourceId);
      // Test code
  }
  
  @AfterMethod
  public void cleanUpTestData() {
      createdResourceIds.forEach(id -> apiHelper.deleteResource(id));
      createdResourceIds.clear();
  }
  ```
  
### Synchronization & Stability

- **Explicit Waits**: Always use WebDriverWait with ExpectedConditions. Never use implicit waits or Thread.sleep:

  ```java
  // ✅ Good: Explicit wait with meaningful timeout
  WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
  WebElement element = wait.until(
      ExpectedConditions.visibilityOfElementLocated(By.id("save-button"))
  );
  
  // ❌ Bad: Thread.sleep
  Thread.sleep(3000);
  ```
  
- **Fluent Wait for Complex Conditions**: Use FluentWait for polling with custom conditions:

  ```java
  Wait<WebDriver> wait = new FluentWait<>(driver)
      .withTimeout(Duration.ofSeconds(30))
      .pollingEvery(Duration.ofSeconds(2))
      .ignoring(NoSuchElementException.class);
  
  WebElement element = wait.until(driver -> 
      driver.findElement(By.id("dynamic-content"))
  );
  ```
  
- **API Operations**: Execute independent API operations in parallel using CompletableFuture or ExecutorService:

  ```java
  CompletableFuture<String> resource1 = CompletableFuture.supplyAsync(
      () -> apiClient.createResource(data1)
  );
  CompletableFuture<String> resource2 = CompletableFuture.supplyAsync(
      () -> apiClient.createResource(data2)
  );
  
  CompletableFuture.allOf(resource1, resource2).join();
  ```
  
- **Wait for AJAX/Network Calls**: When UI actions trigger AJAX requests, wait for request completion:

  ```java
  // Using JavascriptExecutor to wait for jQuery AJAX
  public void waitForAjaxToComplete() {
      WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
      wait.until(driver -> 
          ((JavascriptExecutor) driver)
              .executeScript("return jQuery.active == 0")
              .equals(true)
      );
  }
  ```
  
- **Search Index Sync**: After data creation (UI or API), always wait for search indexing:

  ```java
  apiHelper.createResource(testData);
  searchHelper.waitForIndexing(Arrays.asList(resourceName));
  ```
  
## ❌ Prohibited Patterns

- **Thread.sleep**: Never use Thread.sleep() for synchronization. Always use explicit waits:

  ```java
  // ❌ Bad: Thread.sleep(5000);
  // ✅ Good: 
  new WebDriverWait(driver, Duration.ofSeconds(10))
      .until(ExpectedConditions.visibilityOfElementLocated(locator));
  ```
  
- **Implicit Waits**: Do not use implicit waits as they conflict with explicit waits:

  ```java
  // ❌ Bad: driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
  // ✅ Good: Use explicit WebDriverWait for each element interaction
  ```
  
- **FindBy Without Explicit Waits**: When using @FindBy with PageFactory, always wrap interactions with explicit waits:

  ```java
  @FindBy(id = "save-button")
  private WebElement saveButton;
  
  public void clickSave() {
      // ❌ Bad: saveButton.click();
      
      // ✅ Good:
      new WebDriverWait(driver, Duration.ofSeconds(10))
          .until(ExpectedConditions.elementToBeClickable(saveButton))
          .click();
  }
  ```
  
- **Page Object Locator Discipline**: All locators must be stored as private final By fields in page objects.
Never use locators:
  - directly in test files
  - inline inside page object methods 
 
  ```java 
  // ❌ Bad: direct in test
  driver.findElement(By.id("save-button")).click();
  
  // ❌ Bad: inline locator in method
  public void clickSave() {
      driver.findElement(By.id("save-button")).click(); // duplicated, hard to change
  }

  // ✅ Good: Centralized locators
  public class LoginPage {
      private final By saveButton = By.id("save-button");
      private final WebDriver driver;
      
      public void clickSave() {
          new WebDriverWait(driver, Duration.ofSeconds(10))
              .until(ExpectedConditions.elementToBeClickable(saveButton))
              .click();
      }
  }
  ```

- **XPath Anti-patterns**: Avoid fragile XPath expressions. Prefer ID, CSS selectors, or data attributes:

  ```java
  // ❌ Bad: By.xpath("//div/div/div/button[3]")
  // ❌ Bad: By.xpath("//*[contains(text(),'Submit')]") // text changes frequently
  
  // ✅ Good: By.id("submit-button")
  // ✅ Good: By.cssSelector("[data-testid='submit-button']")
  // ✅ Good: By.xpath("//button[@data-testid='submit-button']")
  ```

- **Stale Element References**: Never reuse WebElement references after page navigation or DOM updates:

  ```java
  // ❌ Bad:
  WebElement element = driver.findElement(By.id("dynamic"));
  // ... some page interaction that refreshes DOM ...
  element.click(); // StaleElementReferenceException
  
  // ✅ Good: Re-locate element
  driver.findElement(By.id("trigger")).click();
  WebElement element = new WebDriverWait(driver, Duration.ofSeconds(10))
      .until(ExpectedConditions.presenceOfElementLocated(By.id("dynamic")));
  element.click();
  ```

## 🧪 Test Verification Best Practices

- **API-First Approach**: Create all prerequisite data via API, never via UI unless testing UI creation itself:

  ```java
  // ✅ Good: Create prerequisite data via API, test workflow via UI
  String resourceId = apiHelper.createResource(authenticatedUser, testData);
  // Now test UI workflow with the created resource
  driver.get(baseUrl + "/resource/" + resourceId);
  ```

- **Soft Assertions**: Use TestNG soft assertions when verifying ≥3 related conditions in one step:

  ```java
  SoftAssert softAssert = new SoftAssert();
  softAssert.assertEquals(actualName, expectedName, "Name mismatch");
  softAssert.assertEquals(actualEmail, expectedEmail, "Email mismatch");
  softAssert.assertEquals(actualRole, expectedRole, "Role mismatch");
  softAssert.assertAll(); // Fail the test only after collecting all issues
  ```

- **AssertJ for Fluent Assertions**: Use AssertJ for more readable assertions:

  ```java
  import static org.assertj.core.api.Assertions.*;
  
  assertThat(actualUser)
      .extracting("name", "email", "role")
      .containsExactly("John Doe", "john@example.com", Role.ADMIN);
  ```

- **Notification Verification**: Never verify business logic outcome via transient UI notifications/toasts. Use API calls or stable DOM elements:

  ```java
  // ❌ Bad: Relying on transient toast
  String toastMessage = driver.findElement(By.className("toast")).getText();
  
  // ✅ Good: Verify state changes via API or stable UI elements
  String status = apiClient.getResourceStatus(resourceId);
  assertThat(status).isEqualTo("completed");
  ```

- **Screenshot on Failure**: Always capture screenshots on test failure for debugging using TestNG listeners:

  ```java
  public class TestListener implements ITestListener {
      @Override
      public void onTestFailure(ITestResult result) {
          WebDriver driver = ((BaseTest) result.getInstance()).driver;
          File screenshot = ((TakesScreenshot) driver)
              .getScreenshotAs(OutputType.FILE);
          String fileName = result.getName() + "_" + 
                          System.currentTimeMillis() + ".png";
          try {
              FileUtils.copyFile(screenshot, 
                  new File("screenshots/" + fileName));
          } catch (IOException e) {
              e.printStackTrace();
          }
      }
  }
  ```

## 📝 Naming Conventions

- **Test Method Names**: Start test names with a Ticket ID (if applicable) or clear feature prefix. Use descriptive camelCase:

  ```java
  // ✅ Good: 
  @Test(description = "TICKET-123 Verify resource creation with special characters")
  public void testTicket123_VerifyResourceCreationWithSpecialCharacters() { }
  
  // ❌ Bad: 
  @Test
  public void test1() { }
  ```

- **Page Object Class Names**: Use <PageName>Page pattern:

  ```java
  // ✅ Good: LoginPage, DashboardPage, UserProfilePage
  // ❌ Bad: Login, DashboardUI, Profile
  ```

- **Helper/Utility Class Names**: Use <Function>Helper or <Function>Utils pattern:

  ```java
  // ✅ Good: ApiHelper, DatabaseHelper, TestDataUtils
  // ❌ Bad: API, DBStuff, Data
  ```

## 🎨 Code Quality

- **Page Object Model (POM)**: Always use Page Object Model pattern. Keep page logic separate from test logic:

  ```java
  // Page Object
  public class LoginPage {
      private final WebDriver driver;
      private final WebDriverWait wait;
      
      private final By usernameField = By.id("username");
      private final By passwordField = By.id("password");
      private final By loginButton = By.id("login-btn");
      
      public LoginPage(WebDriver driver) {
          this.driver = driver;
          this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
      }
      
      public void login(String username, String password) {
          wait.until(ExpectedConditions.visibilityOfElementLocated(usernameField))
              .sendKeys(username);
          driver.findElement(passwordField).sendKeys(password);
          driver.findElement(loginButton).click();
      }
  }
  ```

- **Exception Handling**: Handle exceptions gracefully with meaningful error messages:

  ```java
  try {
      WebElement element = wait.until(
          ExpectedConditions.visibilityOfElementLocated(locator)
      );
      element.click();
  } catch (TimeoutException e) {
      throw new AssertionError(
          "Element not found within timeout: " + locator, e
      );
  }
  ```

- **Logging**: Use SLF4J/Log4j2 for consistent logging:

  ```java
  import org.slf4j.Logger;
  import org.slf4j.LoggerFactory;
  
  public class LoginTest extends BaseTest {
      private static final Logger logger = LoggerFactory.getLogger(LoginTest.class);
      
      @Test
      public void testLogin() {
          logger.info("Starting login test");
          loginPage.login("user", "pass");
          logger.info("Login successful");
      }
  }
  ```

- **Parameterized Tests**: Use TestNG @DataProvider for data-driven tests:

  ```java
  @DataProvider(name = "loginData")
  public Object[][] getLoginData() {
      return new Object[][] {
          {"validUser", "validPass", true},
          {"invalidUser", "wrongPass", false},
          {"", "", false}
      };
  }
  
  @Test(dataProvider = "loginData")
  public void testLoginWithMultipleCredentials(
      String username, String password, boolean shouldSucceed) {
      // Test code
  }
  ```

- **Resource Management**: Always use try-with-resources for closeable resources:

  ```java
  try (FileInputStream fis = new FileInputStream("testdata.xlsx")) {
      // Read test data
  } catch (IOException e) {
      logger.error("Failed to read test data", e);
  }
  ```

## 🔗 Resources

- [Selenium Documentation](https://www.selenium.dev/documentation/) — official guide
- [Selenium Best Practices](https://www.selenium.dev/documentation/test_practices/)
- [TestNG Documentation](https://testng.org/doc/documentation-main.html)
- [Maven Surefire Plugin](https://maven.apache.org/surefire/maven-surefire-plugin/)
- [WebDriverManager](https://bonigarcia.dev/webdrivermanager/)
- [Page Object Model Pattern](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)
- [WebDriverWait and Explicit Waits](https://www.selenium.dev/documentation/webdriver/waits/)
- [AssertJ Documentation](https://assertj.github.io/doc/)

## Additional resources

- [External project-specific context](#) (link to Confluence/Jira if available)
- Questions or suggestions? → Open an Issue

MIT License