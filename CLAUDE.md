# CLAUDE.md - HelloChinese Repository Guide

> Comprehensive guide for AI assistants working with the HelloChinese Chinese language learning application

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Documentation Suite](#documentation-suite)
4. [Architecture & Design Patterns](#architecture--design-patterns)
5. [Development Workflows](#development-workflows)
6. [Code Conventions](#code-conventions)
7. [Key Components](#key-components)
8. [State Management](#state-management)
9. [UI/UX Guidelines](#uiux-guidelines)
10. [Testing & Quality Assurance](#testing--quality-assurance)
11. [Common Tasks](#common-tasks)
12. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is HelloChinese?

HelloChinese is a **single-page web application** for learning Chinese (Mandarin) at HSK 1-2 levels. It provides:

- 56 structured lessons across 8 units
- 168 quiz questions covering essential vocabulary
- Interactive learning with audio pronunciation
- Progress tracking with localStorage persistence
- Mobile-first responsive design

### Tech Stack

- **Frontend**: Pure HTML5, CSS3, Vanilla JavaScript (NO frameworks)
- **APIs**: Web Speech API, LocalStorage API, Google AI Imagen API (optional)
- **Deployment**: Single self-contained HTML file (zero build step)
- **Size**: ~88KB total (lightweight)

### Key Characteristics

✅ **Zero Dependencies** - No npm packages, no bundlers, no frameworks
✅ **Single File Architecture** - All code in `chinese-learner-enhanced.html`
✅ **Mobile-First** - Optimized for phones, tablets, and desktop
✅ **Progressive Enhancement** - Graceful degradation of features
✅ **Production Ready** - Polished UI with premium-grade interactions

---

## Codebase Structure

### Repository Layout

```
/home/user/hellochinese/
├── chinese-learner-enhanced.html    [1,708 lines] Main application
├── README.md                        [~550 lines]  Entry point & quick start
├── DEVELOPER_GUIDE.md               [~635 lines]  Technical customization guide
├── IMPLEMENTATION_GUIDE.md          [~395 lines]  Pedagogical rationale
├── VISUAL_ROADMAP.md                [~455 lines]  Complete curriculum map
├── CLAUDE.md                        [This file]   AI assistant guide
├── SCROLLBAR_FIX_SUMMARY.md         [~400 lines]  Recent improvements summary
├── SCROLLBAR_IMPROVEMENTS.md        [~460 lines]  Detailed scrollbar docs
└── hello_chinese.jpg                [28KB]        Project screenshot/branding
```

**Total Documentation**: ~3,100 lines across 7 markdown files

### File Organization

**chinese-learner-enhanced.html** - Monolithic structure:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    /* Lines 7-676: All CSS */
    /* Organized sections:
       - Root variables & reset
       - Layout & components
       - Roadmap screen
       - Quiz interface
       - Feedback panel
       - Custom scrollbars
       - Animations
       - Media queries
    */
  </style>
</head>
<body>
  <!-- Lines 677-1000: HTML Structure -->
  <!-- Three main screens:
       1. Roadmap (learning path)
       2. Quiz interface
       3. Lesson complete
  -->

  <script>
    /* Lines 1001-1708: All JavaScript */
    /* Organized sections:
       - Curriculum data (168 questions)
       - Roadmap structure (8 units)
       - State management
       - DOM references
       - Rendering functions
       - Event handlers
       - Persistence layer
       - Initialization
    */
  </script>
</body>
</html>
```

---

## Documentation Suite

The repository includes a comprehensive documentation ecosystem with 7 markdown files, each serving a distinct purpose. Understanding which file to reference is crucial for effective assistance.

### Documentation Overview

```
Documentation Ecosystem
├── README.md              [Hub] Universal entry point
├── DEVELOPER_GUIDE.md     [Technical Manual] Code customization
├── IMPLEMENTATION_GUIDE.md [Theory] Pedagogical rationale
├── VISUAL_ROADMAP.md      [Atlas] Complete curriculum map
├── CLAUDE.md              [AI Guide] This file
├── SCROLLBAR_FIX_SUMMARY.md [Technical] Recent UI improvements
└── SCROLLBAR_IMPROVEMENTS.md [Technical] Detailed scrollbar guide
```

### File Descriptions

#### 1. README.md - Universal Entry Point

**Purpose**: Navigation hub and quick-start guide for all users

**Target Audience**: Learners, educators, and developers (universal)

**Key Sections**:
- Package inventory (what's included)
- Role-based quick start (2-30 minutes)
- Setup checklist
- API key setup (optional)
- Learning path overview (week-by-week)
- Key features & limitations
- Troubleshooting quick reference
- Common use cases
- FAQs

**When to Reference**:
- User needs quick setup instructions
- User asks "what's included?"
- User needs troubleshooting for common issues
- User wants to understand the learning path timeline

#### 2. DEVELOPER_GUIDE.md - Technical Manual

**Purpose**: Code-level implementation guide for customization and deployment

**Target Audience**: Developers and technical educators

**Key Sections**:
- 5-minute setup (rapid deployment)
- Customization examples (add lessons, change colors, new question types)
- Architecture overview (state management, data flow)
- Key functions reference (API documentation)
- Performance optimizations (caching, lazy loading)
- Testing checklist (QA procedures)
- Deployment options (Netlify, Vercel, GitHub Pages)
- Extension ideas (spaced repetition, gamification)

**When to Reference**:
- User wants to add/modify lessons
- User needs to customize UI/styling
- User asks about deployment options
- User wants to extend functionality
- User needs architecture/state management details
- User asks about performance optimization

#### 3. IMPLEMENTATION_GUIDE.md - Pedagogical Theory

**Purpose**: Explains the learning science and design decisions behind the curriculum

**Target Audience**: Educators, curriculum designers, advanced developers

**Key Sections**:
- Strategic design rationale (learning science principles)
- Complete curriculum breakdown (unit-by-unit)
- Pedagogical features (gamification, dual coding theory)
- Success metrics (what to measure)
- Roadmap for future development
- Technical debt & known limitations (honest assessment)

**When to Reference**:
- User asks "why is it structured this way?"
- User wants to understand learning science principles
- User needs curriculum design rationale
- User asks about HSK coverage
- User wants to know limitations/future plans
- Educator needs pedagogical justification

#### 4. VISUAL_ROADMAP.md - Curriculum Atlas

**Purpose**: Visual learning path showing complete curriculum at a glance

**Target Audience**: Learners and educators

**Key Sections**:
- Complete 56-lesson visual tree (with vocabulary)
- Learning path logic (4-phase progression)
- Daily phrases you'll master (weekly examples)
- Progress milestones (7, 14, 28, 56 lessons)
- Cognitive load design (difficulty progression)
- Spaced repetition schedule (14-day plan)
- Success indicators (early/mid/mastery signals)
- Integration with other learning resources
- Essential sentence patterns (6 core structures)

**When to Reference**:
- User wants to see complete curriculum
- User asks about lesson content
- User needs study planning/scheduling
- User wants to know what phrases they'll learn
- User asks about difficulty progression
- User needs milestone tracking

#### 5. CLAUDE.md - AI Assistant Guide (This File)

**Purpose**: Comprehensive guide for AI assistants working with the codebase

**Target Audience**: AI assistants (like Claude)

**Key Sections**:
- Project overview and tech stack
- Codebase structure and architecture
- Development workflows and conventions
- Code conventions and patterns
- Key components deep-dive
- State management details
- UI/UX guidelines
- Testing & QA procedures
- Common tasks (how-to guides)
- Troubleshooting

**When to Reference**:
- You need to understand codebase architecture
- You're modifying code and need conventions
- You need to explain how components work
- You're debugging issues
- You need development workflow guidance

#### 6. SCROLLBAR_FIX_SUMMARY.md - Recent UI Improvements

**Purpose**: Summary of recent scrollbar polish enhancements

**Key Sections**:
- Quick summary (5 improvements)
- Visual comparison (before/after)
- Technical improvements (CSS additions)
- Browser compatibility matrix
- User experience impact
- Testing checklist

**When to Reference**:
- User asks about scrollbar styling
- User wants to know recent changes
- User needs scrollbar customization examples

#### 7. SCROLLBAR_IMPROVEMENTS.md - Detailed Scrollbar Guide

**Purpose**: Detailed technical guide for scrollbar implementation

**Key Sections**:
- Complete CSS breakdown
- Cross-browser support details
- Performance impact (zero cost)
- Code changes summary
- Customization examples
- Known limitations

**When to Reference**:
- User needs detailed scrollbar implementation
- User wants to modify scrollbar appearance
- User asks about browser compatibility for scrollbars

### Quick Reference by User Role

#### For Learners
1. **Getting Started** → README.md (Quick Start → For Learners)
2. **Study Planning** → VISUAL_ROADMAP.md (Spaced Repetition Schedule)
3. **What Will I Learn?** → VISUAL_ROADMAP.md (Daily Phrases section)
4. **Troubleshooting** → README.md (Troubleshooting Quick Reference)

#### For Educators
1. **Getting Started** → README.md (Quick Start → For Educators)
2. **Complete Curriculum** → VISUAL_ROADMAP.md (At a Glance section)
3. **Pedagogical Rationale** → IMPLEMENTATION_GUIDE.md (Strategic Design)
4. **Success Metrics** → IMPLEMENTATION_GUIDE.md (Success Metrics)
5. **Lesson Content** → VISUAL_ROADMAP.md (unit breakdowns)

#### For Developers
1. **Getting Started** → DEVELOPER_GUIDE.md (5-Minute Setup)
2. **Architecture** → DEVELOPER_GUIDE.md (Architecture Overview) + CLAUDE.md
3. **Adding Lessons** → DEVELOPER_GUIDE.md (Customization Examples)
4. **Deployment** → DEVELOPER_GUIDE.md (Deployment Options)
5. **Code Conventions** → CLAUDE.md (Code Conventions section)
6. **Understanding Why** → IMPLEMENTATION_GUIDE.md (Design Rationale)

#### For AI Assistants
1. **First Time in Repo** → CLAUDE.md (Project Overview)
2. **Modifying Code** → CLAUDE.md (Code Conventions, Common Tasks)
3. **Understanding Curriculum** → VISUAL_ROADMAP.md + IMPLEMENTATION_GUIDE.md
4. **Helping Users** → Route to appropriate doc based on role above
5. **Recent Changes** → SCROLLBAR_FIX_SUMMARY.md

### Documentation Philosophy

This documentation follows these principles:

1. **Signal Density**: Each file serves a distinct purpose with minimal redundancy
2. **Layered Depth**: Quick summaries → detailed explanations
3. **Role-Based Navigation**: Different entry points for different audiences
4. **Cross-Referencing**: Files reference each other appropriately
5. **Comprehensive Coverage**: ~3,100 lines covering all aspects

### AI Assistant Guidelines for Using Documentation

**When a user asks a question, follow this decision tree**:

```
User Question
├─ "How do I get started?" → README.md (appropriate role section)
├─ "How do I modify [feature]?" → DEVELOPER_GUIDE.md (Customization)
├─ "What lessons are included?" → VISUAL_ROADMAP.md (At a Glance)
├─ "Why is it designed this way?" → IMPLEMENTATION_GUIDE.md (Rationale)
├─ "How do I add a lesson?" → DEVELOPER_GUIDE.md + CLAUDE.md
├─ "What will I learn?" → VISUAL_ROADMAP.md (Daily Phrases)
├─ "How long will it take?" → README.md (Learning Path) + VISUAL_ROADMAP.md
├─ "How do scrollbars work?" → SCROLLBAR_FIX_SUMMARY.md
└─ "What are the code conventions?" → CLAUDE.md (Code Conventions)
```

**Key Statistics to Remember** (appears in all docs):
- **56 lessons** across 8 thematic units
- **168 quiz questions** (3 per lesson)
- **~300 vocabulary items** (complete HSK 1-2)
- **3-4 weeks** to complete at 2-3 lessons/day
- **Single-file architecture** (zero dependencies)
- **Production-ready** with premium UI polish

---

## Architecture & Design Patterns

### Application Pattern

**Type**: Single-Page Application (SPA) with screen-based navigation

**Navigation Flow**:
```
Roadmap Screen → Quiz Screen → Lesson Complete → Roadmap Screen
     ↑                                                    ↓
     └────────────────────────────────────────────────────┘
```

**State-Driven Rendering**:
```
User Action → Event Handler → State Update → Render Function → DOM Update
```

### Design Patterns Used

1. **Module Pattern** (Implicit)
   - Single script scope acts as module
   - State encapsulated in closures

2. **Observer Pattern** (Manual)
   - Event listeners on UI elements
   - State changes trigger re-renders

3. **Factory Pattern**
   - `renderQuestion()` creates different question types
   - Dynamic HTML generation based on quiz type

4. **Singleton Pattern**
   - Single `state` object (source of truth)
   - Single `dom` object (cached DOM references)

### Code Organization Principles

- **Separation of Concerns**: Data, rendering, and event handling are separate
- **Single Responsibility**: Each function does one thing
- **Don't Repeat Yourself (DRY)**: Reusable rendering functions
- **Progressive Enhancement**: Core functionality works without optional APIs

---

## Development Workflows

### Local Development

**No build step required** - Just open the HTML file:

```bash
# Option 1: Direct file access
open chinese-learner-enhanced.html

# Option 2: Local server (recommended for testing)
python3 -m http.server 8000
# Then visit: http://localhost:8000/chinese-learner-enhanced.html

# Option 3: VS Code Live Server extension
# Right-click file → "Open with Live Server"
```

### Making Changes

**Workflow**:
1. Open `chinese-learner-enhanced.html` in editor
2. Locate the relevant section (CSS, HTML, or JavaScript)
3. Make changes
4. Save file
5. Refresh browser to test
6. Commit changes to git

**Hot Reload**: Use a live server for automatic refresh on save

### Testing Workflow

**Browser Testing Checklist**:
```
Desktop:
✅ Chrome 90+ (primary development browser)
✅ Firefox 88+ (scrollbar fallbacks)
✅ Safari 14+ (WebKit features)
✅ Edge 90+ (Chromium-based)

Mobile:
✅ iOS Safari (momentum scrolling)
✅ Android Chrome (touch interactions)
✅ Responsive modes (320px, 375px, 414px, 768px, 1024px+)
```

**Feature Testing**:
```javascript
// Test in browser console:

// 1. Check localStorage persistence
localStorage.getItem('chineseLearnerProgress')

// 2. Test speech synthesis
speechSynthesis.speak(new SpeechSynthesisUtterance('你好'))

// 3. Verify smooth scrolling
getComputedStyle(document.documentElement).scrollBehavior // Should be "smooth"

// 4. Check state integrity
console.log(state) // Should show current quiz state
```

### Git Workflow

**Branch Strategy**:
```bash
# Development happens on feature branches with 'claude/' prefix
git checkout -b claude/feature-name-session-id

# Make changes, then:
git add chinese-learner-enhanced.html
git commit -m "Add feature: description"

# Push with retry logic (network issues)
git push -u origin claude/feature-name-session-id
```

**Commit Message Convention**:
```
Good examples:
✅ "Add smooth scrolling to roadmap screen"
✅ "Fix quiz feedback panel animation timing"
✅ "Update HSK 1 vocabulary in Unit 2"
✅ "Improve mobile touch targets on lesson nodes"

Bad examples:
❌ "Update code"
❌ "Fix bug"
❌ "Changes"
```

---

## Code Conventions

### Naming Conventions

**JavaScript**:
```javascript
// Variables & functions: camelCase
let currentQuestionIndex = 0;
function handleContinue() { }

// Constants: SCREAMING_SNAKE_CASE
const CURRICULUM_DATA = { };
const ROADMAP_STRUCTURE = [ ];

// DOM references: descriptive camelCase
const dom = {
  promptText: document.getElementById('prompt-text'),
  feedbackPanel: document.getElementById('feedback-panel')
};

// Event handlers: "handle" prefix
function handleAnswerSelect(event) { }
function handleStartLesson(lessonId) { }

// Render functions: "render" prefix
function renderRoadmap() { }
function renderQuestion() { }

// Utility functions: action verbs
function saveProgress() { }
function loadProgress() { }
function playAudio(text) { }
```

**CSS**:
```css
/* Classes: kebab-case with component-based naming */
.lesson-node { }
.option-button { }
.feedback-panel { }
.quiz-complete-screen { }

/* IDs: kebab-case matching purpose */
#app-container { }
#roadmap-screen { }
#options-area { }

/* CSS Custom Properties: --color-name or --component-property */
:root {
  --color-bg: #111827;
  --color-card: #1f2937;
  --color-text: #f3f4f6;
}

/* State classes: single words or simple modifiers */
.active { }
.hidden { }
.disabled { }
.completed { }
```

### Code Style Guidelines

**Indentation**: 4 spaces (consistent throughout)

**String Quotes**: Single quotes preferred in JavaScript
```javascript
const text = 'Hello';  // ✅ Preferred
const text = "Hello";  // ⚠️ Avoid unless necessary
```

**Line Length**: No strict limit, but prefer readable breaks

**Comments**:
```javascript
// Good: Explain WHY, not WHAT
// Save progress to avoid data loss on refresh
saveProgress();

// Acceptable: Section headers
/* =================== STATE MANAGEMENT =================== */

// Avoid: Obvious comments
// Increment counter  ❌ (code is self-explanatory)
currentQuestionIndex++;
```

**Function Declaration Style**:
```javascript
// Prefer function declarations for named functions
function renderQuestion() {  // ✅
  // ...
}

// Use arrow functions for callbacks
options.forEach(option => {  // ✅
  // ...
});
```

### Error Handling

**Pattern**: Try-catch with console logging
```javascript
// Good error handling example
try {
  const data = JSON.parse(localStorage.getItem('chineseLearnerProgress'));
  return data || {};
} catch (error) {
  console.error('Failed to load progress:', error);
  return {};
}
```

**API Calls**: Async/await with error handling
```javascript
// Image generation pattern
async function generateImage(prompt) {
  try {
    const response = await fetch(API_ENDPOINT, options);
    if (!response.ok) throw new Error('API request failed');
    return await response.json();
  } catch (error) {
    console.error('Image generation failed:', error);
    return null; // Graceful degradation
  }
}
```

---

## Key Components

### 1. Roadmap Screen

**Purpose**: Shows learning progress and lesson navigation

**Location**: Lines ~800-900 (HTML), Lines ~1200-1300 (JavaScript render)

**Structure**:
```
Roadmap Screen
├── Progress Summary (X/56 lessons, Y% complete)
└── 8 Units
    └── Each Unit: 7 Lessons
        └── Lesson Node (circle, color-coded, state-based)
```

**Lesson States**:
- **Completed**: Green checkmark, full opacity
- **Unlocked**: Default color, clickable
- **Locked**: Grayed out, disabled (progressive unlocking)

**Key Functions**:
```javascript
renderRoadmap()        // Renders entire roadmap
isLessonUnlocked(id)   // Checks if lesson is accessible
handleStartLesson(id)  // Initiates quiz for selected lesson
```

### 2. Quiz Interface

**Purpose**: Interactive question-answering screen

**Components**:
```
Quiz Screen
├── Progress Bar (X/3 questions)
├── Prompt Text ("What does this mean?")
├── Character Display
│   ├── Hanzi (你好)
│   ├── Pinyin (nǐ hǎo)
│   └── Audio Button (speaker icon)
└── Options Area (3 multiple choice answers)
```

**Question Types**:
```javascript
// 1. Text-only matching
{
  type: 'matchText',
  options: [{ text: 'Hello' }, { text: 'Goodbye' }, ...]
}

// 2. Image + text matching
{
  type: 'matchImageAndText',
  options: [
    { text: 'Apple', imagePrompt: 'red apple fruit' },
    ...
  ]
}

// 3. Image-only matching
{
  type: 'matchImage',
  options: [
    { text: 'Concept name', imagePrompt: 'visual description' }
  ]
}
```

**Key Functions**:
```javascript
renderQuestion()           // Displays current question
handleAnswerSelect(index)  // Processes user's answer
updateProgressBar()        // Updates visual progress
playAudio(text)           // Plays Chinese pronunciation
```

### 3. Feedback Panel

**Purpose**: Shows immediate feedback after answer selection

**States**:
- **Correct**: Green gradient, "Excellent!" message, character review
- **Incorrect**: Red gradient, "Not quite" message, correct answer shown

**Animation**: Slides up from bottom with smooth transition

**Key Functions**:
```javascript
showFeedback(isCorrect, question)  // Displays feedback panel
handleContinue()                    // Proceeds to next question/completes lesson
```

### 4. Lesson Complete Screen

**Purpose**: Celebrates lesson completion

**Content**:
- Success icon (trophy/star)
- "Lesson Complete!" message
- Completion statistics
- "Continue" button → returns to roadmap

---

## State Management

### Global State Object

**Location**: Lines ~1010-1020

```javascript
const state = {
  currentQuestionIndex: 0,      // Current question in quiz (0-2)
  showFeedback: false,          // Whether feedback panel is visible
  isCorrect: false,             // Whether last answer was correct
  quizComplete: false,          // Whether all 3 questions answered
  imageCache: {},               // Cached generated images {prompt: url}
  currentLessonData: null,      // Active lesson data from CURRICULUM_DATA
  lessonProgress: {}            // Format: { 'u1l1': 'completed', ... }
};
```

### State Transitions

**Lesson Start**:
```javascript
handleStartLesson('u1l1')
  → state.currentLessonData = CURRICULUM_DATA['u1l1']
  → state.currentQuestionIndex = 0
  → switchScreen('quiz')
  → renderQuestion()
```

**Answer Selection**:
```javascript
handleAnswerSelect(1)
  → state.isCorrect = (1 === question.correctAnswer)
  → state.showFeedback = true
  → showFeedback()
```

**Continue (More Questions)**:
```javascript
handleContinue() [when currentQuestionIndex < 2]
  → state.currentQuestionIndex++
  → state.showFeedback = false
  → renderQuestion()
```

**Continue (Quiz Complete)**:
```javascript
handleContinue() [when currentQuestionIndex === 2]
  → state.quizComplete = true
  → state.lessonProgress['u1l1'] = 'completed'
  → saveProgress()
  → switchScreen('complete')
```

### Persistence Strategy

**Storage Key**: `'chineseLearnerProgress'`

**Data Format**:
```javascript
{
  'u1l1': 'completed',
  'u1l2': 'completed',
  'u2l1': 'completed'
  // ... only completed lessons are stored
}
```

**Functions**:
```javascript
// Called on app initialization
function loadProgress() {
  try {
    const data = localStorage.getItem('chineseLearnerProgress');
    return data ? JSON.parse(data) : {};
  } catch (error) {
    console.error('Failed to load progress:', error);
    return {};
  }
}

// Called when lesson completes
function saveProgress() {
  try {
    localStorage.setItem('chineseLearnerProgress',
                         JSON.stringify(state.lessonProgress));
  } catch (error) {
    console.error('Failed to save progress:', error);
  }
}
```

---

## UI/UX Guidelines

### Design System

**Color Palette** (Dark Theme):
```css
:root {
  /* Backgrounds */
  --color-bg: #111827;          /* Main background */
  --color-card: #1f2937;        /* Card/component background */
  --color-card-hover: #374151;  /* Hover states */

  /* Text */
  --color-text: #f3f4f6;        /* Primary text */
  --color-text-dim: #9ca3af;    /* Secondary text */

  /* Feedback */
  --color-green: #10b981;       /* Correct answer */
  --color-red: #ef4444;         /* Incorrect answer */

  /* Accents */
  --color-blue: #3b82f6;        /* Unit 1 */
  --color-purple: #8b5cf6;      /* Unit 2 */
  --color-amber: #f59e0b;       /* Unit 5 */
  --color-orange: #f97316;      /* Unit 6 */
}
```

**Typography**:
```css
/* System font stack for performance */
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
             Helvetica, Arial, sans-serif;

/* Font sizes follow consistent scale */
.small-text { font-size: 0.875rem; }    /* 14px */
.body-text { font-size: 1rem; }         /* 16px */
.heading { font-size: 1.25rem; }        /* 20px */
.large-heading { font-size: 1.5rem; }   /* 24px */
```

**Spacing System**:
```css
/* Based on 0.5rem (8px) increments */
padding: 0.5rem;    /* 8px */
padding: 1rem;      /* 16px */
padding: 1.5rem;    /* 24px */
padding: 2rem;      /* 32px */
```

### Responsive Breakpoints

```css
/* Mobile-first approach */

/* Base styles: 320px+ (small phones) */
#app-container {
  max-width: 420px;
}

/* Small phones */
@media (max-width: 375px) {
  #app-container {
    border-radius: 0;  /* Full-screen */
    max-height: 100%;
  }
}

/* Tablets and up */
@media (min-width: 768px) {
  #app-container {
    max-width: 480px;  /* Slightly larger */
  }
}
```

### Interaction Patterns

**Tap Targets** (Mobile-friendly):
```css
.lesson-node {
  width: 60px;   /* Minimum 44-48px for touch */
  height: 60px;
}

.option-button {
  min-height: 65px;  /* Easy to tap */
  padding: 1rem;
}
```

**Hover Effects** (Desktop):
```css
.option-button:hover:not(:disabled) {
  background-color: var(--color-card-hover);
  transform: translateY(-2px);  /* Subtle lift */
  transition: all 0.2s ease;
}
```

**Disabled States**:
```css
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;  /* Prevent interaction */
}
```

**Loading States**:
```css
.loader {
  width: 1.5rem;
  height: 1.5rem;
  border: 2px solid var(--color-text-dim);
  border-top-color: var(--color-blue);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
```

### Custom Scrollbars

**Visual Hierarchy** (Recent Enhancement):
```css
/* Global scrollbar: 8px (standard) */
::-webkit-scrollbar {
  width: 8px;
}

/* Roadmap scrollbar: 6px (thinner) */
#roadmap-screen::-webkit-scrollbar {
  width: 6px;
}

/* Quiz options: 4px (minimal) */
#options-area::-webkit-scrollbar {
  width: 4px;
}
```

**Smooth Scrolling**:
```css
html {
  scroll-behavior: smooth;  /* Animated scrolling */
}

/* iOS momentum scrolling */
#roadmap-screen,
#options-area {
  -webkit-overflow-scrolling: touch;
}
```

### Accessibility Considerations

**ARIA Labels**:
```html
<button aria-label="Play pronunciation">
  <svg class="icon">...</svg>
</button>
```

**Semantic HTML**:
```html
<!-- Use semantic elements -->
<button> not <div onclick="...">  ✅
<section> for major screen areas  ✅
<svg> with descriptive titles      ✅
```

**Keyboard Navigation**:
- All interactive elements are `<button>` elements (inherent focus)
- Tab order follows visual hierarchy
- Enter/Space activate buttons

---

## Testing & Quality Assurance

### Manual Testing Checklist

**Functionality Tests**:
```
Roadmap Screen:
□ Progress summary shows correct count (X/56)
□ Lesson nodes display correct states (completed/unlocked/locked)
□ Clicking unlocked lesson starts quiz
□ Completed lessons show green checkmark
□ Progress unlocks next lesson sequentially

Quiz Screen:
□ Progress bar updates correctly (1/3, 2/3, 3/3)
□ Question prompt displays properly
□ Hanzi and Pinyin render correctly
□ Audio button plays Chinese pronunciation
□ All 3 options are visible and clickable
□ Images load (if matchImageAndText type)

Feedback Panel:
□ Slides up smoothly after answer selection
□ Shows green gradient for correct answers
□ Shows red gradient for incorrect answers
□ Displays correct character information
□ Continue button works

Lesson Complete:
□ Shows after 3rd question answered
□ Displays success message
□ Continue returns to roadmap
□ Progress saves to localStorage
□ Roadmap reflects new completion

Persistence:
□ Refresh page preserves progress
□ Completed lessons stay marked
□ New lessons unlock appropriately
```

**Cross-Browser Tests**:
```
Chrome/Edge (Chromium):
□ Custom scrollbars appear (6px roadmap, 4px options)
□ Smooth scrolling works
□ All transitions are smooth

Firefox:
□ Thin scrollbars with custom colors
□ Smooth scrolling works
□ Layout is identical

Safari (macOS/iOS):
□ Custom scrollbars appear
□ Momentum scrolling on iOS
□ Touch interactions feel native
□ Audio playback works

Mobile (iOS/Android):
□ Responsive layout adapts
□ Touch targets are easy to tap
□ Scrolling feels smooth
□ No horizontal overflow
□ Text is readable (16px minimum)
```

**Performance Tests**:
```javascript
// Run in browser console

// 1. Check initial load time
performance.timing.loadEventEnd - performance.timing.navigationStart
// Should be < 500ms

// 2. Check memory usage
performance.memory.usedJSHeapSize / 1048576  // MB
// Should be < 10MB

// 3. Test localStorage
const testData = { test: 'data'.repeat(1000) };
localStorage.setItem('test', JSON.stringify(testData));
localStorage.removeItem('test');
// Should not error

// 4. Test speech synthesis availability
'speechSynthesis' in window  // Should be true
```

### Debugging Tips

**Common Issues**:

1. **Progress not saving**:
   ```javascript
   // Check localStorage quota
   console.log(JSON.stringify(state.lessonProgress).length);
   // Should be < 5MB

   // Check for errors
   try {
     saveProgress();
   } catch (e) {
     console.error(e);  // Check if quota exceeded or blocked
   }
   ```

2. **Audio not playing**:
   ```javascript
   // Check browser support
   console.log('speechSynthesis' in window);

   // Check voices loaded
   speechSynthesis.getVoices().filter(v => v.lang.startsWith('zh'));
   // Should have Chinese voices
   ```

3. **Images not generating**:
   ```javascript
   // Check API key
   console.log(API_KEY ? 'Key present' : 'No API key');

   // Check network request
   // Open DevTools → Network → Filter: "imagen"
   // Look for 401 (auth) or 403 (quota) errors
   ```

4. **Layout issues**:
   ```javascript
   // Check viewport
   console.log(window.innerWidth, window.innerHeight);

   // Check container dimensions
   const container = document.getElementById('app-container');
   console.log(container.offsetWidth, container.offsetHeight);
   ```

---

## Common Tasks

### Adding a New Lesson

**Step 1**: Add to `CURRICULUM_DATA` (around line 1030):

```javascript
CURRICULUM_DATA['u1l8'] = {  // New lesson ID
  id: 'u1l8',
  title: 'New Lesson Title',
  quizQuestions: [
    {
      id: 'q1',
      type: 'matchText',
      prompt: 'What does this mean?',
      hanzi: '新',
      pinyin: 'xīn',
      english: 'new',
      options: [
        { text: 'new' },
        { text: 'old' },
        { text: 'big' }
      ],
      correctAnswer: 0  // Index of correct option
    },
    // Add 2 more questions for total of 3
  ]
};
```

**Step 2**: Add to `ROADMAP_STRUCTURE` (around line 1400):

```javascript
{
  id: 'u1',
  title: 'Unit 1: Greetings & Basics',
  color: 'var(--color-blue)',
  lessons: ['u1l1', 'u1l2', 'u1l3', 'u1l4', 'u1l5', 'u1l6', 'u1l7', 'u1l8']
  // Add 'u1l8' to array
}
```

**Step 3**: Update total lesson count (if adding to new unit):
- Find "X/56 lessons" in `renderRoadmap()` function
- Update denominator if total lessons changed

### Adding a New Unit

**Step 1**: Create unit object in `ROADMAP_STRUCTURE`:

```javascript
{
  id: 'u9',
  title: 'Unit 9: Advanced Topics',
  color: 'var(--color-indigo)',  // Choose new color
  lessons: ['u9l1', 'u9l2', 'u9l3', 'u9l4', 'u9l5', 'u9l6', 'u9l7']
}
```

**Step 2**: Add color variable to CSS if needed:

```css
:root {
  --color-indigo: #6366f1;  /* New unit color */
}
```

**Step 3**: Create 7 lessons in `CURRICULUM_DATA`:

```javascript
CURRICULUM_DATA['u9l1'] = { ... };
CURRICULUM_DATA['u9l2'] = { ... };
// ... up to u9l7
```

### Modifying UI Styling

**Changing Colors**:

```css
/* Update CSS custom properties in <style> section */
:root {
  --color-bg: #0f172a;  /* Darker background */
  --color-card: #1e293b;  /* Adjust accordingly */
}
```

**Adjusting Spacing**:

```css
/* Find component in CSS and modify padding/margin */
#roadmap-screen {
  padding: 2rem;  /* Increase from 1.5rem */
}
```

**Modifying Animations**:

```css
/* Adjust transition durations */
.feedback-panel {
  transition: transform 0.3s ease;  /* Was 0.4s */
}
```

### Changing Audio Settings

**Location**: `playAudio()` function (around line 1650)

```javascript
function playAudio(text) {
  if (!('speechSynthesis' in window)) return;

  const utterance = new SpeechSynthesisUtterance(text);
  utterance.lang = 'zh-CN';  // Mandarin Chinese
  utterance.rate = 0.85;     // Slower for learning (was 0.9)
  utterance.pitch = 1.0;     // Add pitch control

  speechSynthesis.speak(utterance);
}
```

### Adjusting Lesson Unlocking Logic

**Location**: `isLessonUnlocked()` function (around line 1280)

```javascript
function isLessonUnlocked(lessonId) {
  // Current: Sequential unlocking
  if (lessonId === 'u1l1') return true;  // First lesson always unlocked

  // Find previous lesson
  const [unit, lesson] = lessonId.match(/u(\d+)l(\d+)/).slice(1);
  const lessonNum = parseInt(lesson);

  if (lessonNum === 1) {
    // First lesson of unit: check if previous unit completed
    const prevUnit = parseInt(unit) - 1;
    if (prevUnit < 1) return true;
    // Check last lesson of previous unit
    return state.lessonProgress[`u${prevUnit}l7`] === 'completed';
  }

  // Sequential: Previous lesson must be completed
  const prevLesson = `u${unit}l${lessonNum - 1}`;
  return state.lessonProgress[prevLesson] === 'completed';

  // Alternative: Unlock all lessons in unit after first is completed
  // return state.lessonProgress[`u${unit}l1`] === 'completed';
}
```

---

## Troubleshooting

### Issue: Progress not persisting

**Symptoms**: Completed lessons reset after page refresh

**Causes**:
1. LocalStorage disabled (privacy mode)
2. Storage quota exceeded
3. Browser blocking third-party storage

**Solutions**:
```javascript
// 1. Check if localStorage is available
function isLocalStorageAvailable() {
  try {
    const test = '__storage_test__';
    localStorage.setItem(test, test);
    localStorage.removeItem(test);
    return true;
  } catch (e) {
    return false;
  }
}

// 2. Clear old data if quota exceeded
localStorage.clear();  // Warning: Loses all data

// 3. Check for quota errors
try {
  saveProgress();
} catch (e) {
  if (e.name === 'QuotaExceededError') {
    console.error('Storage quota exceeded');
    // Implement data cleanup or migration
  }
}
```

### Issue: Audio not playing

**Symptoms**: Speaker button does nothing

**Causes**:
1. Browser doesn't support Web Speech API
2. No Chinese voices available
3. User gesture required (autoplay policy)

**Solutions**:
```javascript
// 1. Check API support
if (!('speechSynthesis' in window)) {
  console.warn('Speech synthesis not supported');
  // Hide audio button or show message
}

// 2. List available voices
speechSynthesis.addEventListener('voiceschanged', () => {
  const voices = speechSynthesis.getVoices();
  const chineseVoices = voices.filter(v => v.lang.startsWith('zh'));
  console.log('Chinese voices:', chineseVoices);
});

// 3. Ensure user gesture (already handled by button click)
// Audio must be triggered by user interaction
```

### Issue: Images not generating

**Symptoms**: Placeholder text instead of images in quiz

**Causes**:
1. Invalid or missing API key
2. API quota exceeded
3. Network connectivity issues
4. CORS errors

**Solutions**:
```javascript
// 1. Verify API key is set
const API_KEY = 'YOUR_ACTUAL_KEY';  // Replace placeholder
if (!API_KEY || API_KEY.startsWith('YOUR')) {
  console.error('Invalid API key');
}

// 2. Check API response
fetch(API_ENDPOINT, options)
  .then(response => {
    console.log('Status:', response.status);
    if (!response.ok) {
      return response.text().then(text => {
        console.error('API Error:', text);
      });
    }
  });

// 3. Implement caching to reduce API calls
if (state.imageCache[prompt]) {
  return state.imageCache[prompt];  // Use cached version
}

// 4. Add offline fallback
const fallbackImages = {
  'apple': 'data:image/svg+xml,...',  // Embedded SVG
  // ... more fallbacks
};
```

### Issue: Layout breaking on mobile

**Symptoms**: Horizontal scrolling, cut-off content

**Causes**:
1. Fixed widths instead of max-widths
2. Missing `overflow-x: hidden`
3. Large images or text

**Solutions**:
```css
/* 1. Use max-width instead of width */
#app-container {
  width: 100%;        /* Allow flexibility */
  max-width: 420px;   /* But limit maximum */
}

/* 2. Prevent horizontal scroll */
body, html {
  overflow-x: hidden;
  width: 100%;
}

/* 3. Make images responsive */
img {
  max-width: 100%;
  height: auto;
}

/* 4. Handle long words */
.option-button {
  word-wrap: break-word;
  overflow-wrap: break-word;
}
```

### Issue: Scrollbars not styled

**Symptoms**: Default browser scrollbars instead of custom

**Causes**:
1. Using Firefox (limited support)
2. CSS not applied
3. Browser compatibility

**Solutions**:
```css
/* 1. Ensure WebKit scrollbar styles exist */
::-webkit-scrollbar {
  width: 8px;
}

/* 2. Add Firefox fallback */
* {
  scrollbar-width: thin;
  scrollbar-color: var(--color-card-hover) var(--color-card);
}

/* 3. Check browser DevTools */
/* Inspect element → Styles → Check if ::-webkit-scrollbar rules are applied */

/* 4. Verify element has overflow */
#roadmap-screen {
  overflow-y: auto;  /* Required for scrollbars to appear */
}
```

---

## Best Practices for AI Assistants

### When Reading Code

1. **Understand the single-file structure**: All code is in one HTML file
2. **Locate by line numbers**: Use the structure guide above
3. **Check recent changes**: Review markdown docs for context
4. **Respect the zero-dependency philosophy**: Don't suggest npm packages

### When Making Changes

1. **Maintain the architecture**: Don't split into multiple files without discussion
2. **Follow naming conventions**: Use existing patterns
3. **Test across browsers**: Especially mobile Safari and Firefox
4. **Preserve backwards compatibility**: Don't break existing progress data
5. **Update documentation**: Add notes to markdown files for significant changes

### When Adding Features

1. **Consider performance**: Keep the file size small
2. **Progressive enhancement**: Features should degrade gracefully
3. **Mobile-first**: Test on small screens first
4. **Accessibility**: Maintain keyboard navigation and ARIA labels
5. **State management**: Update the `state` object appropriately

### When Debugging

1. **Use browser console**: `console.log(state)` is your friend
2. **Check localStorage**: Verify progress data structure
3. **Test in multiple browsers**: Issues often browser-specific
4. **Clear cache**: Hard refresh (Cmd+Shift+R / Ctrl+Shift+R)

---

## Additional Resources

### Documentation Suite

For comprehensive information, refer to the complete documentation ecosystem:

**Quick Start & Overview**:
- `README.md` - Universal entry point with role-based quick starts
- `VISUAL_ROADMAP.md` - Complete 56-lesson curriculum map with vocabulary

**Technical Documentation**:
- `DEVELOPER_GUIDE.md` - Code customization and deployment guide
- `IMPLEMENTATION_GUIDE.md` - Pedagogical rationale and learning science
- `CLAUDE.md` - This file (AI assistant comprehensive guide)

**Recent Improvements**:
- `SCROLLBAR_FIX_SUMMARY.md` - Scrollbar enhancement summary
- `SCROLLBAR_IMPROVEMENTS.md` - Detailed scrollbar implementation guide

**Total Documentation**: ~3,100 lines covering all aspects of the application

### Curriculum Structure Reference

**8 Units, 7 Lessons Each = 56 Total Lessons**

For detailed lesson-by-lesson breakdown with vocabulary, see `VISUAL_ROADMAP.md`.

```
Unit 1: Greetings & Basics (Blue)
  - u1l1: Hello & Goodbye
  - u1l2: Thank You & Sorry
  - u1l3-u1l7: [Other basic phrases]

Unit 2: Self Introduction (Purple)
  - u2l1: My Name
  - u2l2: I Am...
  - u2l3-u2l7: [Personal info]

Unit 3: Family & People (Red)
Unit 4: Food & Restaurant (Green)
Unit 5: Shopping (Amber)
Unit 6: Time & Travel (Orange)
Unit 7: Daily Life (Various)
Unit 8: Integration & Review (Various)
```

### API Reference

**Web Speech API**:
- [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis)
- Language code: `zh-CN` (Simplified Chinese)
- Fallback: Silent (no error shown to user)

**LocalStorage API**:
- [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- Quota: ~5-10MB (varies by browser)
- Synchronous: Blocks main thread (use sparingly)

**Google AI Imagen API**:
- Endpoint: `generativelanguage.googleapis.com`
- Model: `imagen-3.0-generate-001`
- Requires: API key from Google AI Studio
- Optional: App works without it (text-only mode)

---

## Version History

**Current Version**: 1.3

**Recent Changes** (v1.3):
- ✅ Added comprehensive documentation suite (4 new markdown files)
- ✅ README.md: Universal entry point and quick start guide
- ✅ DEVELOPER_GUIDE.md: Technical customization and deployment guide
- ✅ IMPLEMENTATION_GUIDE.md: Pedagogical rationale and learning science
- ✅ VISUAL_ROADMAP.md: Complete curriculum map with 56 lessons
- ✅ Updated CLAUDE.md with documentation ecosystem overview
- ✅ ~3,100 lines of comprehensive documentation

**Previous Versions**:
- 1.2: Custom scrollbar styling, smooth scrolling, iOS momentum scrolling
- 1.1: Core quiz functionality
- 1.0: Initial roadmap and lesson structure

---

## Contact & Contribution

**Repository**: `/home/user/hellochinese/`

**Development Branch Naming**: `claude/feature-name-session-id`

**Documentation Files** (7 total, ~3,100 lines):
- `README.md`: Universal entry point and quick start guide
- `DEVELOPER_GUIDE.md`: Technical customization and deployment
- `IMPLEMENTATION_GUIDE.md`: Pedagogical rationale and learning science
- `VISUAL_ROADMAP.md`: Complete 56-lesson curriculum map
- `CLAUDE.md`: This file (AI assistant comprehensive guide)
- `SCROLLBAR_FIX_SUMMARY.md`: Recent scrollbar improvements summary
- `SCROLLBAR_IMPROVEMENTS.md`: Detailed scrollbar enhancement guide

See the [Documentation Suite](#documentation-suite) section for detailed descriptions and usage guidelines.

---

**Last Updated**: 2025-11-16
**Maintained By**: AI-assisted development workflow

---

## Quick Reference Card

```
FILE STRUCTURE
├── chinese-learner-enhanced.html  [1,708 lines] - Main application
│   ├── Lines 7-676:    CSS (styling)
│   ├── Lines 677-1000: HTML (structure)
│   └── Lines 1001-1708: JavaScript (logic)
└── Documentation (7 files, ~3,100 lines)
    ├── README.md              [Hub] Quick start
    ├── DEVELOPER_GUIDE.md     [Tech] Customization
    ├── IMPLEMENTATION_GUIDE.md [Theory] Pedagogy
    ├── VISUAL_ROADMAP.md      [Atlas] Curriculum
    ├── CLAUDE.md              [AI] This file
    └── SCROLLBAR_*.md         [Tech] UI polish

KEY CONCEPTS
├── Architecture: Single-file SPA, state-driven, zero dependencies
├── Navigation: Roadmap → Quiz → Complete → Roadmap
├── State: Global `state` object, localStorage persistence
├── UI: Mobile-first, dark theme, custom scrollbars
└── Content: 56 lessons, 168 questions, ~300 vocab (HSK 1-2)

COMMON LOCATIONS (in chinese-learner-enhanced.html)
├── Curriculum Data:    ~line 1030
├── Roadmap Structure:  ~line 1400
├── State Management:   ~line 1010
├── Event Handlers:     ~line 1500
├── Render Functions:   ~line 1200
└── Persistence:        ~line 1280

DOCUMENTATION QUICK REFERENCE
├── Setup help        → README.md
├── Add/modify code   → DEVELOPER_GUIDE.md + CLAUDE.md
├── See curriculum    → VISUAL_ROADMAP.md
├── Understand why    → IMPLEMENTATION_GUIDE.md
└── Recent changes    → SCROLLBAR_*.md

DEVELOPMENT
├── No build step:      Just edit and refresh
├── Test browsers:      Chrome, Firefox, Safari, Mobile
├── Git workflow:       claude/* branches
└── Commit style:       "Add/Fix/Update: description"

TROUBLESHOOTING
├── Progress not saving → Check localStorage
├── Audio not working  → Check Web Speech API
├── Images not loading → Check API key
├── Layout breaking    → Check mobile viewport
└── Need documentation → See Documentation Suite section
```

---

**End of CLAUDE.md** - Happy coding! 🚀
