# Loading Screens Implementation Guide

## Overview
This guide documents the comprehensive implementation of loading screens across the getJOBS app. Loading screens provide visual feedback to users during asynchronous operations (database saves, API calls, data fetches) to prevent confusion and improve UX.

## Existing Loading Components

### 1. LoadingWidget (Simple, Inline)
**Location:** `lib/widgets/common/common_widgets.dart`
**Use Case:** Full-screen loading with optional message
**Features:**
- Centered circular progress indicator
- Optional text message below spinner
- Inherits app theme colors
```dart
LoadingWidget(message: 'Loading your data...')
```

### 2. LoadingOverlay (Overlay on Content)
**Location:** `lib/widgets/common/loading_overlay.dart`
**Use Case:** Loading state that dims background content
**Features:**
- Semi-transparent black overlay (50% opacity)
- Card-based loading UI in center
- Prevents user interaction with background
```dart
LoadingOverlay(
  isLoading: _isLoading,
  message: 'Saving your profile...',
  child: YourContent()
)
```

## Implementation Pattern

### Standard Loading Pattern (Used in job_matching_screen.dart)

```dart
class MyScreen extends StatefulWidget {
  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen> {
  bool _isLoading = true; // Default true for initial load
  
  @override
  void initState() {
    super.initState();
    _loadData(); // Call async method
  }
  
  Future<void> _loadData() async {
    if (!mounted) return;
    
    try {
      // Connectivity check
      if (!await checkConnectivity(context, 
          message: 'Cannot load without internet')) {
        setState(() => _isLoading = false);
        return;
      }
      
      // Actual async operation
      final data = await _dbService.fetchData();
      
      // Update UI
      if (mounted) {
        setState(() {
          _myData = data;
          _isLoading = false;
        });
      }
    } catch (e) {
      debugPrint('Error: $e');
      if (mounted) {
        setState(() => _isLoading = false);
        SnackbarHelper.showError(context, 'Failed to load data');
      }
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('My Screen')),
      body: _isLoading
          ? const LoadingWidget(message: 'Loading your data...')
          : _buildContent(), // Show actual content when loaded
    );
  }
}
```

### For Operations with User Actions (Not Just Init)

```dart
Future<void> _saveProfile() async {
  setState(() => _isLoading = true);
  
  try {
    await _dbService.updateProfile(_profileData);
    
    if (mounted) {
      setState(() => _isLoading = false);
      SnackbarHelper.showSuccess(context, 'Profile saved!');
    }
  } catch (e) {
    if (mounted) {
      setState(() => _isLoading = false);
      SnackbarHelper.showError(context, 'Failed to save profile');
    }
  }
}
```

### For Overlay Loading (Dialog-style)

```dart
Widget build(BuildContext context) {
  return LoadingOverlay(
    isLoading: _isLoading,
    message: 'Processing your request...',
    child: YourMainContent(),
  );
}
```

## Screens Needing Loading Implementation

### ✅ JOB SEEKERS

| Screen | Current Status | Issue Type | Priority |
|--------|---|---|---|
| job_seekers_home.dart | ⚠️ Partial | Recommendations loading | HIGH |
| job_matching_screen.dart | ✅ Done | CV matching | HIGH |
| application_management_screen.dart | ✅ Partial | App fetch/update | HIGH |
| job_seekers/cv_builder_screen.dart | ❌ None | CV save/update | HIGH |
| job_seekers/video_resume_screen.dart | ⚠️ Partial | Video upload | MEDIUM |
| job_seekers/career_roadmap_screen.dart | ❌ None | Data fetch | MEDIUM |
| job_seekers/application_history_screen.dart | ❌ None | History fetch | MEDIUM |
| edit_profile_screen.dart | ❌ None | Profile save | HIGH |

### ✅ EMPLOYERS

| Screen | Current Status | Issue Type | Priority |
|--------|---|---|---|
| job_posting_screen.dart | ❌ None | Job create/update | HIGH |
| job_management_screen.dart | ⚠️ Partial | Job list fetch | HIGH |
| application_review_screen.dart | ⚠️ Partial | Application fetch/AI | HIGH |
| interview_scheduling_screen.dart | ❌ None | Schedule save | MEDIUM |
| admin_approval_screen.dart | ❌ None | Data fetch | HIGH |

### ✅ TRAINERS

| Screen | Current Status | Issue Type | Priority |
|--------|---|---|---|
| courses_screen.dart | ❌ None | Course fetch/create | HIGH |
| trainer_application_screen.dart | ❌ None | App fetch | MEDIUM |
| live_sessions_screen.dart | ❌ None | Session fetch | MEDIUM |

### ✅ ADMIN

| Screen | Current Status | Issue Type | Priority |
|--------|---|---|---|
| admin_portal_screen.dart | ❌ None | Data sync | HIGH |
| admin_approval_screen.dart | ❌ None | Approval processing | HIGH |
| user_management_screen.dart | ❌ None | User data fetch | HIGH |

### ✅ OTHER SCREENS

| Screen | Current Status | Issue Type | Priority |
|--------|---|---|---|
| login_screen.dart | ❌ None | Auth | HIGH |
| signup_screen.dart | ❌ None | User creation | HIGH |
| search_screen.dart | ❌ None | Search/fetch | MEDIUM |
| rating_submission_screen.dart | ❌ None | Rating save | MEDIUM |

## Implementation Checklist

### Phase 1: High Priority Job Seeker Screens (Days 1-2)
- [ ] edit_profile_screen.dart - Profile save operations
- [ ] cv_builder_screen.dart - CV save/update operations
- [ ] application_history_screen.dart - History fetch
- [ ] career_roadmap_screen.dart - Data fetch
- [ ] job_seekers_home.dart - Complete recommendations loading

### Phase 2: High Priority Employer Screens (Days 3-4)
- [ ] job_posting_screen.dart - Job post/update creation
- [ ] job_management_screen.dart - Job list operations
- [ ] application_review_screen.dart - Application fetch and analysis
- [ ] admin_approval_screen.dart - Approval processing

### Phase 3: Auth & Common Screens (Day 5)
- [ ] login_screen.dart - Login/auth
- [ ] signup_screen.dart - Registration
- [ ] rating_submission_screen.dart - Rating save

### Phase 4: Trainer & Admin Screens (Day 6-7)
- [ ] courses_screen.dart - Course operations
- [ ] live_sessions_screen.dart - Session loading
- [ ] Admin portal screens

### Phase 5: Media Operations (Day 8)
- [ ] Complete video_resume_screen.dart improvements
- [ ] Image upload screens
- [ ] File operations

## Code Examples by Operation Type

### Example 1: Simple Data Fetch (CV Builder Save)
```dart
class _CVBuilderState extends State<CVBuilderScreen> {
  bool _isSaving = false;
  
  Future<void> _saveCV() async {
    setState(() => _isSaving = true);
    
    try {
      final user = _authService.getCurrentUser();
      if (user == null) throw Exception('Not authenticated');
      
      await _dbService.saveCV(
        userId: user.uid,
        cvData: _cvData,
      );
      
      if (mounted) {
        setState(() => _isSaving = false);
        SnackbarHelper.showSuccess(context, 'CV saved successfully!');
      }
    } catch (e) {
      if (mounted) {
        setState(() => _isSaving = false);
        SnackbarHelper.showError(context, 'Failed to save CV: $e');
      }
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: LoadingOverlay(
        isLoading: _isSaving,
        message: 'Saving your CV...',
        child: Column(
          children: [
            // CV form content
            StandardButton(
              label: 'Save CV',
              onPressed: _isSaving ? null : _saveCV,
            ),
          ],
        ),
      ),
    );
  }
}
```

### Example 2: Job Posting (Complex with Validation)
```dart
Future<void> _publishJob() async {
  if (!_validateForm()) {
    SnackbarHelper.showError(context, 'Please fill all required fields');
    return;
  }
  
  setState(() => _isPublishing = true);
  
  try {
    // Check connectivity
    if (!await checkConnectivity(context)) {
      setState(() => _isPublishing = false);
      return;
    }
    
    final user = _authService.getCurrentUser();
    if (user == null) throw Exception('Not authenticated');
    
    // Prepare job data
    final jobData = {
      'employerId': user.uid,
      'jobTitle': _titleController.text,
      'description': _descriptionController.text,
      'requiredSkills': _selectedSkills,
      'budget': _budgetController.text,
      'createdAt': DateTime.now(),
    };
    
    // Create or update job
    String jobId;
    if (_isEditing && _jobId != null) {
      await _dbService.updateJob(jobId: _jobId!, data: jobData);
      jobId = _jobId!;
    } else {
      final doc = await _dbService.createJob(jobData);
      jobId = doc.id;
    }
    
    // Success
    if (mounted) {
      setState(() => _isPublishing = false);
      SnackbarHelper.showSuccess(context, 'Job published successfully!');
      Navigator.pop(context);
    }
  } catch (e) {
    debugPrint('Error publishing job: $e');
    if (mounted) {
      setState(() => _isPublishing = false);
      SnackbarHelper.showError(context, 'Failed to publish job: $e');
    }
  }
}

@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: Text(_isEditing ? 'Edit Job' : 'Post Job')),
    body: LoadingOverlay(
      isLoading: _isPublishing,
      message: _isEditing ? 'Updating job...' : 'Publishing job...',
      child: Form(
        key: _formKey,
        child: ListView(
          padding: EdgeInsets.all(16),
          children: [
            // Form fields...
            StandardButton(
              label: _isEditing ? 'Update Job' : 'Publish Job',
              onPressed: _isPublishing ? null : _publishJob,
            ),
          ],
        ),
      ),
    ),
  );
}
```

### Example 3: Application Review with AI Analysis
```dart
class _ApplicationReviewState extends State<ApplicationReviewScreen> {
  bool _isLoading = true;
  bool _isAnalyzing = false;
  
  @override
  void initState() {
    super.initState();
    _loadApplication();
  }
  
  Future<void> _loadApplication() async {
    try {
      final appDoc = await _dbService.getApplication(widget.applicationId);
      final candidateDoc = await _dbService.getUser(appDoc.userId);
      final jobDoc = await _dbService.getJob(widget.jobId);
      
      if (mounted) {
        setState(() {
          _application = appDoc;
          _candidateProfile = candidateDoc;
          _jobData = jobDoc;
          _isLoading = false;
        });
      }
    } catch (e) {
      if (mounted) {
        setState(() => _isLoading = false);
        SnackbarHelper.showError(context, 'Failed to load application');
      }
    }
  }
  
  Future<void> _analyzeWithAI() async {
    setState(() => _isAnalyzing = true);
    
    try {
      final matchResult = await _aiService.matchJobToCandidate(
        jobId: widget.jobId,
        candidateId: _application!.userId,
        candidateProfile: _candidateProfile,
        jobRequirements: {
          'title': _jobData?['jobTitle'],
          'skills': _jobData?['requiredSkills'],
        },
      );
      
      if (mounted) {
        setState(() {
          _aiAnalysis = matchResult;
          _isAnalyzing = false;
        });
      }
    } catch (e) {
      if (mounted) {
        setState(() => _isAnalyzing = false);
        SnackbarHelper.showError(context, 'AI analysis failed: $e');
      }
    }
  }
  
  @override
  Widget build(BuildContext context) {
    if (_isLoading) {
      return Scaffold(
        appBar: AppBar(title: Text('Application')),
        body: const LoadingWidget(
          message: 'Loading application details...',
        ),
      );
    }
    
    return Scaffold(
      appBar: AppBar(title: Text('${_candidateProfile?['fullName']} Application')),
      body: LoadingOverlay(
        isLoading: _isAnalyzing,
        message: 'Analyzing candidate fit...',
        child: ListView(
          children: [
            // Application details...
            StandardButton(
              label: 'Analyze with AI',
              onPressed: _isAnalyzing ? null : _analyzeWithAI,
            ),
            if (_aiAnalysis != null) ...[
              // AI analysis results...
            ],
          ],
        ),
      ),
    );
  }
}
```

## Best Practices

### ✅ DO:
- Always check `if (mounted)` before calling `setState()` after async operations
- Show descriptive messages that tell users what's happening
- Use `_isLoading = true` at start of operation, `= false` at end
- Handle errors gracefully with try-catch-finally patterns
- Check connectivity before network operations
- Disable buttons/interactions while loading
- Use consistent LoadingWidget or LoadingOverlay

### ❌ DON'T:
- Forget to set `_isLoading = false` in catch/finally blocks
- Use generic "Loading..." messages
- Leave loading indefinitely (set timeout)
- Show loading on every setState call
- Have multiple overlapping loading states
- Perform async operations without error handling

## Common Mistakes & Solutions

### Mistake 1: Forgot to Turn Off Loading on Error
```dart
// BAD
try {
  await _dbService.save(data);
  setState(() => _isLoading = false);
} catch (e) {
  SnackbarHelper.showError(context, 'Error: $e');
  // Forgot to set _isLoading = false!
}

// GOOD
try {
  await _dbService.save(data);
} catch (e) {
  debugPrint('Error: $e');
} finally {
  if (mounted) {
    setState(() => _isLoading = false);
  }
}
```

### Mistake 2: setState on Unmounted Widget
```dart
// BAD
Future<void> _load() async {
  final data = await _dbService.fetch();
  setState(() => _myData = data); // Might error if widget unmounted
}

// GOOD
Future<void> _load() async {
  final data = await _dbService.fetch();
  if (mounted) {
    setState(() => _myData = data);
  }
}
```

### Mistake 3: Loading State Not Checked in Build
```dart
// BAD
@override
Widget build(BuildContext context) {
  return _buildContent(); // Doesn't check _isLoading!
}

// GOOD
@override
Widget build(BuildContext context) {
  return _isLoading
      ? const LoadingWidget()
      : _buildContent();
}
```

## Testing Loading Screens

### Manual Test Checklist:
- [ ] Loading appears immediately on action
- [ ] Message is clear and descriptive
- [ ] Loading dismisses on success
- [ ] Loading dismisses on error
- [ ] User cannot interact during loading (buttons disabled)
- [ ] No stuck/infinite loading states
- [ ] Works on slow networks (test with throttling)
- [ ] Handles network disconnection gracefully

### Testing with Network Throttling:
1. Enable network throttling in device dev tools
2. Simulate slow 2G/3G/4G speeds
3. Verify loading appears and dismisses correctly
4. Verify error handling works

## Maintenance & Future Improvements

### Future Enhancements:
1. **Animated Loading Messages** - Cycle through messages: "Loading...", "Still loading...", "Almost done..."
2. **Progress Indicators** - Show % complete for long operations
3. **Timeout Handling** - Auto-dismiss after 30s with error if not complete
4. **Skeleton Loaders** - Show placeholder UI instead of blank screen
5. **Operation Queuing** - Handle multiple async operations simultaneously

### Monitoring:
- Add analytics to track: operation duration, failure rates
- Monitor for slow operations (> 5 seconds)
- Alert on operations that exceed timeout

## Support & Questions

For questions or issues with loading screens, consult:
1. This guide's "Common Mistakes" section
2. Existing implementations (job_matching_screen.dart)
3. LoadingWidget or LoadingOverlay source code
