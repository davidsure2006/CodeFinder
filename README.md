# 🔍 CodeFinder - Intelligent Coding Problem Search Engine

A powerful **full-text search engine** designed to help developers and interviewees find relevant coding problems from major platforms like LeetCode, InterviewBit, and TechDelight. Using advanced **Natural Language Processing (NLP)** and the **BM25 ranking algorithm**, CodeFinder understands your queries intuitively and returns the most relevant problems matched to your needs.

---

## 🎯 What Problem Does CodeFinder Solve?

Finding the right coding interview problem to practice is a challenge when dealing with thousands of available problems. Traditional keyword matching falls short because:

- **Query variations** go unrecognized ("two sum" vs "twosum" vs "2sum")
- **Spelling mistakes** and typos cause empty results
- **Grammar variations** miss relevant problems ("add" vs "adding" vs "adds")
- **Ranking relevance** is difficult without understanding context

**CodeFinder solves this** by combining intelligent query understanding with sophisticated ranking algorithms, making problem discovery intuitive and effective.

---

## ✨ Key Features

### 🧠 Intelligent Query Processing
- **Number-to-Words Conversion**: Understands "2" as "two", "two-sum", "twosum"
- **CamelCase Parsing**: Splits "twoSum" into individual keywords for better matching
- **Grammar Normalization**: Converts verb forms ("adding" → "add")
- **Spell Checking**: Suggests corrections and finds problems despite typos
- **Stopword Removal**: Filters out noise words ("the", "a", "is") for focused matching

### 🎓 Comprehensive Problem Database
- **3,023 coding problems** indexed from multiple platforms:
  - LeetCode (1,774 problems)
  - InterviewBit (440 problems)
  - TechDelight (809 problems)

### 📊 Advanced Ranking Algorithm
- **BM25 Scoring**: Probabilistic relevance ranking
- **TF-IDF Weighting**: Term frequency and inverse document frequency
- **Title Similarity Matching**: Matches query against problem titles
- **Platform Boost**: Prioritizes problems from major platforms (LeetCode, InterviewBit)

### 🚀 Fast Performance
- Pre-computed TF-IDF scores for instant lookups
- Cached keyword and metadata indices
- Optimized search responding in ~1 second

---

## 🛠️ Installation & Setup

### Prerequisites
- Node.js (v12 or higher)
- npm (comes with Node.js)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/davidsure2006/CodeFinder.git
   cd CodeFinder
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   ```
   The application will be running at `http://localhost:3000`

---

## 📖 How to Use

### 1. Open the Web Interface
Navigate to `http://localhost:3000` in your browser.

### 2. Enter Your Query
Type any natural language query describing the problem you're looking for:

**Example queries:**
- "two sum"
- "find duplicate numbers"
- "binary search tree"
- "dynamic programming"
- "merge sorted arrays"
- "2 sum problem"
- "find duplicates"

### 3. View Results
The engine returns the **top 10 most relevant problems** with:
- Problem title
- Problem description (first 200 characters)
- Source platform (LeetCode, InterviewBit, TechDelight)
- Direct link to the problem

### 4. Click to View Full Problem
Click any result to see the complete problem statement and solve it on the source platform.

---

## 📁 Project Structure

```
CodeFinder/
├── app.js                    # Main Express application
├── package.json              # Dependencies & project metadata
├── keywords.js              # All indexed keywords (generated)
├── TF.js                    # Term Frequency scores (generated)
├── IDF.js                   # Inverse Document Frequency (generated)
├── TFIDF.js                 # Combined TF-IDF matrix (generated)
├── titles.js                # Problem titles index
├── urls.js                  # Problem URLs index
├── length.js                # Document lengths for BM25
├── keywords.txt             # Keywords in readable format
├── TF.txt                   # TF scores in readable format
├── IDF.txt                  # IDF scores in readable format
├── TFIDF.txt                # TF-IDF matrix in readable format
├── problem-titles.txt       # List of all problem titles
├── problem-urls.txt         # List of all problem URLs
│
├── Problems/                # Problem documents directory
│   ├── problem_text_1.txt
│   ├── problem_text_2.txt
│   ├── ...
│   └── problem_text_3023.txt
│
├── public/                  # Static CSS, JavaScript, images
│   └── ...
│
└── views/                   # EJS template files
    ├── index.ejs           # Home page
    └── question.ejs        # Problem detail page
```

---

## 🔬 How It Works: The Technology Behind CodeFinder

### 1️⃣ Query Processing Pipeline

When you enter a search query, CodeFinder processes it through multiple stages:

```
User Query
    ↓
Remove Stopwords (the, a, is, ...)
    ↓
Extract Numbers & Convert to Words
    ↓
Split CamelCase (twoSum → two, sum)
    ↓
Remove Punctuation & Lowercase
    ↓
Lemmatization (adding → add)
    ↓
Spell Checking & Corrections
    ↓
Filter Against Known Keywords
    ↓
Unique Keywords Ready for Ranking
```

### 2️⃣ BM25 Ranking Algorithm

BM25 is the industry standard ranking function (used by Lucene, Elasticsearch) that calculates:

```
Score = Σ IDF(keyword) × (TF × (k1 + 1)) / (TF + k1 × (1 - b + b × (docLen / avgDocLen)))
```

**Where:**
- **IDF (Inverse Document Frequency)**: How rare/important a keyword is
- **TF (Term Frequency)**: How often the keyword appears in the document
- **docLen**: Length of the problem document
- **avgDocLen**: Average problem length (138 words)
- **k1, b**: Tuning parameters (k1=1.2, b=0.75)

### 3️⃣ Title Similarity Boost

In addition to BM25, CodeFinder calculates similarity between your query and problem titles using **string similarity algorithms**, giving extra relevance to problems with matching titles.

### 4️⃣ Platform Weighting

Problems from major platforms (LeetCode, InterviewBit) receive a **2x relevance boost** to surface the most well-known problems first.

### Final Ranking Score:
```
Final Score = BM25 Score × Title Similarity × Platform Weight
```

---

## 📊 Dataset Information

### Indexed Data
- **Total Problems**: 3,023
- **Total Keywords**: 27,602
- **Average Problem Length**: 138 words
- **Total Words in Corpus**: 418,063

### Platform Distribution
| Platform | Count | ID Range |
|----------|-------|----------|
| LeetCode | 1,774 | 1-1,774 |
| InterviewBit | 440 | 1,775-2,214 |
| TechDelight | 809 | 2,215-3,023 |

### Problem Categories (examples)
- Arrays & Strings
- Linked Lists
- Trees & Graphs
- Dynamic Programming
- Binary Search
- Hash Tables
- Backtracking
- Greedy Algorithms
- And many more...

---

## 🔄 API Endpoints

### GET `/`
Returns the home page with search interface.

**Example:**
```
GET http://localhost:3000/
```

### GET `/search?query={searchQuery}`
Searches for problems matching the query.

**Parameters:**
- `query` (string): Your search query

**Response:**
```json
[
  {
    "id": 42,
    "title": "two-sum",
    "problem": "Given an array of integers nums and an integer target..."
  },
  ...
]
```

**Example:**
```
GET http://localhost:3000/search?query=two+sum
```

### GET `/question/:id`
Returns the full problem statement for a specific problem.

**Parameters:**
- `id` (number): Problem ID (0-indexed)

**Example:**
```
GET http://localhost:3000/question/42
```

---

## 💡 Example Usage Scenarios

### Scenario 1: Beginner Learning Arrays
**Query:** "array manipulation"

CodeFinder returns problems tagged with array operations, sorted by relevance and popularity.

### Scenario 2: Interview Preparation
**Query:** "prepare for technical interview"

CodeFinder suggests common interview problems adjusted by platform weight and relevance.

### Scenario 3: Specific Algorithm
**Query:** "dynamic programming fibonacci"

CodeFinder identifies DP problems related to Fibonacci sequences specifically.

### Scenario 4: Typo Tolerance
**Query:** "twoo sum prbolem"

Spell-checker corrects "twoo" → "two" and "prbolem" → "problem", finding relevant results anyway.

---

## 🚀 Performance Metrics

| Metric | Value |
|--------|-------|
| Search Response Time | ~1 second |
| Number of Problems Indexed | 3,023 |
| Keywords in Index | 27,602 |
| Precision (top 10 results) | High relevance |
| Query Variations Supported | 10+ per base query |

---

## 📚 Technologies Used

### Backend
- **Express.js**: Web framework for routing
- **Node.js**: Runtime environment

### NLP & Text Processing
- **Natural.js**: Spell checking and NLP utilities
- **wink-lemmatizer**: Grammar normalization
- **stopword**: Stopword removal
- **remove-punctuation**: Punctuation filtering
- **string-similarity**: String comparison
- **number-to-words**: Number conversion
- **words-to-numbers**: Reverse number conversion

### Frontend
- **EJS**: Templating engine
- **HTML/CSS/JavaScript**: UI

---

## 🔧 Configuration

**Key Configuration in `app.js`:**
```javascript
const N = 3023;           // Total number of problems
const W = 27602;          // Total unique keywords
const avgdl = 138.27;     // Average document length
```

**BM25 Parameters:**
- `k1 = 1.2` (controls non-linear term frequency normalization)
- `b = 0.75` (controls document length normalization)

---

## 📝 Future Enhancements

Possible improvements to CodeFinder:

- [ ] **Difficulty Filtering**: Filter problems by difficulty level (Easy, Medium, Hard)
- [ ] **Topic Filtering**: Filter by specific algorithm topics
- [ ] **Acceptance Rate Display**: Show problem acceptance rates
- [ ] **User Preferences**: Save favorite problems and search history
- [ ] **Solution Hints**: Provide algorithm hints with problems
- [ ] **Complexity Analysis**: Display time/space complexity of solutions
- [ ] **Multi-Language Search**: Support searching in multiple languages
- [ ] **Advanced Filters**: Filter by company tags, submission count, etc.
- [ ] **Personalized Recommendations**: ML-based problem recommendations

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the ISC License - see the [package.json](package.json) file for details.

---

## 👨‍💻 Author

**davidsure2006**

---

## 🙏 Acknowledgments

- LeetCode for problem statements
- InterviewBit for problem content
- TechDelight for additional problems
- The open-source NLP community for excellent libraries

---

## ❓ Troubleshooting

### Issue: "Server is not starting"
- Ensure Node.js is installed: `node --version`
- Check if port 3000 is available: `netstat -ano | findstr :3000`
- Try a different port: `PORT=3001 npm start`

### Issue: "No results found"
- Try simpler, more basic keywords
- Check spelling of your query
- Use words from actual problem titles

### Issue: "Slow search performance"
- This is normal for the first search (TF-IDF computation)
- Subsequent searches are cached and faster
- Restart the server if it slows down

---

## 📞 Support

For questions, issues, or suggestions, please open an issue on the GitHub repository.

---

**Happy Problem Solving! 🎉**
