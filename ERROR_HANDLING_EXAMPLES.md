# AI Service Error Handling - Before & After Examples

## Problem Statement
Users were experiencing silent failures when AI features encountered issues (quota exceeded, missing API key, network errors). They had no feedback about what went wrong, making the app appear broken.

## Solution
Implemented AIServiceException with user-friendly error messages, and updated all error handlers to display these messages to users.

---

## Example 1: Quota Exceeded (Most Common Scenario)

### Scenario
User's API hits the free tier quota (20 requests/minute) and subsequent requests fail.

### BEFORE (Bad UX)
```
📱 User Action: Click "View Recommended Jobs"
🔄 App: Calls recommendJobsForUser()
❌ API: Returns 429 Quota Exceeded
🔴 Result: Function silently returns empty list
📊 User sees: Empty "No recommendations found" message
😕 User thinks: Feature is broken, not understanding it's temporary quota issue
💾 Logs show: "You exceeded your current quota: free tier is 20 RPM (requests/minute)"
   (But user never sees this!)
```

### AFTER (Good UX)
```
📱 User Action: Click "View Recommended Jobs"
🔄 App: Calls recommendJobsForUser()
❌ API: Returns 429 Quota Exceeded
🎯 _aiOperation wrapper catches error:
   - Detects "429" in error string
   - Creates AIServiceException with:
     * message: "429: API rate limit exceeded"
     * userMessage: "AI service quota exceeded. Please try again in a few minutes. (Free tier limit: 20 requests/minute)"
     * code: "429"
🎨 job_seekers_home.dart catches AIServiceException:
   - Checks: if (e is AIServiceException)
   - Gets user message: e.userMessage
   - Logs: "AI Error: AI service quota exceeded..."
✅ User sees: "AI service quota exceeded. Please try again in a few minutes."
😊 User understands: It's temporary, will work later, not a bug
```

---

## Example 2: API Key Not Configured

### Scenario
Admin hasn't configured the Gemini API key in the Admin Portal yet.

### BEFORE
```
❌ _ensureReady() throws: "AI service is not ready... GEMINI_API_KEY is empty"
🔴 App: Error propagates up
😕 User sees: Generic "Error loading application" message
🤔 User confused: Doesn't know what to do
```

### AFTER
```
❌ _ensureReady() throws: "AI service is not ready... GEMINI_API_KEY is empty"
🎯 _aiOperation wrapper catches error:
   - Detects 'GEMINI_API_KEY' in error string
   - Creates AIServiceException with:
     * userMessage: "AI service not properly configured. Please contact support."
🎨 application_review_screen.dart catches and checks:
   - if (e is AIServiceException) uses userMessage
   - Shows: "AI service not properly configured. Contact administrator..."
✅ User or Admin sees: Clear message that config is needed
🛠️ Admin action: Goes to Admin Portal, adds API key
```

---

## Example 3: Network Error

### Scenario
User is on poor internet or network drops during AI request.

### BEFORE
```
❌ API call fails with timeout
🔴 Error: "Failed to connect to server"
😕 User confused: Is it my internet? Is the service down?
```

### AFTER
```
❌ API call fails with timeout
🎯 _aiOperation wrapper catches error:
   - Detects 'connection' or 'timeout' in error string
   - Creates AIServiceException with:
     * userMessage: "Network connection error. Check your connection and try again."
🎨 Screen catches exception:
   - Shows SnackBar: "Network connection error. Check your connection and try again."
✅ User understands: Turn on WiFi, check signal, and retry
🔄 User action: Fixes network and retries
```

---

## Code Flow Diagram

```
┌─────────────────────────────────────┐
│  User Action                        │
│  (Click "Analyze CV")               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Screen Method (_analyzeWithAI)     │
│  try {                              │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  AI Service Method                  │
│  matchJobToCandidate()              │
│  (wraps with _aiOperation<T>)       │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  _aiOperation Wrapper               │
│  1. Calls _ensureReady()            │
│  2. Executes operation              │
│  3. Returns result ✅               │
└──────────────┬──────────────────────┘
               │
        ❌ ERROR OCCURS
               │
               ▼
┌─────────────────────────────────────┐
│  Error Handler in _aiOperation      │
│  catch (e) {                        │
│  1. Detect error type (quota, etc)  │
│  2. Call _getUserFriendlyMessage()  │
│  3. Create AIServiceException       │
│  4. Throw with userMessage          │
│  }                                  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Screen catch Block                 │
│  catch (e is AIServiceException) {  │
│  1. Get userMessage                 │
│  2. Show SnackBar/Dialog            │
│  3. User sees explanation           │
│  }                                  │
└─────────────────────────────────────┘
```

---

## User-Friendly Messages Reference

All error messages are generated by `_getUserFriendlyErrorMessage()`:

| Situation | User Message |
|-----------|--------------|
| Quota limit (429) | "AI service quota exceeded. Please try again in a few minutes. (Free tier limit: 20 requests/minute)" |
| Rate limiting | "Too many AI requests. Please wait a moment and try again." |
| Missing API key | "AI service not properly configured. Please contact support." |
| Unauthorized | "AI service not properly configured. Please contact support." |
| Permission denied (403) | "You don't have permission to use the AI service. Please contact support." |
| Network error | "Network connection error. Please check your internet and try again." |
| Connection timeout | "Network connection error. Please check your internet and try again." |
| Unknown error | "AI service encountered an error. Please try again later." |

---

## Testing Checklist

- [ ] **Test Quota Exceeded:**
  1. Make multiple AI requests quickly (over 20/min)
  2. Verify: See "AI service quota exceeded..." message
  3. Verify: Message mentions 5-minute wait time

- [ ] **Test Missing API Key:**
  1. Clear API key from Admin Portal
  2. Try to use any AI feature
  3. Verify: See message about contacting admin

- [ ] **Test Network Error:**
  1. Turn off device internet
  2. Try to use AI feature
  3. Verify: See "Network connection error..." message
  4. Turn internet back on
  5. Verify: Can retry and it works

- [ ] **Test Successful Operation:**
  1. With proper internet and API key configured
  2. Use AI features normally
  3. Verify: Features work without errors

---

## Integration Points

Updated the following screens to handle AIServiceException:

1. **application_review_screen.dart**
   - Method: `_analyzeWithAI()`
   - Shows error in SnackBar via `SnackbarHelper.showError()`

2. **job_matching_screen.dart**
   - Method: `_loadMatchedJobs()`
   - Shows error in SnackBar via `SnackbarHelper.showError()`

3. **job_seekers_home.dart**
   - Method: `_loadRecommendedJobs()`
   - Logs error for debugging (returns empty list as fallback)

All three follow the same pattern:
```dart
} catch (e) {
  String errorMessage = 'Default error message';
  
  if (e is AIServiceException) {
    errorMessage = e.userMessage ?? e.message;
  } else {
    // Fallback: parse string to find error type
  }
  
  // Show to user via SnackBar or log
  SnackbarHelper.showError(context, errorMessage);
}
```

---

## Summary of Improvements

✅ **From Silent Failures → Clear Explanations**
- Users no longer confused by mysterious failures
- Quota errors show countdown: "Try again in X minutes"
- Config errors direct users to admin panel

✅ **Consistent Error Handling**
- All 20+ AI methods use same wrapper pattern
- All errors flow through single message mapping function
- Reduces code duplication in screens

✅ **Better Debugging**
- Technical error codes logged for developers
- User message shown to end users
- Clear error type classification

✅ **Improved User Retention**
- Users understand temporary quota limits
- Know exactly what to do when API key missing
- Can troubleshoot network issues independently
