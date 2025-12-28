# Loading Screens - Quick Implementation Checklist

**Use this as a quick reference while implementing loading screens across the app.**

---

## Completed ✅

- [x] login_screen.dart - Button shows loading feedback

---

## High Priority - Week 1

### Day 1-2: Auth & Profile
- [ ] signup_screen.dart - Update button styling (10 min)
  - Location: lib/screens/user/signup_screen.dart
  - Already has `_isLoading` state
  - Just need: Update button to show spinner/text
  - Reference: login_screen.dart pattern

- [ ] edit_profile_screen.dart - Add profile save loading (45 min)
  - Location: lib/screens/user/edit_profile_screen.dart
  - Add state: `bool _isSaving = false;`
  - Operations: Profile update, avatar upload
  - Pattern: LoadingOverlay with "Saving your profile..."

### Day 3-4: Job Seeker Core  
- [ ] cv_builder_screen.dart - Add CV save loading (1 hour)
  - Location: lib/screens/job_seekers/cv_builder_screen.dart
  - Add state: `bool _isSaving = false;`
  - Operations: Save CV, fetch CV
  - Messages: "Saving your CV..." / "Loading your CV..."

- [ ] application_management_screen.dart - Complete loading (30 min)
  - Location: lib/screens/job_seekers/application_management_screen.dart
  - Already has initial loading
  - Add: Status update loading, withdrawal loading
  - Message: "Updating application status..."

- [ ] job_seekers_home.dart - Complete loading (20 min)
  - Location: lib/screens/job_seekers/job_seekers_home.dart
  - Already has recommendations loading
  - Add: Category switch loading
  - Message: "Switching category..."

### Day 5-6: Employer Core
- [ ] job_posting_screen.dart - Add job post loading (1.5 hours)
  - Location: lib/screens/employers/job_posting_screen.dart
  - Add state: `bool _isPublishing = false;`
  - Operations: Create job, update job, payment processing
  - Messages: "Publishing job..." / "Updating job..."
  - Note: Most complex screen - handle multi-step flow

- [ ] application_review_screen.dart - Complete loading (1 hour)
  - Location: lib/screens/employers/application_review_screen.dart
  - Already has AI analysis loading
  - Add: Application fetch, CV download, decision save
  - Messages: "Loading application..." / "Downloading CV..."

- [ ] interview_scheduling_screen.dart - Add schedule loading (30 min)
  - Location: lib/screens/employers/interview_scheduling_screen.dart
  - Add state: `bool _isScheduling = false;`
  - Operations: Save interview schedule
  - Message: "Scheduling interview..."

### Day 7: Other High Priority
- [ ] job_management_screen.dart - Add delete/close loading (45 min)
  - Location: lib/screens/employers/job_management_screen.dart
  - Add states: `bool _isClosing = false;`, `bool _isDeleting = false;`
  - Operations: Close job, delete job, mark as hired
  - Messages: "Closing job..." / "Marking as hired..."

---

## Medium Priority - Week 2

- [ ] video_resume_screen.dart - Complete upload loading (30 min)
  - Already has partial loading
  - Add: Video fetch loading
  - Pattern reference: Already exists, just complete it

- [ ] application_history_screen.dart - Add fetch loading (20 min)
  - Location: lib/screens/job_seekers/application_history_screen.dart
  - Simple list view loading
  - Message: "Loading your applications..."

- [ ] courses_screen.dart - Add course operations loading (45 min)
  - Location: lib/screens/trainers/courses_screen.dart
  - Operations: Fetch courses, create course, update course
  - Messages: "Loading courses..." / "Creating course..."

- [ ] rating_submission_screen.dart - Add rating save loading (20 min)
  - Location: lib/screens/shared/rating_submission_screen.dart
  - Operation: Save rating
  - Message: "Submitting rating..."

- [ ] search_screen.dart - Add search loading (30 min)
  - Location: lib/screens/search/search_screen.dart
  - Operation: Search, fetch results
  - Message: "Searching..."

- [ ] trainer_application_screen.dart - Add app fetch loading (20 min)
  - Location: lib/screens/trainers/trainer_application_screen.dart
  - Operation: Fetch applications
  - Message: "Loading applications..."

- [ ] live_sessions_screen.dart - Add session fetch loading (20 min)
  - Location: lib/screens/trainers/live_sessions_screen.dart
  - Operation: Fetch sessions, join session
  - Message: "Loading sessions..."

- [ ] career_roadmap_screen.dart - Add data fetch loading (20 min)
  - Location: lib/screens/job_seekers/career_roadmap_screen.dart
  - Operation: Fetch roadmap data
  - Message: "Loading your roadmap..."

---

## Low Priority - Week 3+

- [ ] notifications_screen.dart - Fetch loading
- [ ] interview_prep_screen.dart - Content fetch & generate loading
- [ ] Admin portal screens - Various operations
- [ ] Additional UI screens

---

## Implementation Template

**Copy & customize this for each screen:**

```dart
// 1. Add state variable
bool _is[Operation] = false;

// 2. Wrap async operation
Future<void> _[operation]() async {
  setState(() => _is[Operation] = true);
  
  try {
    // Your async code here
    await _dbService.[method]();
    
    if (mounted) {
      setState(() => _is[Operation] = false);
      SnackbarHelper.showSuccess(context, 'Success message');
    }
  } catch (e) {
    debugPrint('Error: $e');
    if (mounted) {
      setState(() => _is[Operation] = false);
      SnackbarHelper.showError(context, 'Error message');
    }
  }
}

// 3. Update UI
LoadingOverlay(
  isLoading: _is[Operation],
  message: '[Operation in progress...]',
  child: YourContent(),
)

// OR for buttons:
StandardButton(
  label: _is[Operation] ? '[Operating...]' : '[Action]',
  onPressed: _is[Operation] ? null : _[operation],
)
```

---

## Common Components to Use

**LoadingWidget** - Simple centered spinner
```dart
const LoadingWidget(message: 'Loading your data...')
```

**LoadingOverlay** - Dims background  
```dart
LoadingOverlay(
  isLoading: _isLoading,
  message: 'Processing...',
  child: YourContent(),
)
```

**StandardButton** - Disable with null
```dart
StandardButton(
  label: 'Save',
  onPressed: _isSaving ? null : _save,
)
```

---

## Quick Checklist Per Screen

When implementing a screen:

1. **Identify Operations**
   - [ ] List all async operations in screen
   - [ ] Estimate how long each takes

2. **Add State**
   - [ ] Create `bool _is[Op] = false;` for each operation
   - [ ] Consider if multiple ops can run simultaneously

3. **Wrap Async Code**
   - [ ] Set state to true at start
   - [ ] Set to false in catch block
   - [ ] Consider finally block for cleanup

4. **Update UI**
   - [ ] Show loading indicator/message
   - [ ] Disable buttons/inputs
   - [ ] Update text (e.g., "Saving..." vs "Save")

5. **Error Handling**
   - [ ] Catch all exceptions
   - [ ] Show error message to user
   - [ ] Always set loading to false

6. **Test**
   - [ ] Manual test: Trigger operation
   - [ ] Verify: Loading appears immediately
   - [ ] Verify: Loading dismisses on success/error
   - [ ] Verify: Button is disabled during loading
   - [ ] Network test: Use 3G throttling

---

## Files Location Reference

```
Core Components:
  lib/widgets/common/common_widgets.dart        (LoadingWidget)
  lib/widgets/common/loading_overlay.dart       (LoadingOverlay)

Job Seeker Screens:
  lib/screens/job_seekers/cv_builder_screen.dart
  lib/screens/job_seekers/job_matching_screen.dart (reference)
  lib/screens/job_seekers/application_management_screen.dart
  lib/screens/job_seekers/job_seekers_home.dart
  lib/screens/job_seekers/career_roadmap_screen.dart
  lib/screens/job_seekers/application_history_screen.dart
  lib/screens/job_seekers/video_resume_screen.dart
  lib/screens/user/edit_profile_screen.dart

Employer Screens:
  lib/screens/employers/job_posting_screen.dart
  lib/screens/employers/job_management_screen.dart
  lib/screens/employers/application_review_screen.dart
  lib/screens/employers/interview_scheduling_screen.dart
  lib/screens/employers/admin_approval_screen.dart
  lib/screens/employers/candidate_suggestions_screen.dart

Auth Screens:
  lib/screens/user/login_screen.dart (✅ DONE)
  lib/screens/user/signup_screen.dart

Trainer Screens:
  lib/screens/trainers/courses_screen.dart
  lib/screens/trainers/trainer_application_screen.dart
  lib/screens/trainers/live_sessions_screen.dart

Other:
  lib/screens/search/search_screen.dart
  lib/screens/shared/rating_submission_screen.dart
  lib/screens/interview_prep_screen.dart
  lib/screens/notifications/notifications_screen.dart
```

---

## Documentation Files

**For detailed patterns & best practices:**
- LOADING_SCREENS_GUIDE.md - How to implement
- LOADING_SCREENS_AUDIT.md - Screen inventory
- LOADING_SCREENS_PROGRESS.md - Track progress
- LOADING_SCREENS_SETUP_COMPLETE.md - Overview

---

## Time Estimates

| Category | Est. Time | Difficulty |
|----------|-----------|------------|
| Simple button loading | 15-20 min | Easy |
| LoadingOverlay on operation | 20-30 min | Easy |
| Multiple operations | 30-45 min | Medium |
| Complex form (job posting) | 1-2 hours | Hard |
| AI analysis with loading | 45-60 min | Medium |
| Multi-step flows | 1+ hours | Hard |

---

## Testing Network Throttling

### Chrome DevTools Method:
1. Open Chrome DevTools (F12)
2. Go to "Network" tab
3. Find dropdown that says "No throttling"
4. Select "Slow 3G"
5. Reload app and test operations

### Device Method:
1. Open device Settings
2. Toggle Airplane Mode ON for 2-3 seconds
3. Toggle Airplane Mode OFF
4. App should show network recovery behavior

---

## Success = Done When:

✅ Loading appears within 100ms of user action  
✅ Loading dismisses when operation completes  
✅ Error message shows if operation fails  
✅ Success message shows if operation succeeds  
✅ Button is disabled during operation  
✅ Works on slow 3G network  
✅ No stuck/infinite loading states  
✅ Code follows established patterns  

---

## Need Help?

1. **How-to:** See LOADING_SCREENS_GUIDE.md
2. **Which screen next?:** See this checklist priority order
3. **Code example:** Look at login_screen.dart or job_matching_screen.dart
4. **Components:** Use LoadingWidget or LoadingOverlay
5. **Pattern:** Copy template above, customize for your screen

---

**This is Phase 1 of a major UX improvement. Each completed screen is a win!**
