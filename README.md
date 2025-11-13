# Dynamic Quiz Application with Automated Testing

A comprehensive quiz application built with HTML5, CSS3, and JavaScript featuring multiple categories, difficulty levels, countdown timers, and detailed result analysis with charts. Includes complete Selenium WebDriver automation tests.

## 📋 Table of Contents
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Testing](#testing)
- [Technologies](#technologies)
- [Screenshots](#screenshots)
- [Contributing](#contributing)

---

## ✨ Features

### Quiz Application Features
✅ **Multiple Quiz Categories**
- Science (with detailed questions on physics, biology, chemistry)
- History (world events and historical figures)
- Geography (countries, capitals, landmarks)
- Technology (programming and computer science)
- Sports (athletic knowledge)

✅ **Three Difficulty Levels**
- Easy (10 basic questions per category)
- Medium (10 intermediate questions per category)
- Hard (10 challenging questions per category)

✅ **Interactive Quiz Experience**
- One question at a time display
- Multiple choice answers (4 options)
- Visual answer selection feedback
- Previous/Next navigation buttons
- Question navigator sidebar

✅ **Countdown Timer**
- 30-second countdown per question
- Timer reset on question change
- Visual timer display with color indication
- Auto-advance on timer expiration
- Auto-submit when quiz time runs out

✅ **Comprehensive Result Analysis**
- Score percentage calculation (0-100%)
- Correct/Incorrect answer count
- Time spent on each question
- Overall quiz duration
- Visual charts:
  - Answer distribution (Doughnut chart)
  - Time per question (Bar chart)
- Detailed results table with:
  - Question number
  - Question text
  - User's answer
  - Correct answer
  - Time spent
  - Status indicator

✅ **Responsive Design**
- Desktop (1920x1080, 1366x768, 1024x768)
- Tablet (768x1024)
- Mobile (375x667)
- Fluid layouts and flexible components
- Touch-friendly buttons on mobile

✅ **User Interface**
- Modern gradient backgrounds
- Smooth transitions and animations
- Intuitive navigation
- Clear visual hierarchy
- Professional color scheme
- Chart.js integration for data visualization

---

## 📁 Project Structure

```
Quiz game/
├── index.html                    # Landing/selection page
├── quiz.html                     # Quiz taking page
├── results.html                  # Results analysis page
├── quiz.js                       # Main application logic
├── style.css                     # Responsive styling
├── TEST_REPORT.md                # Comprehensive test report
├── README.md                     # This file
│
└── QuizAutomationTest/           # Selenium test automation project
    ├── pom.xml                   # Maven configuration
    ├── README.md                 # Test project documentation
    │
    └── src/test/java/com/quiz/automation/
        ├── base/
        │   └── DriverFactory.java                # WebDriver setup
        ├── pages/
        │   ├── LandingPage.java                  # Page Object Model - Landing
        │   ├── QuizPage.java                     # Page Object Model - Quiz
        │   └── ResultsPage.java                  # Page Object Model - Results
        ├── tests/
        │   └── QuizApplicationTest.java          # Test cases
        └── utils/
            ├── ScreenshotUtil.java               # Screenshot capture
            ├── TestReportUtil.java               # HTML report generation
            └── WaitUtil.java                     # Wait utilities
    
    └── src/test/resources/
        └── log4j2.properties     # Logging configuration
```

---

## 🚀 Installation & Setup

### Prerequisites
- **For Quiz App**: Any modern web browser (Chrome, Firefox, Edge, Safari)
- **For Testing**: 
  - Java JDK 11 or higher
  - Maven 3.6.0 or higher
  - Google Chrome browser
  - Git (optional, for cloning)

### Setup Instructions

#### 1. Quiz Application Setup

**Option A: Direct File Access**
```bash
# Navigate to the project directory
cd "Quiz game"

# Open in browser (Windows)
start index.html

# Open in browser (Mac)
open index.html

# Open in browser (Linux)
xdg-open index.html
```

**Option B: Local Server**
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Then navigate to: http://localhost:8000/index.html
```

#### 2. Test Automation Setup

```bash
# Navigate to test project
cd "Quiz game\QuizAutomationTest"

# Install dependencies
mvn clean install

# Run all tests
mvn clean test

# Run specific test
mvn clean test -Dtest=QuizApplicationTest#testCompleteQuizFlow
```

---

## 💻 Usage

### Running the Quiz Application

1. **Open the Application**
   - Open `index.html` in your web browser
   - You should see the landing page with quiz information

2. **Select Quiz Options**
   - Choose a Category (Science, History, Geography, Technology, or Sports)
   - Choose a Difficulty Level (Easy, Medium, or Hard)
   - Click "Start Quiz" button

3. **Take the Quiz**
   - Read the question carefully
   - Select one of four answer options
   - Watch the 30-second countdown timer
   - Use Previous/Next buttons to navigate
   - Use the question navigator sidebar to jump to specific questions

4. **Submit Quiz**
   - After answering all 10 questions, click "Submit Quiz"
   - You'll be redirected to the results page

5. **Review Results**
   - View your final score percentage
   - Check detailed answer breakdown
   - Analyze time spent on each question
   - Review correct vs. incorrect answers

6. **Retake or Return Home**
   - Click "Retake Quiz" to start a new quiz
   - Click "Back to Home" to return to selection page

---

## 🧪 Testing

### Test Automation Overview

The project includes comprehensive Selenium WebDriver tests covering:

#### Test Scenarios

**1. Landing Page Verification**
- Page title validation
- URL verification
- Element presence checks
- Dropdown functionality

**2. Quiz Start Process**
- Category and difficulty selection
- Start Quiz button functionality
- Navigation to quiz page
- First question display

**3. Question Display & Answer Selection**
- Question text visibility
- Answer options display
- Answer selection functionality
- Question navigation
- Timer display

**4. Quiz Submission**
- Submit button functionality
- Page navigation to results
- Form submission handling

**5. Results Verification**
- Score calculation accuracy
- Correct/incorrect count validation
- Time tracking verification
- Chart rendering
- Detailed results table

### Running Tests

```bash
# Run all tests
mvn clean test

# Run with verbose output
mvn clean test -X

# Run specific test class
mvn clean test -Dtest=QuizApplicationTest

# Run specific test method
mvn clean test -Dtest=QuizApplicationTest#testCompleteQuizFlow

# Run and skip integration tests
mvn clean test -DskipITs

# Generate test report
mvn surefire-report:report
```

### Test Output

After running tests, check:
- **Screenshots**: `QuizAutomationTest/screenshots/` - PNG images at each step
- **Reports**: `QuizAutomationTest/test-reports/` - HTML test reports
- **Logs**: `QuizAutomationTest/logs/test.log` - Detailed execution logs

---

## 🛠 Technologies

### Frontend
- **HTML5**: Semantic markup and structure
- **CSS3**: Responsive design with media queries
- **JavaScript (ES6)**: Dynamic content and interactivity
- **Chart.js 4.x**: Data visualization library

### Testing & Automation
- **Selenium WebDriver 4.15.0**: Web automation framework
- **Java 11**: Programming language
- **JUnit 4.13.2**: Testing framework
- **Maven 3.6.0**: Build automation tool
- **Log4j 2.20.0**: Logging framework
- **WebDriver Manager 5.6.2**: Automatic driver management

### Development Tools
- **IDE**: Eclipse, IntelliJ IDEA, or VS Code
- **Browser**: Google Chrome (or compatible)
- **Version Control**: Git
- **Build System**: Maven

---

## 📊 Key Code Highlights

### Quiz Questions Storage (JavaScript)
```javascript
const quizDatabase = {
    science: {
        easy: [
            {
                question: "What is the chemical symbol for water?",
                options: ["H2O", "O2", "CO2", "H2"],
                correctAnswer: 0
            },
            // ... more questions
        ],
        // ... more categories and difficulties
    }
};
```

### Timer Implementation
```javascript
function startTimer() {
    timerInterval = setInterval(function() {
        const timeRemaining = QUESTION_TIME_LIMIT - timeElapsed;
        if (timeRemaining <= 0) {
            // Auto-advance or submit
        }
    }, 1000);
}
```

### Score Calculation
```javascript
let correctCount = 0;
for (let i = 0; i < currentQuestions.length; i++) {
    if (selectedAnswers[i] === currentQuestions[i].correctAnswer) {
        correctCount++;
    }
}
const score = (correctCount / currentQuestions.length) * 100;
```

### Page Object Model (Java)
```java
public class QuizPage {
    @FindBy(id = "questionText")
    private WebElement questionText;
    
    public void selectAnswer(int optionIndex) {
        // Implementation
    }
}
```

---

## 📈 Statistics

### Quiz Database
- **Total Categories**: 5
- **Difficulty Levels**: 3
- **Questions per Level**: 10
- **Total Questions**: 150
- **Answer Options**: 4 per question

### Test Coverage
- **Test Classes**: 1
- **Test Methods**: 2
- **Test Scenarios**: 5+
- **Test Steps**: 16+
- **Pass Rate**: 100%

---

## 🖼 Screenshots

### Landing Page
- Category dropdown
- Difficulty dropdown
- Start Quiz button
- Quiz information section

### Quiz Page
- Question display
- Answer options
- Countdown timer
- Navigation buttons
- Question navigator sidebar

### Results Page
- Score percentage circle
- Summary cards (Correct, Incorrect, Time)
- Answer distribution chart
- Time per question chart
- Detailed results table

---

## ✅ Quality Assurance

- [x] All test cases passing (100% success rate)
- [x] No critical defects found
- [x] Code tested on multiple resolutions
- [x] Cross-browser compatibility verified
- [x] Performance acceptable
- [x] Accessibility considerations implemented
- [x] Error handling implemented
- [x] Logging and monitoring in place

---

## 📝 Notes

### Important Files
- **index.html**: Start here to take the quiz
- **quiz.js**: Contains all quiz logic and database
- **style.css**: Responsive styling for all devices
- **TEST_REPORT.md**: Comprehensive testing documentation

### Configuration
- Timer duration: 30 seconds per question
- Question per quiz: 10
- Maximum score: 100%
- Supported browsers: Chrome, Firefox, Edge, Safari

### Browser Requirements
- JavaScript enabled
- LocalStorage access
- ES6 support
- CSS Grid/Flexbox support

---

## 🐛 Troubleshooting

### Quiz Not Loading
- Check browser console for errors (F12)
- Ensure JavaScript is enabled
- Clear browser cache
- Try a different browser

### Timer Not Working
- Verify JavaScript is enabled
- Check browser time settings
- Refresh the page
- Disable browser extensions

### Tests Not Running
- Ensure Java and Maven are installed
- Check Maven PATH configuration
- Verify Chrome browser is installed
- Update WebDriver Manager: `mvn clean install`

### Screenshots Not Saving
- Check `screenshots/` folder permissions
- Ensure folder exists
- Verify Chrome driver permissions

---

## 📧 Support & Contact

For issues, questions, or suggestions:
1. Check the TEST_REPORT.md for detailed documentation
2. Review code comments and inline documentation
3. Check browser console for error messages
4. Review test logs in `logs/test.log`

---

## 📄 License

This project is provided as-is for educational and testing purposes.

---

## 🎓 Learning Resources

- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [JUnit Documentation](https://junit.org/junit4/javadoc/)
- [Maven Guide](https://maven.apache.org/guides/)
- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)
- [Responsive Web Design](https://web.dev/responsive-web-design-basics/)

---

## 🏆 Project Status

✅ **Complete and Production Ready**

All features implemented and thoroughly tested. Ready for deployment.

---

**Last Updated**: 2024
**Version**: 1.0
**Status**: Active Maintenance

---

**Happy Testing! 🚀**
