# Crawljax Issues and Solutions

## Overview

This document details the issues encountered when crawling a Single Page Application (SPA) with Crawljax, specifically the LamassuIoT welcome wizard, and the solutions implemented.

---

## Problem 1: Multi-Stage Forms Not Fully Explored

### Issue

The crawler was not clicking the "Skip for now" and "Next" buttons in the welcome wizard beyond the first stage, even though they were visible and clickable. This is a general problem with **any multi-stage form or wizard** where the same button appears at the same DOM position across different stages.

### Root Cause: Global Element Tracking Design Flaw

#### The Implementation Problem

**Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/CandidateElementManager.java`

```java
public class CandidateElementManager implements ExtractorManager {
    // THIS IS THE PROBLEM: Global collection shared across ALL states
    private final Collection<String> elements = new ConcurrentLinkedQueue<>();

    @Override
    public boolean markChecked(CandidateElement element) {
        String uniqueString = element.getUniqueString();
        synchronized (elementsLock) {
            if (elements.contains(uniqueString)) {
                return false;  // Already clicked somewhere - reject it
            } else {
                elements.add(uniqueString);  // Mark as clicked globally
                return true;
            }
        }
    }
}
```

**Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/CandidateElementExtractor.java:364`

```java
for (CandidateElement candidateElement : candidateElements) {
    // THE CRITICAL CHECK: Only add if clickOnce=false OR element passes global check
    if (!clickOnce || checkedElements.markChecked(candidateElement)) {
        results.add(candidateElement);  // Add to candidate list for this state
    }
}
```

#### What `uniqueString` Contains

**Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/CandidateElement.java:141`

```java
public String getUniqueString() {
    String result = "";
    if (element != null) {
        result += this.element.getNodeName() + ": "
                + DomUtils.getAllElementAttributes(this.element) + " ";
    }
    result += this.identification + " " + relatedFrame;
    // NOTE: Does NOT include current state information!
    return result;
}
```

**The Core Design Flaw:** The `uniqueString` includes XPath + attributes but **NOT the current state ID**. The `elements` collection is a **single global set** shared across the entire crawl, not per-state.

#### Multi-Stage Form Example

```html
<!-- Stage 1: Name (State: index) -->
<div id="form-container">
  <input name="name" placeholder="Your name" />
  <button class="btn-next">Next</button>
  <!-- XPath: /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] -->
  <!-- uniqueString: "BUTTON: class=btn-next /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] " -->
</div>

<!-- Stage 2: Email (State: state2) -->
<div id="form-container">
  <input name="email" placeholder="Your email" />
  <button class="btn-next">Next</button>
  <!-- XPath: /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] (SAME!) -->
  <!-- uniqueString: "BUTTON: class=btn-next /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] " (IDENTICAL!) -->
</div>

<!-- Stage 3: Phone (State: state3) -->
<div id="form-container">
  <input name="phone" placeholder="Your phone" />
  <button class="btn-submit">Submit</button>
  <!-- XPath: /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] (SAME POSITION!) -->
  <!-- uniqueString: "BUTTON: class=btn-submit /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] " (DIFFERENT! submit class) -->
</div>
```

#### Execution Flow with `clickOnce=true`:

**Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/Crawler.java:1450`

```java
private void parseCurrentPageForCandidateElements() {
    StateVertex currentState = stateMachine.getCurrentState();
    LOG.info("Parsing DOM of state {} for candidate elements", currentState.getName());

    // STEP 1: Extract elements from DOM (gets ALL matching elements)
    ImmutableList<CandidateElement> extract = candidateExtractor.extract(currentState);

    plugins.runPreStateCrawlingPlugins(context, extract, currentState);

    // STEP 2: Add extracted elements to action cache
    candidateActionCache.addActions(extract, currentState);
}
```

**The Key Point:** The buttons ARE extracted from the DOM in state2, state3, etc., but they're **filtered out DURING extraction** before being returned.

```
State index (contains name field):

  EXTRACTION PHASE (CandidateElementExtractor.extract()):
  1. Parse DOM → find <button class="btn-next">Next</button>
  2. Calculate uniqueString = "BUTTON: class=btn-next /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] "
  3. Execute: if (!clickOnce || checkedElements.markChecked(candidateElement))
     → markChecked() checks global set → not found → returns TRUE
  4. Add button to results list
  5. Return results = [NextButton]

  CRAWLER PHASE (Crawler.parseCurrentPageForCandidateElements()):
  6. Receive extract = [NextButton]
  7. candidateActionCache.addActions([NextButton], index)
  8. Button appears in candidate list → gets clicked
  9. Transition to state2

State2 (contains email field):

  EXTRACTION PHASE:
**Why "found but never clicked":**
- The button IS in the DOM (physically present on the page)
- It IS parsed by the extractor (the DOM is scanned and the button element is found)
- But it's **rejected during the filtering check** at line 364 in CandidateElementExtractor
- So it never makes it INTO the `extract` result list that's returned
- Therefore never added to `candidateActionCache`
- Therefore never appears as a clickable candidate

**You see it "found" because:** The extractor FINDS it in the DOM, but immediately discards it during the same extraction pass. The log "Prestate found new state state2 with 5 candidates" shows 5 OTHER elements that passed the filter, not the Next button.
```

1. NOT added to results list (filtered out by the if statement)
2. NOT added to checkedElements again (already there from State index)
3. Return results = [] (or other elements, but NOT this button)

CRAWLER PHASE: 3. Receive extract = [] (button was filtered during extraction) 4. candidateActionCache.addActions([], state2) 5. Button NEVER appears in candidate list for state2 6. Button never clicked → crawler stops, state3 never reached

State3: NEVER REACHED because button in state2 was not clicked

```
  1. Extract DOM → find button at /DIV[1]/BUTTON[1] with class="btn-next"
  2. uniqueString = "BUTTON: class=btn-next /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] " (SAME!)
  3. Check elements.contains(uniqueString) → TRUE (already in global set from State index)
  4. markChecked() returns FALSE
  5. NOT added to candidate list → BUTTON NEVER CLICKED
  6. Crawler finishes - state3 never reached!

State3: NEVER REACHED because button in state2 was not clicked
```

#### Why This Happens

**The fundamental issue:** Crawljax treats the crawl as exploring a **static graph** where each unique element should only be interacted with once globally. This works for traditional multi-page websites where:

- Each "page" is a different URL
- Same button on different pages has different context (different URL/frame)

But fails for SPAs with in-place content replacement where:

- Single URL with DOM changes
- Same XPath position gets reused for different workflow stages
- No state context in element tracking

**What's needed:** Per-state element tracking, not global tracking. The system should track: "Was this element clicked **in this specific state**?" not "Was this element ever clicked anywhere?"

### Solution: Workaround with `clickOnce=false`

Added a new CLI option `--clickMultipleTimes` that sets `clickOnce=false` in the crawler configuration. This disables the global tracking entirely, allowing elements to be clicked in every state.

**Trade-off:** This fixes multi-stage forms but creates infinite loops with self-modifying elements (see Problem 4).

**Code Changes:**

- `/home/nko/Documents/git/crawljax/cli/src/main/java/com/crawljax/cli/ParameterInterpeter.java`: Added CLICK_MULTIPLE constant and CLI option
- `/home/nko/Documents/git/crawljax/cli/src/main/java/com/crawljax/cli/JarRunner.java`: Implemented logic to call `builder.crawlRules().clickOnce(false)` when flag is present

**Usage:**

```bash
java -jar crawljax-cli-5.2.4-SNAPSHOT.jar http://127.0.0.1:8080 ./output/ --clickMultipleTimes
```

### The Real Solution Needed

#### The Timing Problem

**Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/CandidateElementExtractor.java:375`

There's a TODO comment that identifies this exact issue:

```java
for (CandidateElement candidateElement : candidateElements) {
    if (!clickOnce || checkedElements.markChecked(candidateElement)) {
        results.add(candidateElement);
        /*
         * TODO add element to checkedElements after the event is fired! also add string
         * without 'atusa' attribute to make sure an form action element is only clicked for
         * its defined values
         */
    }
}
```

**The problem:** Elements are marked as "checked" **when discovered**, not **when clicked**.

**Current (broken) sequence:**

1. Extract DOM → find button
2. Call `markChecked(button)` → **adds to global `elements` set NOW**
3. Add button to action queue
4. (Later) Click button

**Correct sequence should be:**

1. Extract DOM → find button
2. Add button to action queue (DON'T mark as checked yet)
3. (Later) Click button
4. **AFTER successful click** → mark as checked

This would fix:

- ✅ Multi-stage forms (button only marked after being clicked)
- ✅ Backtracking works (unclicked buttons remain available)
- ✅ No infinite loops (once clicked, it's marked)

#### Alternative: Per-State Tracking

**What's actually needed:** Per-state element tracking instead of global tracking.

The system should track: `Map<StateId, Set<ElementUniqueString>>` instead of `Set<ElementUniqueString>`.

**Modified logic would be:**

```java
// In CandidateElementManager - HYPOTHETICAL FIX
private final Map<String, Set<String>> elementsPerState = new ConcurrentHashMap<>();

public boolean markCheckedInState(CandidateElement element, String stateId) {
    String uniqueString = element.getUniqueString();
    elementsPerState.putIfAbsent(stateId, ConcurrentHashMap.newKeySet());
    Set<String> stateElements = elementsPerState.get(stateId);

    if (stateElements.contains(uniqueString)) {
        return false;  // Already clicked in THIS state
    } else {
        stateElements.add(uniqueString);  // Mark as clicked in THIS state only
        return true;
    }
}
```

**This would allow:**

- ✅ Same button clicked once per state (no duplicate clicks in same state)
- ✅ Same button clicked again in different states (multi-stage forms work)
- ✅ No infinite loops from navigation (nav link clicked once per state, not infinitely)

**Why this isn't implemented:** Crawljax was designed for traditional multi-page web apps where "global" made sense. SPAs with in-place DOM replacement break this assumption.

#### What About Same Button in Different Locations?

**Question:** If I have the same "Send" button in different forms scattered throughout the page, will each be clicked?

**Answer:** It depends on their **XPath position**.

The `uniqueString` includes:

```java
// From CandidateElement.java:141
result += this.element.getNodeName() + ": "
        + DomUtils.getAllElementAttributes(this.element) + " ";
result += this.identification + " " + relatedFrame;
// identification = XPath
```

**Example:**

```html
<form id="contact">
  <button>Send</button>
  <!-- XPath: /HTML[1]/BODY[1]/FORM[1]/BUTTON[1] -->
  <!-- uniqueString: "BUTTON: Send /HTML[1]/BODY[1]/FORM[1]/BUTTON[1] " -->
</form>

<form id="feedback">
  <button>Send</button>
  <!-- XPath: /HTML[1]/BODY[1]/FORM[2]/BUTTON[1] -->
  <!-- uniqueString: "BUTTON: Send /HTML[1]/BODY[1]/FORM[2]/BUTTON[1] " -->
</form>
```

✅ **Different XPaths** → Different `uniqueString` → Both buttons clicked

**But in an SPA where content replaces in the same position:**

```html
<!-- Page 1 (State: state1) -->
<div id="content"><button>Send</button></div>
<!-- XPath: /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] -->

<!-- Page 2 (State: state2) - content replaced in place -->
<div id="content"><button>Send</button></div>
<!-- XPath: /HTML[1]/BODY[1]/DIV[1]/BUTTON[1] (SAME!) -->
```

❌ **Same XPath** → Same `uniqueString` → Second button NOT clicked (this is the wizard problem)

---

## Problem 2: ElementNotInteractableException

### Issue

Selenium was throwing `ElementNotInteractableException` when trying to click certain elements, blocking the crawler from interacting with them.

### Solution

Added a JavaScript click fallback in the core browser interaction layer. When a standard Selenium click fails with `ElementNotInteractableException`, the crawler now attempts a JavaScript-based click as a fallback.

**Code Changes:**

- `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/browser/WebDriverBackedEmbeddedBrowser.java`: Modified `fireEventWait()` method to catch `ElementNotInteractableException` and execute `arguments[0].click()` via JavaScript.

---

## Problem 3: "Loading Application..." Screen Not Waiting

### Issue

After clicking buttons, the application would show a "Loading application..." screen. The crawler wasn't waiting for this to finish, so it would find no buttons and terminate prematurely.

### Root Cause

The default wait times (`waitAfterReloadUrl` and `waitAfterEvent`) were too short (200ms) for the application to fully load.

### Solution

Use different wait times for different operations:

- **Initial page load** (`-waitAfterReload`): Longer wait (3000ms) to allow full application bootstrap
- **Button clicks** (`-waitAfterEvent`): Shorter wait (500ms) since most interactions are fast

**Usage:**

```bash
java -jar crawljax-cli-5.2.4-SNAPSHOT.jar http://127.0.0.1:8080 ./output/ \
  -waitAfterReload 3000 \
  -waitAfterEvent 500
```

---

## Problem 4: Infinite Loop with Sidebar Navigation

### Issue

The crawler entered an infinite loop clicking the same sidebar navigation link, creating states 41, 42, 43, 44... endlessly. The page wasn't visually changing, but Crawljax kept detecting "new states".

### Root Cause

**Why Sidebar Loops but Light/Dark Button Doesn't:**

With `clickOnce=false`, each element is checked against the global "checked elements" set. The key is the element's `uniqueString` which includes ALL attributes.

**Sidebar navigation link:**

- When clicked, it likely changes its own attributes (e.g., `class="active"` or `aria-selected="true"`)
- This creates a NEW `uniqueString` → passes `markChecked()` → added to candidates → clicked again
- Each click → slightly different attributes → new uniqueString → infinite loop

**Light/Dark mode button:**

- When clicked, it changes THEME state (global CSS variable or body class)
- But the button's OWN attributes stay the same: `<button class="theme-toggle">...</button>`
- Same `uniqueString` → fails `markChecked()` → NOT added to candidates → no loop

**The Critical Difference:**

- Elements that modify THEMSELVES when clicked → loop with `clickOnce=false`
- Elements that modify OTHER parts of the DOM → don't loop

### Why This Happens

- **Desktop resolution**: The sidebar doesn't actually navigate anywhere meaningful
- **DOM sensitivity**: Crawljax's state comparison detects even minor attribute changes as new states
- **Self-modifying elements**: The sidebar link changes its own attributes (active state) when clicked

### Solution

Limit the crawl exploration using depth and maximum states constraints:

**Usage:**

```bash
java -jar crawljax-cli-5.2.4-SNAPSHOT.jar http://127.0.0.1:8080 ./output/ \
  --clickMultipleTimes \
  -waitAfterReload 3000 \
  -waitAfterEvent 500 \
  -depth 8 \
  -maxstates 30
```

### Alternative Solutions (Not Implemented)

1. **Add `-dontClick` CLI option**: Allow excluding XPath patterns from being clicked

   - Example: `-dontClick "//div[contains(@class,'sidebar')]//a"`
   - Would require additional code changes to the CLI

2. **Custom Java Configuration**: Write a full Java program instead of using the CLI to have fine-grained control over:
   - Which elements to click
   - Custom state comparison logic
   - Event-specific behaviors

---

## Final Working Configuration

```bash
java -jar crawljax-cli-5.2.4-SNAPSHOT.jar http://127.0.0.1:8080 ./lamassu-crawl/ \
  -override \
  --clickMultipleTimes \
  -waitAfterReload 3000 \
  -waitAfterEvent 500 \
  -depth 8 \
  -maxstates 30
```

### Parameter Explanation

- `-override`: Overwrite output directory if it exists
- `--clickMultipleTimes`: Allow buttons to be clicked across multiple states (disables clickOnce filter)
- `-waitAfterReload 3000`: Wait 3 seconds after initial page load for application to bootstrap
- `-waitAfterEvent 500`: Wait 500ms after each button click
- `-depth 8`: Limit crawl depth to prevent infinite exploration
- `-maxstates 30`: Stop after discovering 30 states maximum

---

## Key Learnings

### clickOnce Behavior - How It REALLY Works

**Code Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/CandidateElementExtractor.java:364`

```java
if (!clickOnce || checkedElements.markChecked(candidateElement)) {
    // Add element to candidate list
}
```

**`clickOnce=true` (default):**

- Each element is assigned a `uniqueString` = `tagName + attributes + xpath + frame`
- Before adding to candidates, checks if this `uniqueString` was clicked before (globally, across all states)
- If already clicked anywhere → skip it
- Result: Each unique element clicked **once for the entire crawl**

**`clickOnce=false`:**

- Skips the `markChecked()` check entirely
- Every element extracted from DOM is added to candidates
- Result: Element clicked **in every state** where it appears

**Important:** The "uniqueness" is based on the element's OWN attributes, not its position in a state. So:

- Same button in different wizard steps (different states) = same `uniqueString` → clicked once with `clickOnce=true`
- Navigation link that changes its class when clicked = different `uniqueString` each time → infinite loop with `clickOnce=false`

### State Identification and Comparison

**Code Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/state/StateVertexImpl.java:115`

```java
@Override
public boolean equals(Object object) {
    if (object instanceof StateVertex) {
        StateVertex that = (StateVertex) object;
        return Objects.equal(this.strippedDom, that.getStrippedDom());
    }
    return false;
}
```

**How Crawljax determines if two states are the same:**

1. Each state stores its DOM as a string
2. The DOM is "stripped" by OracleComparators (removes scripts, styles, etc.)
3. States are compared by comparing their `strippedDom` strings
4. If `strippedDom` is identical → same state (state not added to graph)
5. If `strippedDom` differs at all → new state created

**Critical insight:** Crawljax compares the ENTIRE DOM structure, including all element attributes. Even tiny changes create "new states":

- CSS class changes (e.g., `active` state on navigation links)
- Focus state changes
- URL fragment/hash changes
- Any attribute modifications (aria-expanded, data-\* attributes, etc.)

#### Why the Sidebar Loop Happens

When `clickOnce=false` is enabled with a sidebar navigation that modifies itself:

**State 1 (Sidebar closed):**

```html
<a href="#" class="sidebar-link">Menu</a>
```

- uniqueString = `A + {class="sidebar-link"} + xpath + frame`
- Crawler clicks it → sidebar opens

**State 2 (Sidebar open):**

```html
<a href="#" class="sidebar-link active">Menu</a>
```

- uniqueString = `A + {class="sidebar-link active"} + xpath + frame` (DIFFERENT!)
- strippedDom includes the "active" class → NEW STATE
- With `clickOnce=false`, the element passes the filter again
- Crawler clicks it → sidebar closes

**State 3 (Sidebar closed again):**

```html
<a href="#" class="sidebar-link">Menu</a>
```

- uniqueString = `A + {class="sidebar-link"} + xpath + frame` (same as State 1!)
- BUT: Crawljax doesn't recognize this as State 1 because...
  - The DOM comparison happened when creating State 2
  - The crawler is now in State 2, looking for new states
  - When it clicks and closes the sidebar, it compares the result to State 2 (sidebar open)
  - State 2's DOM ≠ State 3's DOM (different "active" class)
  - New state created (State 3)

**The cycle continues:**
State 1 → State 2 → State 3 → State 4 → ... infinitely

**Why doesn't Crawljax recognize State 3 = State 1?**

The state comparison happens when deciding whether to ADD a new state to the graph. The actual logic is:

**Code Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/core/state/InMemoryStateFlowGraph.java:180`

```java
public boolean hasClone(StateVertex vertex) {
    // Check new state against ALL existing states in the graph
    for (StateVertex vertexOfGraph : sfg.vertexSet()) {
        if (vertex.equals(vertexOfGraph)) {  // Uses StateVertexImpl.equals()
            return true;  // Clone found, don't add new state
        }
    }
    return false;  // No clone, add as new state
}
```

**So Crawljax DOES compare against all states!** Why does the loop still happen?

When in State 2 (sidebar open), clicking sidebar creates a candidate "State 3". Crawljax checks:

1. State 3 vs State 2 (stateBefore) → different (sidebar closed vs open) ✓
2. State 3 vs ALL states in graph:
   - State 3 vs Index State → different
   - State 3 vs State 1 → ...should be same?

**The problem:** State 1 and State 3 likely have subtle differences in their `strippedDom`:

Common reasons states don't match even when they look visually identical:

- **Timestamps or time-based content** in the DOM
- **Session IDs or CSRF tokens** embedded in forms
- **Randomly generated IDs** (e.g., `id="dropdown-1234"` becomes `id="dropdown-5678"`)
- **Order of attributes** (if not normalized)
- **Dynamic data attributes** (`data-timestamp`, `data-session`, etc.)
- **Focus state** or cursor position tracked in DOM
- **Event listeners or handlers** serialized as attributes
- **Sidebar animation states** (e.g., transitioning classes)

Even a SINGLE character difference in `strippedDom` will cause `equals()` to return false, creating a new state.

**Example scenario:**

```html
<!-- State 1 (first time sidebar closed) -->
<div id="content-1234"><a class="sidebar-link">Menu</a></div>

<!-- State 3 (second time sidebar closed) -->
<div id="content-5678"><a class="sidebar-link">Menu</a></div>
```

The random ID `content-1234` vs `content-5678` makes State 1 ≠ State 3, so State 3 is added as NEW state. The cycle continues infinitely.

For SPAs with minimal DOM changes between workflow steps, `clickOnce=false` is necessary but can cause infinite loops with self-modifying UI elements.

### Wait Time Strategy

- Use longer waits for page loads and reloads
- Use shorter waits for simple interactions
- Adjust based on your application's loading characteristics

### Crawl Limiting

Always use depth and/or maxstates limits when using `clickOnce=false` to prevent:

- Infinite loops from navigation elements
- Excessive exploration time
- Resource exhaustion

---

## Modified Files

1. **core/src/main/java/com/crawljax/browser/WebDriverBackedEmbeddedBrowser.java**

   - Added JavaScript click fallback for ElementNotInteractableException

2. **cli/src/main/java/com/crawljax/cli/ParameterInterpeter.java**

   - Added CLICK_MULTIPLE constant and command line option

3. **cli/src/main/java/com/crawljax/cli/JarRunner.java**
   - Implemented clickOnce(false) when --clickMultipleTimes flag is present

---

## Build and Deploy

After making changes:

```bash
mvn clean install -DskipTests
rm -rf crawljax-dist
unzip -q cli/target/crawljax-cli-5.2.4-SNAPSHOT.zip -d crawljax-dist
```

---

## Problem 5: Dynamic Forms with `<select>` Dropdowns Not Triggering Change Events

### Issue

When a form has a `<select>` dropdown that triggers JavaScript to dynamically show/hide additional form fields based on the selected option, Crawljax fills the dropdown but the change event is not triggered, so the dependent fields never appear and remain unexplored.

**Example scenario:**

```html
<select id="country" name="country">
  <option value="">Select a country</option>
  <option value="usa">United States</option>
  <option value="uk">United Kingdom</option>
</select>

<script>
  document.getElementById("country").addEventListener("change", function () {
    // Show additional fields based on selection
    if (this.value === "usa") {
      document.getElementById("state-field").style.display = "block";
    }
  });
</script>
```

### Root Cause

**Location:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/forms/FormHandler.java:137-141`

```java
private void handleSelectBoxes(FormInput input) {
    for (InputValue inputValue : input.getInputValues()) {
        WebElement inputElement = browser.getWebElement(input.getIdentification());
        inputElement.sendKeys(inputValue.getValue());  // ← PROBLEM: Does NOT trigger change event
    }
}
```

The `sendKeys()` method on a select element does not trigger JavaScript change events, which are commonly used in modern web forms to:

- Show/hide conditional fields
- Load dependent dropdown options
- Validate form sections
- Enable/disable submit buttons

### Solution

Replace `sendKeys()` with Selenium's `Select` class which properly triggers change events:

**File:** `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/forms/FormHandler.java`

```java
private void handleSelectBoxes(FormInput input) {
    for (InputValue inputValue : input.getInputValues()) {
        WebElement inputElement = browser.getWebElement(input.getIdentification());
        // Use Select class to properly trigger change events for dynamic forms
        org.openqa.selenium.support.ui.Select select =
            new org.openqa.selenium.support.ui.Select(inputElement);
        try {
            // Try to select by visible text first
            select.selectByVisibleText(inputValue.getValue());
        } catch (org.openqa.selenium.NoSuchElementException e) {
            // If that fails, try by value
            try {
                select.selectByValue(inputValue.getValue());
            } catch (org.openqa.selenium.NoSuchElementException e2) {
                // If both fail, fall back to sendKeys
                LOGGER.warn("Could not select option '{}' in dropdown, falling back to sendKeys",
                    inputValue.getValue());
                inputElement.sendKeys(inputValue.getValue());
            }
        }
    }
}
```

### Implementation Notes

1. The `Select.selectByVisibleText()` method properly triggers:

   - `change` events
   - `input` events
   - Any event listeners attached to the select element

2. The fallback to `sendKeys()` ensures backward compatibility if the option text/value doesn't match

3. After this change, increase `waitAfterEvent` to allow time for dynamic content to load:
   ```bash
   -waitAfterEvent 500
   ```

### Testing

After implementing the fix:

```bash
# Rebuild Crawljax
mvn clean install -DskipTests
rm -rf crawljax-dist
unzip -q cli/target/crawljax-cli-5.2.4-SNAPSHOT.zip -d crawljax-dist

# Run with appropriate wait times
java -jar ./crawljax-dist/crawljax-cli-5.2.4-SNAPSHOT/crawljax-cli-5.2.4-SNAPSHOT.jar \
  http://127.0.0.1:5173/ ./output \
  -waitAfterEvent 500 \
  -override
```

### Related Files

- Form value extraction: `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/browser/WebDriverBackedEmbeddedBrowser.java:859-864`
- Reset select boxes: `/home/nko/Documents/git/crawljax/core/src/main/java/com/crawljax/forms/FormHandler.java:130-135`

---

## Future Improvements

1. **Add `-dontClick` CLI option**: Allow users to exclude specific XPath patterns from being clicked
2. **Smart state comparison**: Option to ignore certain DOM attributes when comparing states
3. **Element-specific click limits**: Allow different clickOnce behavior for different element types
4. **Better loading detection**: Automatic detection of loading states/spinners
5. **Visual state comparison**: Option to use visual similarity instead of DOM comparison
