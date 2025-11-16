# Developer Quick Start Guide

## 5-Minute Setup

### Step 1: Add API Key
```javascript
// Line ~1250 in chinese-learner-enhanced.html
const apiKey = "YOUR_GOOGLE_AI_API_KEY_HERE";
```

Get key: https://ai.google.dev/

### Step 2: Open in Browser
```bash
# Simply double-click the HTML file, or:
open chinese-learner-enhanced.html
```

### Step 3: Verify
- ✓ Roadmap displays 8 units
- ✓ Click lesson 1.1
- ✓ Answer questions
- ✓ Progress saves on refresh

**Done!** App is fully functional.

---

## Customization Examples

### Add New Lesson (5 minutes)

```javascript
// In CURRICULUM_DATA object, add:
'u9l1': {
    id: 'u9l1',
    title: 'Your New Lesson',
    quizQuestions: [
        {
            id: 'q1',
            type: 'matchText',
            prompt: 'What does this mean?',
            hanzi: '新词',
            pinyin: 'xīn cí',
            english: 'New word',
            options: [
                {text: 'New word'},
                {text: 'Old word'},
                {text: 'Random word'}
            ],
            correctAnswer: 0
        },
        // Add 2 more questions
    ]
}

// In ROADMAP_STRUCTURE, add:
{
    id: 'u9',
    title: 'Unit 9: Your Topic',
    color: 'var(--color-blue)',
    lessons: ['u9l1', 'u9l2', ...] // Add 7 lessons
}
```

### Change Colors (2 minutes)

```css
/* Top of <style> section */
:root {
    --color-bg: #111827;        /* Dark background */
    --color-card: #1f2937;      /* Card background */
    --color-green: #10b981;     /* Success color */
    --color-red: #ef4444;       /* Error color */
    --color-blue: #3b82f6;      /* Primary accent */
}
```

### Add Question Type (15 minutes)

```javascript
// 1. Add to question data:
{
    type: 'matchAudio',  // Your new type
    prompt: 'Listen and select',
    audioUrl: 'path/to/audio.mp3',
    options: [...],
    correctAnswer: 0
}

// 2. Create render function:
function createMatchAudioOption(option, index, question) {
    const button = document.createElement('button');
    button.className = 'option-button';
    button.onclick = () => handleAnswerSelect(index, question.correctAnswer);
    button.innerHTML = `
        <div class="option-content-text">
            ${option.text}
        </div>`;
    return button;
}

// 3. Add to renderCurrentQuestion():
if (question.type === 'matchAudio') {
    optionButton = createMatchAudioOption(option, index, question);
}
```

### Disable Images (1 minute)

```javascript
// Option 1: Use matchText only
// Just ensure all questions have type: 'matchText'

// Option 2: Mock image generation
function generateImage(prompt, imgElement, loaderElement, errorElement) {
    loaderElement.classList.add('hidden');
    errorElement.textContent = '🖼️ Image placeholder';
    errorElement.classList.remove('hidden');
}
```

---

## Architecture Overview

### State Management
```javascript
state = {
    currentQuestionIndex: 0,        // 0-2 per lesson
    showFeedback: false,            // Is feedback panel visible?
    isCorrect: false,               // Was last answer correct?
    quizComplete: false,            // Lesson finished?
    imageCache: {},                 // Memoized generated images
    currentLessonData: null,        // Active lesson object
    lessonProgress: {}              // {u1l1: 'completed', ...}
}
```

### Data Flow
```
User clicks lesson
    ↓
handleStartLesson(lessonId)
    ↓
state.currentLessonData = CURRICULUM_DATA[lessonId]
    ↓
renderCurrentQuestion()
    ↓
User selects answer
    ↓
handleAnswerSelect(index, correctIndex)
    ↓
updateFeedbackPanel() + show panel
    ↓
User clicks continue
    ↓
handleContinue()
    ↓
If more questions: renderCurrentQuestion()
    ↓
Else: renderQuizComplete() + save progress
```

### Rendering Pipeline
```
renderRoadmap()
├─ Loads from ROADMAP_STRUCTURE
├─ Checks state.lessonProgress
├─ Generates unit containers
└─ Creates lesson node buttons

renderCurrentQuestion()
├─ Gets question from currentLessonData
├─ Updates DOM elements
├─ Creates option buttons
└─ Triggers image generation (if needed)

renderQuizComplete()
├─ Marks lesson complete
├─ Saves to localStorage
└─ Shows completion screen
```

---

## Key Functions Reference

### Navigation
```javascript
handleStartLesson(lessonId)     // Enter lesson
handleGoToRoadmap()              // Return to roadmap
handleContinue()                 // Next question or complete
```

### Quiz Logic
```javascript
handleAnswerSelect(selectedIndex, correctIndex)  // Process answer
updateFeedbackPanel(isCorrect)                   // Show result
renderCurrentQuestion()                          // Display question
updateProgressBar()                              // Update visual progress
```

### Rendering
```javascript
renderRoadmap()                  // Build lesson selector
createOptionButton(...)          // Generate answer button
renderQuizComplete()             // Show completion
```

### Persistence
```javascript
loadProgress()                   // From localStorage on init
saveProgress()                   // To localStorage on complete
```

### Images
```javascript
generateImage(prompt, img, loader, error)  // Google AI API
```

---

## Common Modifications

### Change Number of Questions Per Lesson
```javascript
// Default: 3 questions
// To change: Just add more questions to quizQuestions array

'u1l1': {
    quizQuestions: [
        // Add as many as you want
        {id: 'q1', ...},
        {id: 'q2', ...},
        {id: 'q3', ...},
        {id: 'q4', ...},  // Just keep adding
        {id: 'q5', ...},
    ]
}
```

### Add Audio to All Vocabulary
```javascript
// In renderCurrentQuestion(), after setting text:
dom.promptHanzi.textContent = question.hanzi;
dom.promptPinyin.textContent = question.pinyin;

// Auto-play audio
if (question.audioUrl) {
    const audio = new Audio(question.audioUrl);
    audio.play();
}

// Or trigger on button click (already implemented with TTS)
```

### Track More Analytics
```javascript
// Add to handleAnswerSelect:
function handleAnswerSelect(selectedIndex, correctIndex) {
    // Existing code...
    
    // Add tracking:
    const analytics = {
        lessonId: state.currentLessonData.id,
        questionId: question.id,
        isCorrect: selectedIndex === correctIndex,
        timestamp: Date.now()
    };
    
    // Save to array
    const history = JSON.parse(localStorage.getItem('answerHistory') || '[]');
    history.push(analytics);
    localStorage.setItem('answerHistory', JSON.stringify(history));
}
```

### Add Achievement System
```javascript
// Check milestones after saving progress
function saveProgress() {
    localStorage.setItem('chineseLearnerProgress', JSON.stringify(state.lessonProgress));
    
    // Check achievements
    const completed = Object.keys(state.lessonProgress).length;
    
    if (completed === 1) {
        showAchievement('First Lesson!', '🎯');
    } else if (completed === 7) {
        showAchievement('Unit 1 Complete!', '🎓');
    } else if (completed === 28) {
        showAchievement('Halfway There!', '🚀');
    } else if (completed === 56) {
        showAchievement('HSK 1-2 Mastered!', '🏆');
    }
}

function showAchievement(title, emoji) {
    alert(`${emoji} ${title}`);  // Replace with better UI
}
```

---

## Performance Optimizations

### Pre-generate Images
```javascript
// Instead of runtime generation:
const IMAGE_LIBRARY = {
    'rice': 'data:image/png;base64,iVBORw0KG...',
    'water': 'data:image/png;base64,iVBORw0KG...',
    // Pre-generate all images and embed
};

function generateImage(prompt, imgElement, loaderElement, errorElement) {
    const imageKey = prompt.split(' ')[0]; // Extract key
    if (IMAGE_LIBRARY[imageKey]) {
        imgElement.src = IMAGE_LIBRARY[imageKey];
        imgElement.classList.remove('hidden');
        loaderElement.classList.add('hidden');
    }
}
```

### Lazy Load Units
```javascript
// Only load lesson data when unit is clicked
const CURRICULUM_DATA = {};  // Start empty

function loadUnit(unitId) {
    if (!CURRICULUM_DATA[unitId]) {
        // Fetch from external JSON
        fetch(`/data/${unitId}.json`)
            .then(r => r.json())
            .then(data => {
                CURRICULUM_DATA[unitId] = data;
                renderUnit(unitId);
            });
    }
}
```

### Add Service Worker
```javascript
// sw.js
self.addEventListener('install', (event) => {
    event.waitUntil(
        caches.open('chinese-learner-v1').then((cache) => {
            return cache.addAll([
                '/chinese-learner-enhanced.html',
                '/images/cached-image-1.png',
                // Add all assets
            ]);
        })
    );
});

self.addEventListener('fetch', (event) => {
    event.respondWith(
        caches.match(event.request).then((response) => {
            return response || fetch(event.request);
        })
    );
});
```

---

## Testing Checklist

### Functionality Tests
```
□ All 56 lessons load
□ All 168 questions display
□ Answer selection works
□ Feedback panel appears
□ Progress saves to localStorage
□ Progress loads on refresh
□ Roadmap shows completed lessons
□ Quiz complete screen displays
□ Return to roadmap works
□ Audio playback works
□ Images generate (if API key set)
```

### Browser Compatibility
```
□ Chrome (latest)
□ Firefox (latest)
□ Safari (latest)
□ Edge (latest)
□ Mobile Safari (iOS)
□ Mobile Chrome (Android)
```

### Error Handling
```
□ Missing API key → Graceful fallback
□ Image generation fails → Shows error message
□ localStorage disabled → Still functional
□ Network offline → Works (if no images)
```

---

## Deployment Options

### Option 1: Static Hosting (Easiest)
```bash
# Netlify
drag and drop chinese-learner-enhanced.html to netlify.com/drop

# Vercel
vercel --prod

# GitHub Pages
git add .
git commit -m "Deploy Chinese learner"
git push origin main
# Enable GitHub Pages in repo settings
```

### Option 2: Self-Hosted
```bash
# Any web server
python3 -m http.server 8000
# Visit: localhost:8000/chinese-learner-enhanced.html
```

### Option 3: Electron App
```javascript
// main.js
const { app, BrowserWindow } = require('electron');

function createWindow() {
    const win = new BrowserWindow({
        width: 420,
        height: 800,
        webPreferences: {
            nodeIntegration: true
        }
    });
    
    win.loadFile('chinese-learner-enhanced.html');
}

app.whenReady().then(createWindow);
```

---

## Troubleshooting

### Images Not Loading
```javascript
// Check 1: API key set?
console.log(apiKey); // Should not be "YOUR_API_KEY_HERE"

// Check 2: Network requests succeeding?
// Open DevTools → Network tab → Look for API calls

// Check 3: Quotas exceeded?
// Google AI has rate limits, check console for errors

// Quick fix: Disable images
// Remove all matchImageAndText and matchImage questions
```

### Progress Not Saving
```javascript
// Check localStorage access
try {
    localStorage.setItem('test', '123');
    console.log('localStorage works');
} catch (e) {
    console.error('localStorage blocked:', e);
    // Use in-memory fallback
}
```

### Slow Performance
```javascript
// Option 1: Reduce image quality
parameters: { sampleCount: 1, quality: 'draft' }

// Option 2: Pre-generate images
// See "Pre-generate Images" section above

// Option 3: Lazy load units
// See "Lazy Load Units" section above
```

---

## File Structure for Multi-File Version

```
chinese-learner/
├── index.html              (Main app shell)
├── css/
│   └── styles.css          (Extracted styles)
├── js/
│   ├── curriculum.js       (CURRICULUM_DATA)
│   ├── state.js            (State management)
│   ├── render.js           (Rendering functions)
│   ├── handlers.js         (Event handlers)
│   └── api.js              (Image generation)
├── data/
│   ├── unit1.json          (Lesson data)
│   ├── unit2.json
│   └── ...
├── images/
│   └── (Pre-generated images)
└── sw.js                   (Service worker)
```

---

## Extension Ideas

### 1. Spaced Repetition
```javascript
// Add review dates
state.lessonProgress = {
    'u1l1': {
        completed: true,
        lastReview: Date.now(),
        nextReview: Date.now() + (7 * 24 * 60 * 60 * 1000) // 7 days
    }
};

// Show review indicator
if (needsReview(lesson)) {
    node.innerHTML += '<span class="review-badge">📚</span>';
}
```

### 2. Difficulty Levels
```javascript
// Add difficulty to questions
{
    id: 'q1',
    difficulty: 'easy',  // easy | medium | hard
    // ... rest of question
}

// Track user performance
if (averageAccuracy > 90) {
    showMoreHardQuestions();
}
```

### 3. Multiplayer
```javascript
// Add Firebase/Supabase
const db = firebase.firestore();

// Leaderboard
function updateLeaderboard(userId, score) {
    db.collection('scores').add({
        userId,
        score,
        timestamp: Date.now()
    });
}

// Challenge friends
function sendChallenge(friendId, lessonId) {
    db.collection('challenges').add({
        from: currentUserId,
        to: friendId,
        lesson: lessonId
    });
}
```

---

## Performance Benchmarks

### Target Metrics
```
Initial Load:       < 2s
Lesson Load:        < 0.5s
Image Generation:   < 5s per image
Answer Response:    < 100ms
Progress Save:      < 50ms
Memory Usage:       < 50MB
```

### Optimization Tips
1. **Images**: Pre-generate or use placeholders
2. **Data**: Lazy load units as needed
3. **Animations**: Use CSS transforms (GPU accelerated)
4. **Storage**: Use IndexedDB for large datasets
5. **Bundle**: Minify HTML/CSS/JS for production

---

## Support & Resources

### Documentation
- Implementation Guide: `IMPLEMENTATION_GUIDE.md`
- Visual Roadmap: `VISUAL_ROADMAP.md`
- This file: `DEVELOPER_GUIDE.md`

### External Resources
- Google AI API: https://ai.google.dev/
- Web Speech API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API
- localStorage Guide: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

### Community
- Open issues for bugs
- Submit PRs for improvements
- Share customizations

---

## License & Attribution

This is an open educational resource. Feel free to:
- ✓ Modify for personal/educational use
- ✓ Deploy on your own domain
- ✓ Extend with new features
- ✓ Share with learners

Attribution appreciated but not required.

---

**Questions?** Check the full implementation guide or examine the code comments.
**Contributions?** Fork, modify, and share your improvements!
**Issues?** Debug using browser DevTools console.
