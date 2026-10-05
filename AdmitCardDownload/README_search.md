# 📝 Government Exam Admit Card Portal

A responsive web-based **Government Exam Admit Card Portal** that allows users to browse competitive examinations, search for exams, view eligibility and exam details, check important dates, and access admit-card download links.

The project is built using **HTML, CSS, and JavaScript** with a clean and responsive user interface.

## 🚀 Live Demo

🔗 **Live Website:**
https:..

> Replace the link above with your final deployed website URL if you deploy this project somewhere else.

---

## ✨ Features

* 🔎 **Exam Search**

  * Search exams by name
  * Search using the full exam name
  * Search by post level
  * Displays a message when no exam is found

* 📋 **Dynamic Exam Cards**

  * Exam name and logo
  * Post level
  * Salary range
  * Exam date
  * Current exam status
  * Admit card download button

* 📚 **Complete Exam Information**

  * Eligibility criteria
  * Age requirements
  * Educational qualification
  * Nationality
  * Number of attempts where applicable
  * Exam duration
  * Total marks
  * Negative marking
  * Exam mode
  * Syllabus
  * Important dates

* 📅 **Important Dates**

  * Application start date
  * Application end date
  * Admit card release date
  * Exam date
  * Result date

* 📱 **Responsive Design**

  * Desktop friendly
  * Tablet friendly
  * Mobile responsive layout

* 🔗 **Admit Card Links**

  * Supports direct external admit-card links
  * Shows an alert when a download link is not yet available
  * Handles closed examinations

* 🪟 **Exam Details Modal**

  * Displays detailed information about an examination
  * Can be closed using the close button or `Escape` key

---

## 🏛️ Exams Included

The current project contains information for:

| Exam         | Description                     |
| ------------ | ------------------------------- |
| UPSC         | Civil Services Examination      |
| BPSC         | Bihar Public Service Commission |
| SSC Exams    | Staff Selection Commission      |
| Bihar Daroga | Sub Inspector Recruitment Exam  |
| Bihar Police | Constable Recruitment           |
| GATE         | Graduate Aptitude Test          |
| JEE Main     | Joint Entrance Examination      |
| NEET         | Medical Entrance Examination    |

The exam information is stored in a JavaScript `examData` array, making it easy to add, remove, or update examinations.

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **JavaScript**
* **CSS Grid**
* **Responsive Web Design**
* **DOM Manipulation**
* **JavaScript Arrays & Objects**
* **URL Parameters**
* **External Image URLs**

---

## 📂 Project Structure

```text
admit-card-portal/
│
├── index.html
├── search.html
├── contact.html
│
├── exam-upsc.html
├── exam-bpsc.html
├── exam-ssc.html
├── exam-bihar-daroga.html
├── exam-bihar-police.html
├── exam-gate.html
├── exam-jee-main.html
├── exam-neet.html
│
└── README.md
```

> The exact file structure may vary depending on the additional pages included in your project.

---

## ⚙️ How It Works

### 1. Exam Data

Exam information is maintained inside the JavaScript `examData` array.

Each exam contains information such as:

```javascript
{
    id: 'upsc',
    name: 'UPSC',
    fullName: 'Civil Services Examination',
    examDate: '10 Mar 2026',
    status: 'upcoming',
    downloadLink: '#'
}
```

This makes the application easy to maintain and update.

### 2. Dynamic Exam Cards

JavaScript automatically generates the exam cards from the `examData` array instead of manually writing every card in HTML.

### 3. Search

Users can enter an exam name in the search box. The application filters exams based on:

* Exam name
* Full exam name
* Post level

If no matching exam is found, a "No exams found" message is displayed.

### 4. Admit Card Download

The download handler checks the status of the examination before redirecting the user to the available admit-card link.

If a link is not available, the application informs the user that the link will be updated later.

---

## 💻 Getting Started

### Prerequisites

No special software or framework is required.

You only need:

* A modern web browser
* A code editor such as VS Code

### Run Locally

1. Clone the repository:

```bash
git clone https://github.com/your-username/admit-card-portal.git
```

2. Open the project folder:

```bash
cd admit-card-portal
```

3. Open `index.html` in your browser.

Or use the **Live Server** extension in VS Code.

---

## 🔧 Adding a New Exam

To add another examination, add a new object to the `examData` array:

```javascript
{
    id: 'exam-id',
    name: 'Exam Name',
    fullName: 'Full Examination Name',
    icon: 'EX',
    logo: 'logo-url',
    examDate: 'DD Mon YYYY',
    lastDate: 'DD Mon YYYY',
    status: 'upcoming',
    downloadLink: 'https://example.com',
    ranking: 9,
    postLevel: 'Post Name',
    salaryRange: '₹XX,XXX - ₹XX,XXX/month'
}
```

The application will automatically generate the exam card.

---

## 🎨 UI Design

The interface uses:

* Blue navigation bar
* Government-style color scheme
* Orange highlights
* Exam information cards
* Responsive CSS Grid
* Modal-based detailed information
* Mobile-friendly layout

The navigation includes **Home, All Exams, Contact, and Search** functionality.

---

## 📱 Responsive Design

The website adapts to smaller screens using CSS media queries.

On mobile devices:

* Navigation becomes vertically arranged
* Exam cards use a single-column layout
* Search input becomes smaller
* Modal content adapts to the screen size

---

## 🔮 Future Improvements

Some possible improvements for future versions:

* [ ] Add backend/database support
* [ ] Add user authentication
* [ ] Add real-time exam updates
* [ ] Add official API integration
* [ ] Add exam notifications
* [ ] Add email/SMS alerts
* [ ] Add filters by education, age, state, and exam type
* [ ] Add dark mode
* [ ] Add pagination
* [ ] Add admin dashboard
* [ ] Add automatic admit-card status updates
* [ ] Add bookmark/favorite exams
* [ ] Add PWA support

---

## ⚠️ Disclaimer

This project is a **student/development project** created for educational and demonstration purposes.

The examination information displayed in the application may not represent the latest official information.

Users should always verify examination dates, eligibility, application deadlines, and admit-card information from the respective **official examination authority websites** before making decisions.

---

## 👨‍💻 Author

**Ravi**

B.Tech Student | Electronics & Communication Engineering

Interested in:

* Web Development
* Programming
* Electronics
* Artificial Intelligence
* Technology

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

## 📄 License

This project is intended for educational and personal development purposes.
