# Loading Screens - Implementation Examples

Quick reference for how loading was implemented in each completed screen.

---

## ✅ login_screen.dart - Sign-In Button Feedback

**What was changed:**
- Button now shows spinner during sign-in
- Button text changes to "Signing in..."
- Button disables (cannot click again)
- Gradient and shadow removed during loading

**Code:**
```dart
// State variable
bool _isLoading = false;

// In _handleLogin()
setState(() => _isLoading = true);
try {
  await _authService.signIn(...);
} finally {
  setState(() => _isLoading = false);
}

// In button (onTap)
_isOnline && !_isLoading ? _handleLogin : () {}

// Button children show spinner or icon
_isLoading
    ? SizedBox(
        width: 20, height: 20,
        child: CircularProgressIndicator(strokeWidth: 2)
      )
    : Icon(Icons.login)

// Button text
_isLoading ? 'Signing in...' : 'Sign In'
```

**Result:** User sees spinner icon, text change, and button becomes unclickable

---

## ✅ signup_screen.dart - Account Creation Loading

**What was there already:**
- `bool _isLoading = false;` at line 72
- StandardButton with `onPressed: _isLoading ? null : _submitSignUpForm`
- Button has `isLoading: _isLoading` property
- StandardButton automatically shows spinner when isLoading is true

**Code:**
```dart
StandardButton(
  label: _isCompany ? 'Create Company Account' : 'Create Account',
  type: StandardButtonType.primary,
  onPressed: _isLoading ? null : _submitSignUpForm,
  isLoading: _isLoading,  // ← Automatic spinner + text change
  fullWidth: true,
  icon: Icons.person_add,
)
```

**Result:** Button shows spinner and "Creating account..." text automatically

---

## ✅ edit_profile_screen.dart - Profile Save with Image Upload

**What was there already:**
- Full loading implementation
- Checks `body: _isLoading ? const LoadingWidget(...) : SingleChildScrollView(...)`
- Shows "Saving changes..." message
- Save button disables during loading
- Proper error handling with _isLoading = false

**Code:**
```dart
// Check body
body: _isLoading
    ? const LoadingWidget(message: 'Saving changes...')
    : SingleChildScrollView(
        padding: EdgeInsets.all(AppTheme.spacingM),
        child: Form(...)
      ),

// Button shows loading state
StandardButton(
  label: 'Save Changes',
  icon: Icons.save_outlined,
  onPressed: _saveProfile,
  type: StandardButtonType.primary,
  fullWidth: true,
  isLoading: _isLoading,
)
```

**Result:** Entire body replaced with "Saving changes..." message during save

---

## ✅ cv_builder_screen.dart - Multi-Step CV Builder

**What was added:**
```dart
// Line 34: Add state variable
bool _isSavingCV = false;

// Line 1916: In _saveCV() method, add loading state
setState(() => _isSavingCV = true);

// Line 2056-2061: Error handling with state reset
catch (e) {
  if (mounted) {
    setState(() => _isSavingCV = false);
    // ... show error message
  }
}

// Line 2062-2068: Finally block ensures cleanup
finally {
  if (mounted) {
    setState(() => _isSavingCV = false);
  }
}

// Line 342: Button shows loading feedback
FilledButton.icon(
  onPressed: _isSavingCV ? null : _onNextPressed,  // ← Disable when saving
  icon: Icon(_currentStep < 3 ? Icons.arrow_forward : Icons.save),
  label: Text(
    _isSavingCV ? 'Saving...' : 'Save CV'  // ← Text changes
  ),
)
```

**Result:** Save button shows "Saving..." text and becomes unclickable, then automatically enables on completion/error

---

## ✅ application_management_screen.dart - Application List with Filters

**What was there already:**
- `bool _isLoading = true;` for initial load
- RefreshIndicator: `onRefresh: _loadApplications` for pull-to-refresh
- Proper state management with setState
- Filter chips show application counts
- Shows LoadingWidget or applications list based on _isLoading

**Code:**
```dart
body: _isLoading
    ? const Center(child: CircularProgressIndicator())
    : Column(
        children: [
          // Filter chips
          SingleChildScrollView(
            child: Row(children: _statusFilters.map(...).toList())
          ),
          // Applications list with RefreshIndicator
          Expanded(
            child: RefreshIndicator(
              onRefresh: _loadApplications,
              child: ListView.separated(
                itemBuilder: (context, index) {
                  final app = applications[index];
                  return _ApplicationCard(application: app)
                }
              ),
            ),
          ),
        ],
      ),
```

**Result:** Shows loading spinner initially, then applications list. Users can pull to refresh.

---

## ✅ job_seekers_home.dart - Job Recommendations with FutureBuilder

**What was there already:**
- FutureBuilder automatically handles loading state
- `_recommendedJobsFuture = _loadRecommendedJobs()` in initState
- No additional loading implementation needed
- FutureBuilder shows CircularProgressIndicator while loading

**Code:**
```dart
FutureBuilder<List<_RecommendedJob>>(
  future: _recommendedJobsFuture,
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const SizedBox(
        height: 200,
        child: Center(child: CircularProgressIndicator()),
      );
    }
    // Show jobs
  },
)
```

**Result:** Automatic spinner shown while AI service ranks jobs for user

---

## ✅ job_posting_screen.dart - Post/Update Job

**What was there already:**
- `bool _isLoading = false;` state variable
- `setState(() => _isLoading = true);` at start of _postJob()
- FilledButton.icon with conditional spinner:

**Code:**
```dart
FilledButton.icon(
  onPressed: _isLoading ? null : _postJob,  // ← Disable when loading
  icon: _isLoading
      ? SizedBox(
          width: 20, height: 20,
          child: CircularProgressIndicator(
            strokeWidth: 2,
            color: AppDesignSystem.surface(context),
          ),
        )
      : Icon(_isEdit ? Icons.save : Icons.post_add),
  label: Text(
    _isLoading 
      ? (_isEdit ? 'Updating...' : 'Posting...')  // ← Text changes
      : (_isEdit ? 'Update Job' : 'Post Job'),
  ),
)
```

**Result:** Button shows spinner and changes text during job posting. Shows "Posting..." or "Updating..." based on action.

---

## ✅ application_review_screen.dart - Approve/Reject Applications

**What was added:**
```dart
// Line 61: Add state variable for status updates
bool _isUpdatingStatus = false;

// Line 505: In _updateApplicationStatus(), add loading state
setState(() => _isUpdatingStatus = true);

// Line 582: Error handling with state reset
catch (e) {
  if (mounted) {
    setState(() => _isUpdatingStatus = false);
    SnackbarHelper.showError(context, 'Error updating application: $e');
  }
}

// Lines 1303-1325: Button disabling when updating
StandardButton(
  label: 'Shortlist Candidate',
  icon: Icons.check_circle,
  type: StandardButtonType.primary,
  fullWidth: true,
  isLoading: _isUpdatingStatus,  // ← Show spinner
  onPressed: _isUpdatingStatus ? null : () => _updateApplicationStatus(...),  // ← Disable
)

StandardButton(
  label: 'Reject Application',
  icon: Icons.close,
  type: StandardButtonType.danger,
  fullWidth: true,
  onPressed: _isUpdatingStatus ? null : () => _showRejectDialog(),  // ← Disable
)
```

**Result:** All action buttons (Shortlist, Reject, Schedule Interview) disable during update and show loading spinner

---

## ✅ interview_scheduling_screen.dart - Schedule Interview

**What was there already:**
- `bool _isLoading = false;` state variable
- `setState(() => _isLoading = true);` in _scheduleInterview()
- StandardButton with `isLoading: _isLoading` property

**Code:**
```dart
StandardButton(
  label: 'Schedule Interview',
  onPressed: _scheduleInterview,
  type: StandardButtonType.primary,
  icon: Icons.calendar_today,
  isLoading: _isLoading,  // ← Automatic spinner + disable
  fullWidth: true,
)
```

**Result:** Button shows spinner while scheduling, automatically disables during process

---

## Pattern Comparison

| Screen | Pattern | What Shows | Result |
|--------|---------|-----------|--------|
| login_screen | Button Spinner | "Signing in..." with spinner | Button disables |
| signup_screen | StandardButton | Spinner auto-shown | Button disables |
| edit_profile_screen | Full Screen | "Saving changes..." message | Body replaced |
| cv_builder_screen | Button Text | "Saving..." text | Button disables |
| application_management | Full Screen | CircularProgressIndicator | Initial load |
| job_seekers_home | FutureBuilder | Auto spinner | Jobs load in background |
| job_posting_screen | Button Spinner | "Posting..." or "Updating..." | Button disables |
| application_review | StandardButton | Spinner + disable | Action buttons lock |
| interview_scheduling | StandardButton | Spinner auto-shown | Button disables |

---

## Common Implementation Steps

### Step 1: Add State Variable
```dart
bool _isLoading = false;
```

### Step 2: Wrap Async Operation
```dart
setState(() => _isLoading = true);
try {
  await asyncOperation();
} catch (e) {
  // Handle error
} finally {
  setState(() => _isLoading = false);
}
```

### Step 3: Update UI
```dart
// Option A: Disable button
onPressed: _isLoading ? null : _action

// Option B: Show loading state
isLoading: _isLoading

// Option C: Replace body
body: _isLoading ? LoadingWidget(...) : content

// Option D: Conditional icon
icon: _isLoading ? CircularProgressIndicator() : normalIcon
```

### Step 4: Handle Errors
```dart
catch (e) {
  if (mounted) {
    setState(() => _isLoading = false);
    SnackbarHelper.showError(context, 'Error message');
  }
}
```

---

## Testing Each Screen

### login_screen
1. Tap "Sign In" button
2. Observe spinner appears in button
3. Button text changes to "Signing in..."
4. Button becomes unclickable
5. After sign-in, button returns to normal

### signup_screen
1. Tap "Create Account"
2. Button shows spinner (StandardButton auto-handles)
3. Cannot click multiple times
4. Waits for signup to complete

### edit_profile_screen
1. Tap "Save Changes"
2. Entire body replaced with "Saving changes..."
3. App appears to be processing
4. On completion, pops back to previous screen

### cv_builder_screen
1. On final step, tap "Save CV"
2. Button text changes to "Saving..."
3. Button becomes unclickable
4. On save complete, navigates back

### job_posting_screen
1. Fill job form
2. Tap "Post Job"
3. Button shows spinner with "Posting..." text
4. On success, shows success message
5. Cannot click during posting

### application_review_screen
1. Open application
2. Tap "Shortlist Candidate"
3. Button shows spinner and disables
4. Candidate gets notified
5. Button re-enables after update

### interview_scheduling_screen
1. Fill interview form
2. Tap "Schedule Interview"
3. Button shows spinner
4. Checks for conflicts
5. On success, navigates back

