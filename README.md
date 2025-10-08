 Selenium Java - Q&A (Exceptions, Sync, Cross-browser, Scenarios)
Prepared answers with Java + Selenium code snippets for common interview scenarios.

1. NoSuchElementException - scenario & resolution
**Scenario & Fix (summary):**
NoSuchElementException occurs when Selenium cannot find an element using the locator. Often caused by incorrect locator, element inside iframe, or not yet present in DOM.

**Resolution steps:**
1. Verify locator (use unique ids/xpath/css). 2. Ensure correct frame context. 3. Wait for element presence using explicit wait. 4. Confirm page/URL is correct and not redirected.

**Code (Java - Selenium):**
```java
// Example: Fix using explicit wait and correct locator
public WebElement findElementSafe(WebDriver driver, By locator) {
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
    return wait.until(ExpectedConditions.presenceOfElementLocated(locator));
}

// Usage
WebElement el = findElementSafe(driver, By.id("productTitle"));
```
2. StaleElementReferenceException - scenario & resolution
**Scenario & Fix (summary):**
StaleElementReferenceException occurs when the DOM element reference becomes stale (page refresh, re-render or AJAX).

**Resolution steps:**
1. Re-locate the element right before interacting. 2. Use ExpectedConditions.refreshed or retry loop. 3. Reduce holding references across DOM updates.

**Code (Java - Selenium):**
```java
public void clickWithRetry(WebDriver driver, By locator) {
    int attempts = 0;
    while (attempts < 3) {
        try {
            WebElement el = driver.findElement(locator);
            el.click();
            return;
        } catch (StaleElementReferenceException e) {
            attempts++;
        }
    }
    throw new RuntimeException("Unable to click stable element: " + locator);
}
```
3. ElementNotVisibleException - handle element present but not visible
**Scenario & Fix (summary):**
Element is present in DOM but not visible (hidden via CSS, off-screen, or behind overlays).

**Resolution steps:**
1. Wait for visibility: ExpectedConditions.visibilityOfElementLocated. 2. Scroll into view via JS. 3. Ensure overlays are closed or use actions to move to element. 4. If intentionally hidden, test via API or alternative visible locator.

**Code (Java - Selenium):**
```java
public void clickVisible(WebDriver driver, By locator) {
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
    WebElement el = wait.until(ExpectedConditions.visibilityOfElementLocated(locator));
    ((JavascriptExecutor)driver).executeScript("arguments[0].scrollIntoView(true);", el);
    el.click();
}
```
4. TimeoutException - scenario & resolution
**Scenario & Fix (summary):**
TimeoutException occurs when waits (implicit/explicit) expire before condition is met — slow load, network lag, wrong condition.

**Resolution steps:**
1. Increase explicit wait or use fluent wait for flexible polling. 2. Check condition correctness. 3. Ensure test environment and endpoints are healthy. 4. Add retry for transient failures.

**Code (Java - Selenium):**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(30));
wait.pollingEvery(Duration.ofMillis(500));
wait.until(ExpectedConditions.elementToBeClickable(By.id("checkout-button")));
```
5. ElementClickInterceptedException - resolution
**Scenario & Fix (summary):**
ElementClickInterceptedException occurs when another element (overlay, sticky header) intercepts click.

**Resolution steps:**
1. Wait for overlay to disappear. 2. Close popup. 3. Use JavaScript click as fallback. 4. Move to element using Actions then click.

**Code (Java - Selenium):**
```java
public void safeClick(WebDriver driver, By locator) {
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
    wait.until(ExpectedConditions.elementToBeClickable(locator));
    try {
        driver.findElement(locator).click();
    } catch (ElementClickInterceptedException e) {
        WebElement el = driver.findElement(locator);
        ((JavascriptExecutor) driver).executeScript("arguments[0].click();", el);
    }
}
```
6. UnexpectedAlertPresentException - handling unexpected alerts
**Scenario & Fix (summary):**
UnexpectedAlertPresentException occurs when an unexpected JS alert appears causing context shift.

**Resolution steps:**
1. Use try-catch to accept/dismiss alerts. 2. Use WebDriverWait for alert presence. 3. Investigate root cause and suppress in environment if possible.

**Code (Java - Selenium):**
```java
public void handlePossibleAlert(WebDriver driver) {
    try {
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
        Alert alert = wait.until(ExpectedConditions.alertIsPresent());
        System.out.println("Alert text: " + alert.getText());
        alert.accept(); // or dismiss
    } catch (TimeoutException e) {
        // No alert present - continue
    }
}
```
7. InvalidSelectorException - scenario & fix
**Scenario & Fix (summary):**
InvalidSelectorException happens when locator syntax is invalid (bad XPath/CSS). Often a special character or using text() in CSS.

**Resolution steps:**
1. Re-check locator syntax in browser devtools. 2. Escape quotes or use alternate locator. 3. Use simpler, robust selectors (id, data-*).

**Code (Java - Selenium):**
```java
// Bad xpath: //div[@data-id='abc' and text()="O'Reilly"] -> single quotes conflict
// Fix by using concat or different quotes:
String xpath = "//div[@data-id='abc' and text()=concat("O","'","Reilly")]";
WebElement el = driver.findElement(By.xpath(xpath));
```
8. Dynamic elements & intermittent sync issues - approach
**Scenario & Fix (summary):**
Dynamic loading causes intermittent failures due to timing differences (AJAX, infinite scroll).

**Resolution steps:**
1. Prefer explicit waits for specific conditions. 2. Use FluentWait with custom polling. 3. Wait for network/API calls if possible. 4. Resilient locators and retry logic. 5. Stabilize test environment and use feature flags for deterministic behavior.

**Code (Java - Selenium):**
```java
FluentWait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class);

WebElement item = wait.until(driver -> {
    List<WebElement> elems = driver.findElements(By.cssSelector(".product-item"));
    return elems.size() > 0 ? elems.get(0) : null;
});
```
9. FluentWait example for delayed element
**Scenario & Fix (summary):**
FluentWait allows polling and ignores specified exceptions until timeout.

**Code (Java - Selenium):**
```java
FluentWait<WebDriver> fluent = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(40))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(NoSuchElementException.class);

WebElement delayed = fluent.until(new Function<WebDriver, WebElement>() {
    public WebElement apply(WebDriver d) {
        WebElement e = d.findElement(By.id("delayed-btn"));
        return e.isDisplayed() ? e : null;
    }
});
delayed.click();
```
10. Network latency affecting tests - mitigation
**Scenario & Fix (summary):**
Network slowness causes tests to fail intermittently.

**Mitigations:**
1. Increase timeouts or use smarter waits. 2. Use local/stubbed services or mock APIs for tests. 3. Run tests in same region as services or on a stable network. 4. Retries for transient network calls. 5. Capture metrics and alert on slow endpoints.

**Code (Java - Selenium):**
```java
// Example: wrapping navigation with retry
public void navigateWithRetry(WebDriver driver, String url) {
    int attempts = 0;
    while (attempts < 3) {
        try {
            driver.navigate().to(url);
            new WebDriverWait(driver, Duration.ofSeconds(20))
                .until(ExpectedConditions.presenceOfElementLocated(By.tagName("body")));
            return;
        } catch (TimeoutException e) {
            attempts++;
            if (attempts == 3) throw e;
        }
    }
}
```
11. AJAX race condition - handling
**Scenario & Fix (summary):**
An AJAX call updates UI; test tries to assert before update completes (race).

**Fix:** Wait for stable state, use network indicators (spinner), or verify via API.

**Code (Java - Selenium):**
```java
// Wait for spinner to disappear
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.until(ExpectedConditions.invisibilityOfElementLocated(By.cssSelector(".loading-spinner")));

// Or wait for specific updated element text/value
wait.until(ExpectedConditions.textToBePresentInElementLocated(By.id("order-status"), "Completed"));
```
12. Dynamic IDs/classes - handling
**Scenario & Fix (summary):**
Dynamic IDs change each load (e.g., id='btn_12345').

**Approach:** Use stable attributes (data-test, aria-label), relative XPath/CSS, text-based locators, or regex with XPath functions.

**Code (Java - Selenium):**
```java
// Use attribute prefix matching (css)
WebElement btn = driver.findElement(By.cssSelector("button[id^='btn_'][data-action='submit']"));

// XPath using contains()
WebElement el = driver.findElement(By.xpath("//button[contains(@id,'btn_') and @data-action='submit']"));
```
13. File download with dynamic name/type
**Scenario & Fix (summary):**
File name/type is dynamic; need to verify file contents or pattern.

**Approach:** Set browser download directory, disable download prompt, poll filesystem for newest file matching pattern, validate content and cleanup.

**Code (Java - Selenium) - Chrome example:**
```java
// Set Chrome prefs
Map<String, Object> prefs = new HashMap<>();
prefs.put("download.default_directory", "/tmp/downloads");
prefs.put("download.prompt_for_download", false);
ChromeOptions options = new ChromeOptions();
options.setExperimentalOption("prefs", prefs);
WebDriver driver = new ChromeDriver(options);

// Trigger download and poll for file
Path downloadDir = Paths.get("/tmp/downloads");
Files.createDirectories(downloadDir);
String filePattern = "report_.*\\.pdf";

Optional<Path> downloaded = Files.list(downloadDir)
    .filter(p -> p.getFileName().toString().matches(filePattern))
    .findFirst();
```
14. Automating CAPTCHA - approach
**Scenario & Fix (summary):**
CAPTCHAs are anti-bot — cannot be reliably automated in tests.

**Approach:** Use one of:
1. Bypass in test env (test mode, feature flag). 2. Use CAPTCHA provider test keys or disable CAPTCHA for automated runs. 3. Use human-in-the-loop or 3rd-party solving (not recommended for CI). 4. Mock the verification endpoint.

**Sample note (no code):**
Prefer disabling CAPTCHA in automated test environments and validating flow using mocks or a test backdoor API to mark CAPTCHA as passed.

15. Cross-browser differences handling
**Scenario & Fix (summary):**
Different browsers render/handle elements differently (e.g., click behavior, input focus).

**Approach:** Use browser-specific capabilities, conditional logic in tests, and cross-browser CI matrix. Use WebDriverManager and set browser-specific waits or small workarounds.

**Code (Java - Selenium):**
```java
if (browser.equals("safari")) {
    // Safari might require JS click fallback
    ((JavascriptExecutor)driver).executeScript("arguments[0].click();", el);
} else {
    el.click();
}
```
16. Test data management & dependencies
**Scenario & Fix (summary):**
Data dependencies require deterministic test data to avoid flakiness.

**Approach:** Use test fixtures, create data via APIs in setup, use unique test accounts, and tear down (cleanup) after tests. Use transactional DB rollbacks for integration tests.

**Code (Java example using RestAssured to create data):**
```java
// Create user via API before UI test
String userJson = "{\"name\":\"test-user-" + UUID.randomUUID() + "\"}";
given().contentType("application/json").body(userJson).post("/api/test-users").then().statusCode(201);
```
17. Complex XPath/CSS example
**Scenario & Fix (summary):**
Sometimes element requires deep relative selection; keep selector maintainable.

**Example complex XPath (select 'Buy Now' for product with title 'UltraPhone'):**
```java
// XPath: find product tile by title, then its Buy Now button
By buyNow = By.xpath("//div[contains(@class,'product-tile') and .//h2[text()='UltraPhone']]//button[contains(.,'Buy Now')]"); 
WebElement btn = driver.findElement(buyNow);
btn.click();
```
18. Browser-specific issue example
**Scenario & Fix (summary):**
Example: In Firefox, file input sendKeys sometimes requires focus; Chrome works fine.

**Fix:** Use actions to focus or trigger via JS for Firefox-specific behavior.

**Code (Java - Selenium):**
```java
WebElement fileInput = driver.findElement(By.id("file-upload"));
if (browser.equals("firefox")) {
    new Actions(driver).moveToElement(fileInput).click().perform();
}
fileInput.sendKeys("C:\\temp\\test.pdf"); // Windows path example
```
19. Handling iframes
**Scenario & Fix (summary):**
Elements inside an iframe require switching context.

**Steps:** Switch to iframe, interact, then switch back to default content.

**Code (Java - Selenium):**
```java
// Switch by id or WebElement
driver.switchTo().frame("payment-frame");
// interact
driver.findElement(By.id("card-number")).sendKeys("4111111111111111");
// Switch back
driver.switchTo().defaultContent();
```
20. Non-web component interaction (file upload dialog)
**Scenario & Fix (summary):**
Native OS dialogs can't be controlled by Selenium. Use sendKeys to file input or external tools (AutoIT, Robot class).

**Code (Java - Selenium) using sendKeys (preferred):**
```java
WebElement upload = driver.findElement(By.cssSelector("input[type='file']"));
upload.sendKeys("C:\\temp\\invoice.pdf"); // bypasses OS dialog
```

**Using Robot (if needed):**
```java
// Not ideal for CI; example only
Robot robot = new Robot();
robot.delay(500);
robot.keyPress(KeyEvent.VK_CONTROL);
// ... type path and press ENTER
```
25. Session management & login/logout state
**Scenario & Fix (summary):**
Maintain authentication/session across tests; avoid repeating expensive login steps.

**Approach:** Use API-based login to get auth token or reuse cookies/session storage. Use @BeforeAll to set session and persist cookies between tests.

**Code (Java - Selenium):**
```java
// After login via UI or API capture cookies
Set<Cookie> cookies = driver.manage().getCookies();
// Persist cookies to file and restore in next test
for (Cookie c : cookies) {
    driver.manage().addCookie(c);
}
driver.navigate().refresh(); // now logged in
```
26. Soft assertions example
**Scenario & Fix (summary):**
Soft assertions allow test to continue after failures and collect multiple assertion failures.

**Approach:** Use TestNG SoftAssert to assert multiple things and call assertAll() at the end.

**Code (Java - TestNG):**
```java
SoftAssert soft = new SoftAssert();
soft.assertTrue(driver.findElement(By.id("lblName")).isDisplayed(), "Name label missing");
soft.assertEquals(driver.findElement(By.id("price")).getText(), "₹999", "Price mismatch");
// more soft asserts...
soft.assertAll(); // throws aggregated assertion error if any failed
```
