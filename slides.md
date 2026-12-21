
---
theme: seriph
title: Introduction to Data Analysis with Python
---

<div class="h-full flex flex-col justify-center items-center text-center">

  # Introduction to Data Analysis with Python

  ### A Slide Presentation by Shotonwa Victor

</div>


---

# Our Session at a Glance


<div class="agenda-grid">

  <a href="/4" class="agenda-item">
    <span class="number">01</span>
    <span>Data Analytics Foundation</span>
  </a>

  <a href="/8" class="agenda-item">
    <span class="number">02</span>
    <span>Python Installation</span>
  </a>

  <a href="/12" class="agenda-item">
    <span class="number">03</span>
    <span>Introduction to Python</span>
  </a>

  <a href="/14" class="agenda-item">
    <span class="number">04</span>
    <span>Python Variables</span>
  </a>

  <a href="/17" class="agenda-item">
    <span class="number">05</span>
    <span>Python Data types</span>
  </a>

  <a href="/21" class="agenda-item">
    <span class="number">06</span>
    <span>Exercise</span>
  </a>

  <a href="/22" class="agenda-item">
    <span class="number">07</span>
    <span>Python Operators</span>
  </a>

  <a href="/29" class="agenda-item">
    <span class="number">08</span>
    <span>Exercise</span>
  </a>

  <a href="/31" class="agenda-item">
    <span class="number">09</span>
    <span>Input and Output Statements</span>
  </a>

  <a href="/33" class="agenda-item">
    <span class="number">10</span>
    <span>String and String Method</span>
  </a>

  <a href="/40" class="agenda-item">
    <span class="number">11</span>
    <span>Lists</span>
  </a>

  

  

</div>


<style>
.slidev-page {
  background: #de8d37 !important;
  color: #38A9E8 !important;
}

h1 {
  color: #38A9E8 !important;
  font-size: 34px !important;
  margin-bottom: 25px !important;
}

.agenda-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px 18px;
}


.agenda-item {
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 48px;
  padding: 8px 12px;
  border: 1px solid #38A9E8;
  border-radius: 8px;
  color: #38A9E8;
  font-size: 15px;
  background: rgba(255,255,255,0.04);
  text-decoration: none;
  cursor: pointer;
}

a.agenda-item:hover {
  background: #147DC1;
  color: #FFFFFF;
}


.number {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 30px;
  height: 30px;
  border-radius: 6px;
  background: #147DC1;
  color: white;
  font-size: 12px;
  font-weight: bold;
}
</style>



---

# Data, Information and Insight

<div class="concept-grid">

  <div class="concept-card">
    <h2>01. DATA</h2>
    <h3>Raw Facts</h3>
    <p>
      Unorganised numbers, text and dates with no context yet.
    </p>
    <p class="example">
      <strong>Example:</strong><br>
      45000 · Ikeja · 12/06/2026 · Rice 50kg
    </p>
  </div>

  <div class="concept-card">
    <h2>02. INFORMATION</h2>
    <h3>Organised Data</h3>
    <p>
      Data that has been summarised and given context.
    </p>
    <p class="example">
      <strong>Example:</strong><br>
      Ikeja sold ₦2.1m of rice in June, 15% more than May.
    </p>
  </div>

  <div class="concept-card">
    <h2>03. INSIGHT</h2>
    <h3>Action</h3>
    <p>
      What the information tells us to do next.
    </p>
    <p class="example">
      <strong>Example:</strong><br>
      Restock Ikeja a week earlier before month-end demand.
    </p>
  </div>

</div>

<style>
.concept-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-top: 30px;
}

.concept-card {
  border: 1px solid #38A9E8;
  border-radius: 10px;
  padding: 20px;
  min-height: 300px;
  background: rgba(255,255,255,0.05);
}

.concept-card h2 {
  color: #38A9E8;
  font-size: 20px;
  margin-bottom: 15px;
}

.concept-card h3 {
  font-size: 18px;
  margin-bottom: 12px;
}

.concept-card p {
  font-size: 15px;
  line-height: 1.6;
}

.concept-card .example {
  background: #147DC1;
  color: #FFFFFF;
  padding: 12px;
  border-radius: 8px;
  font-size: 14px;
  line-height: 1.5;
  margin-top: 15px;
}
</style>


---

<div class="analytics-definition">

  <h1>What is Data Analytics?</h1>

  <div class="definition-box">
    Data analytics is examining data to find useful information, draw conclusions and support better decisions.
  </div>

  <div class="statement-box">
    It turns "I think" into "the numbers show".
  </div>

</div>

<style>
.analytics-definition {
  background: #147DC1;
  color: #FFFFFF;
  min-height: 100%;
  padding: 45px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.analytics-definition h1 {
  color: #FFFFFF !important;
  font-size: 40px !important;
  font-weight: 800 !important;
  margin-bottom: 30px !important;
}

.definition-box {
  background: #FFFFFF;
  color: #147DC1;
  padding: 25px;
  border-radius: 12px;
  font-size: 23px;
  font-weight: 800;
  line-height: 1.5;
  margin-bottom: 20px;
}

.statement-box {
  background: #0D5D91;
  color: #FFFFFF;
  padding: 22px;
  border-radius: 12px;
  text-align: center;
  font-size: 25px;
  font-weight: 800;
}
</style>


---

# The Data Analytics Process

<div class="process-grid">

  <div class="process-card">
  <h2>01. ASK</h2>
  <p><strong>Define the question you need to answer.</strong></p>
  </div>

  <div class="process-card">
    <h2>02. COLLECT</h2>
    <p>Gather the data you need from its sources.</p>
  </div>

  <div class="process-card">
    <h2>03. CLEAN</h2>
    <p>Fix errors, gaps and duplicates.</p>
  </div>

  <div class="process-card">
    <h2>04. ANALYSE</h2>
    <p>Calculate, compare and find patterns.</p>
  </div>

  <div class="process-card">
    <h2>05. VISUALIZE</h2>
    <p>Show results in charts and dashboards.</p>
  </div>

  <div class="process-card">
    <h2>06. ACT</h2>
    <p>Share the insight and make the decision.</p>
  </div>

</div>

<style>
.process-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-top: 30px;
}

.process-card {
  background: #147DC1;
  color: #FFFFFF;
  border-radius: 10px;
  padding: 20px;
  min-height: 160px;
}

.process-card h2 {
  color: #FFFFFF;
  font-size: 19px;
  font-weight: 800;
  margin-bottom: 15px;
}

.process-card p {
  color: #FFFFFF;
  font-size: 16px;
  font-weight: 600;
  line-height: 1.6;
}
</style>


---

# Four Questions Data Analytics Can Answer

<div class="questions-grid">

  <div class="question-card">
    <h2>01. DESCRIPTIVE</h2>
    <h3>What happened?</h3>
    <p>Total sales last month, by branch.</p>
  </div>

  <div class="question-card">
    <h2>02. DIAGNOSTIC</h2>
    <h3>Why did it happen?</h3>
    <p>Sales fell in Yaba because a top product ran out of stock.</p>
  </div>

  <div class="question-card">
    <h2>03. PREDICTIVE</h2>
    <h3>What is likely to happen?</h3>
    <p>What will sales look like next month based on previous trends?</p>
  </div>

  <div class="question-card">
    <h2>04. PRESCRIPTIVE</h2>
    <h3>What should we do?</h3>
    <p>What actions can the business take to increase sales next month?</p>
  </div>

</div>

<style>
.questions-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 18px;
  margin-top: 25px;
}

.question-card {
  background: #147DC1;
  color: #FFFFFF;
  border-radius: 10px;
  padding: 20px;
  min-height: 175px;
}

.question-card h2 {
  color: #FFFFFF;
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 12px;
}

.question-card h3 {
  color: #FFFFFF;
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 10px;
}

.question-card p {
  color: #FFFFFF;
  font-size: 15px;
  line-height: 1.5;
}
</style>

---

<div class="h-full flex items-center justify-center">

# Python Installation

</div>


---

# Installing Python on macOS

<div class="install-grid">

  <div class="install-card">
    <span>01</span>
    <h3>Visit Python Website</h3>
    <p>Go to <strong>python.org/downloads</strong>.</p>
  </div>

  <div class="install-card">
    <span>02</span>
    <h3>Download Python</h3>
    <p>Click the download button for the latest stable macOS version.</p>
  </div>

  <div class="install-card">
    <span>03</span>
    <h3>Open the Installer</h3>
    <p>Open the downloaded .pkg file and follow the installation instructions.</p>
  </div>

  <div class="install-card">
    <span>04</span>
    <h3>Complete Installation</h3>
    <p>Follow the prompts until the installation is complete.</p>
  </div>

</div>

<style>
.install-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
  margin-top: 20px;
}

.install-card {
  border: 1px solid #38A9E8;
  border-radius: 10px;
  padding: 15px;
  background: rgba(255,255,255,0.05);
}

.install-card span {
  color: #38A9E8;
  font-size: 14px;
  font-weight: bold;
}

.install-card h3 {
  font-size: 18px;
  margin: 8px 0;
}

.install-card p {
  font-size: 14px;
  line-height: 1.5;
}

.install-card code {
  display: inline-block;
  background: #147DC1;
  color: white;
  padding: 7px 12px;
  border-radius: 5px;
}

</style>


---

# Python Execution Process

<div class="execution-section">

  <h2>01. How Python Code Executes</h2>

  <div class="execution-flow">
    <div class="execution-box">Write Python Code</div>
    <span>↓</span>
    <div class="execution-box">Python Interpreter</div>
    <span>↓</span>
    <div class="execution-box">Execute Instructions</div>
    <span>↓</span>
    <div class="execution-box">Display Output</div>
  </div>
  <div class="execution-note">
  <strong>What is a Python Interpreter?</strong><br>
  An interpreter is a program that reads and executes Python code, allowing the computer to carry out the instructions written by the programmer.
  </div>

</div>

<style>
.execution-section {
  margin-top: 60px;
}

.execution-section h2 {
  color: #38A9E8;
  font-size: 24px;
  margin-bottom: 30px;
}

.execution-flow {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.execution-box {
  background: #147DC1;
  color: white;
  padding: 20px 12px;
  border-radius: 8px;
  text-align: center;
  font-size: 15px;
  font-weight: bold;
  flex: 1;
}

.execution-flow span {
  color: #38A9E8;
  font-size: 22px;
  font-weight: bold;
}

.execution-note {
  font-size: 16px;
  margin-top: 30px;
  text-align: center;
  line-height: 1.6;
}
</style>


---

# Where Can We Write and Run Python?

<div class="environment-grid">

  <div class="environment-card">
    <h3>Google Colab</h3>
    <div>Online Python environment that runs in a browser. No installation required.</div>
  </div>

  <div class="environment-card">
    <h3>Jupyter Notebook</h3>
    <div>Interactive environment for writing code, running it in cells and documenting analysis.</div>
  </div>

  <div class="environment-card">
    <h3>Python IDLE</h3>
    <div>Simple development environment installed with Python. Useful for beginners.</div>
  </div>

  <div class="environment-card">
    <h3>Visual Studio Code</h3>
    <div>Code editor with Python extensions for writing, running and debugging programs.</div>
  </div>

  <div class="environment-card">
    <h3>PyCharm</h3>
    <div>A dedicated environment for Python application development.</div>
  </div>

  <div class="environment-card">
    <h3>Online Python Compilers</h3>
    <div>Websites that allow you to write and execute Python code without local setup.</div>
  </div>

</div>

<style>
.environment-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-top: 30px;
}

.environment-card {
  border: 1px solid #38A9E8;
  border-radius: 10px;
  padding: 18px;
  min-height: 145px;
  background: rgba(255,255,255,0.05);
}

.environment-card h3 {
  color: #38A9E8;
  font-size: 18px;
  margin-bottom: 12px;
}

.environment-card div {
  font-size: 14px;
  line-height: 1.5;
}
</style>


---

<div class="h-full flex items-center justify-center">

# Introduction to Python

</div>


---

# Introduction to Python

<div class="python-grid">

  <div class="python-card">
    <h2>01. Definition of Python</h2>
    <p>Python is a high-level, general-purpose programming language known for its simple and readable syntax.</p>
  </div>

  <div class="python-card">
    <h2>02. Features of Python</h2>
    <ul>
      <li>Easy to learn and read</li>
      <li>Interpreted language</li>
      <li>Open-source and free</li>
      <li>Cross-platform</li>
      <li>Large library ecosystem</li>
    </ul>
  </div>

  <div class="python-card">
    <h2>03. Applications of Python</h2>
    <ul>
      <li>Web development</li>
      <li>Data analysis</li>
      <li>Machine learning</li>
      <li>Automation</li>
      <li>Scientific computing</li>
    </ul>
  </div>

  <div class="python-card">
    <h2>04. Why Python for AI?</h2>
    <ul>
      <li>Powerful AI libraries</li>
      <li>Easy to experiment with</li>
      <li>Strong community support</li>
      <li>Useful for machine learning and deep learning</li>
    </ul>
  </div>

</div>

<style>
.python-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-top: 20px;
}

.python-card {
  border: 1px solid #38A9E8;
  border-radius: 10px;
  padding: 16px;
  background: rgba(255,255,255,0.05);
}

.python-card h2 {
  color: #38A9E8;
  font-size: 19px;
  margin-bottom: 10px;
}

.python-card p,
.python-card li {
  font-size: 14px;
  line-height: 1.5;
}

.python-card ul {
  padding-left: 20px;
}
</style>

---

<div class="h-full flex items-center justify-center">

# Python Variables

</div>


---

# Python Variables

<div class="variable-grid">

  <div class="variable-card">
    <h3>01. Variable Meaning</h3>
    <p>A variable is a named reference used to store and access a value in a program.</p>
  </div>

  <div class="variable-card">
    <h3>02. Creating a Variable</h3>
    <p>A variable is created by assigning a value to a name.</p>
    <div class="code-example">name = "Victor"</div>
    <div class="code-example">age = 15</div>
  </div>

  <div class="variable-card">
    <h3>03. Variable Assignment</h3>
    <p>The equals sign (=) assigns a value to a variable.</p>
    <div class="code-example">score = 90</div>
  </div>

  <div class="variable-card">
    <h3>04. Naming Rules</h3>
    <ul>
      <li>Start with a letter or underscore.</li>
      <li>Cannot start with a number.</li>
      <li>No spaces allowed.</li>
      <li>Case-sensitive.</li>
      <li>Cannot use Python keywords.</li>
    </ul>
  </div>

  <div class="variable-card">
    <h3>05. Changing a Variable</h3>
    <p>A variable's value can be changed.</p>
    <div class="code-example">age = 20</div>
    <div class="code-example">age = 21</div>
  </div>

  <div class="variable-card">
    <h3>06. Multiple Assignment</h3>
    <p>Assign values to multiple variables at once.</p>
    <div class="code-example">x, y, z = 10, 20, 30</div>
  </div>

</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

h1 {
  color: white\\\ !important;
  font-size: 25px !important;
  margin-bottom: 10px !important;
}

.variable-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
  width: 90%;
  max-width: 100%;
  margin: 0 auto;
  box-sizing: border-box;
}

.variable-card {
  min-width: 0;
  box-sizing: border-box;
  border: 1px solid #38A9E8;
  border-radius: 7px;
  padding: 9px;
  background: rgba(255,255,255,0.12);
  font-size: 10px;
  line-height: 1.4;
  overflow-wrap: anywhere;
}

.variable-card h3 {
  font-size: 11px;
  line-height: 1.3;
  margin: 0 0 6px;
  color: #38A9E8;;
}

.variable-card p {
  margin: 5px 0;
  white-space: normal;
  overflow-wrap: anywhere;
}

.variable-card ul {
  padding-left: 14px;
  margin: 5px 0;
}

.variable-card li {
  margin-bottom: 4px;
  line-height: 1.3;
  overflow-wrap: anywhere;
}

.code-example {
  display: block;
  width: fit-content;
  max-width: 100%;
  box-sizing: border-box;
  background: #0D5D91;
  color: white;
  padding: 3px 5px;
  margin: 4px 0;
  border-radius: 3px;
  font-family: monospace;
  font-size: 9px;
  overflow-wrap: anywhere;
  white-space: normal;
}
</style>


---

# Correct and Incorrect Variable Naming

<div class="naming-table">

  <table>
    <thead>
      <tr>
        <th>Incorrect Naming</th>
        <th>Correct Naming</th>
        <th>Reason</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>2name</td>
        <td>name2</td>
        <td>Cannot start with a number</td>
      </tr>
      <tr>
        <td>first name</td>
        <td>first_name</td>
        <td>No spaces allowed</td>
      </tr>
      <tr>
        <td>my-name</td>
        <td>my_name</td>
        <td>Hyphens are not allowed</td>
      </tr>
      <tr>
        <td>class</td>
        <td>class_name</td>
        <td>class is a Python keyword</td>
      </tr>
      <tr>
        <td>user@name</td>
        <td>user_name</td>
        <td>Special characters are not allowed</td>
      </tr>
      <tr>
        <td>first name</td>
        <td>firstName</td>
        <td>Use a valid naming style</td>
      </tr>
    </tbody>
  </table>

</div>

<div class="naming-note">
  <strong>Remember:</strong> Python variable names can contain letters, numbers and underscores, but cannot begin with a number.
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

h1 {
  color: #147DC1 !important;
  font-size: 27px !important;
  margin-bottom: 25px !important;
}

.naming-table {
  width: 90%;
  margin: 0 auto;
}

.naming-table table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
  font-size: 13px;
}

.naming-table th {
  background: #0D5D91;
  color: #000;
  padding: 12px 8px;
  text-align: left;
}

.naming-table td {
  border: 1px solid #38A9E8;
  padding: 11px 8px;
  color: 000;
  overflow-wrap: anywhere;
}

.naming-table tr:nth-child(even) {
  background: rgba(255,255,255,0.12);
}

.naming-note {
  width: 90%;
  box-sizing: border-box;
  margin: 22px auto 0;
  padding: 12px;
  background: #0D5D91;
  border-radius: 7px;
  font-size: 13px;
  line-height: 1.5;
}
</style>

---

<div class="h-full flex items-center justify-center">

# Python Data Types

</div>


---

# Python Data Types

<div class="data-type-intro">
  <strong>What is a Data Type?</strong>
  <p>A data type defines the kind of value a variable stores. It tells Python what type of data it is working with.</p>
</div>

<div class="data-type-table">
  <table>
    <thead>
      <tr>
        <th>Data Type</th>
        <th>Description</th>
        <th>Example</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>integers</strong></td>
        <td>Whole numbers without decimal points.</td>
        <td>25, -10, 100</td>
      </tr>
      <tr>
        <td><strong>float</strong></td>
        <td>Numbers with decimal points.</td>
        <td>3.14, 5.5, 10.0</td>
      </tr>
      <tr>
        <td><strong>string</strong></td>
        <td>Text enclosed in quotes.</td>
        <td>"Victor", "Python"</td>
      </tr>
      <tr>
        <td><strong>boolean</strong></td>
        <td>Represents either True or False.</td>
        <td>True, False</td>
      </tr>
      <tr>
        <td><strong>list</strong></td>
        <td>An ordered collection that can be changed.</td>
        <td>[10, 20, 30]</td>
      </tr>
      <tr>
        <td><strong>tuple</strong></td>
        <td>An ordered collection that cannot be changed.</td>
        <td>(10, 20, 30)</td>
      </tr>
      <tr>
        <td><strong>dictionery</strong></td>
        <td>Stores data in key-value pairs.</td>
        <td>{"name": "Victor"}</td>
      </tr>
      <tr>
        <td><strong>set</strong></td>
        <td>An unordered collection of unique values.</td>
        <td>{10, 20, 30}</td>
      </tr>
    </tbody>
  </table>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

h1 {
  color: #0D5D91 !important;
  font-size: 30px !important;
  margin-bottom: 12px !important;
}

.data-type-intro {
  background: #0D5D91;
  padding: 9px 13px;
  border-radius: 7px;
  margin-bottom: 12px;
  font-size: 13px;
  line-height: 1.4;
}

.data-type-intro p {
  margin: 4px 0 0;
}

.data-type-table {
  width: 100%;
}

.data-type-table table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
  font-size: 11px;
}

.data-type-table th {
  background: #0D5D91;
  padding: 7px;
  text-align: left;
}

.data-type-table td {
  border: 1px solid #38A9E8;
  padding: 5px 7px;
  line-height: 1.25;
  overflow-wrap: anywhere;
}

.data-type-table th:first-child,
.data-type-table td:first-child {
  width: 19%;
}

.data-type-table th:nth-child(2),
.data-type-table td:nth-child(2) {
  width: 53%;
}

.data-type-table th:last-child,
.data-type-table td:last-child {
  width: 28%;
}

.data-type-table tr:nth-child(even) {
  background: rgba(255,255,255,0.10);
}
</style>


---

<div class="type-page">

<h1>Type Checking in Python</h1>

<div class="type-intro">
<h2>What is Type Checking?</h2>
<p>Type checking is the process of identifying or verifying the data type of a value in Python.</p>
</div>

<div class="type-grid">

<div class="type-card">
<h2>01. Using type()</h2>
<p>The type() function identifies the data type of a value.</p>
<div class="type-code">
<div>age = 25</div>
<div>print(type(age))</div>
<div class="type-output">Output: &lt;class 'int'&gt;</div>
</div>
</div>

<div class="type-card">
<h2>02. Using isinstance()</h2>
<p>The isinstance() function checks whether a value belongs to a specified data type.</p>
<div class="type-code">
<div>age = 25</div>
<div>print(isinstance(age, int))</div>
<div class="type-output">Output: True</div>
</div>
</div>

</div>

<div class="type-example">
<h2>More Examples</h2>
<div class="type-code">
<div>print(type("Victor")) &nbsp; # str</div>
<div>print(type(3.14)) &nbsp; # float</div>
<div>print(type(True)) &nbsp; # bool</div>
<div>print(isinstance(3.14, float)) &nbsp; # True</div>
<div>print(isinstance("Hello", int)) &nbsp; # False</div>
</div>
</div>

</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

.type-page {
  width: 100%;
  box-sizing: border-box;
}

.type-page h1 {
  color: #38A9E8;
  font-size: 26px;
  margin: 0 0 10px;
}

.type-intro,
.type-card,
.type-example {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 7px;
  padding: 8px;
  box-sizing: border-box;
}

.type-intro h2,
.type-card h2,
.type-example h2 {
  color: #BDE7FF;
  font-size: 15px;
  margin: 0 0 5px;
}

.type-intro p,
.type-card p {
  font-size: 11px;
  line-height: 1.35;
  margin: 3px 0;
}

.type-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-top: 9px;
}

.type-card {
  min-width: 0;
}

.type-code {
  background: rgba(0,0,0,0.2);
  border-radius: 5px;
  padding: 7px;
  margin-top: 6px;
  font-family: monospace;
  font-size: 10px;
  line-height: 1.6;
  overflow-wrap: anywhere;
}

.type-output {
  color: #BDE7FF;
  margin-top: 3px;
}

.type-example {
  margin-top: 9px;
}

.type-example .type-code {
  margin-top: 4px;
}
</style>


---

<div class="conversion-page">

<h1>Type Conversion in Python</h1>

<div class="conversion-intro">
<h2>What is Type Conversion?</h2>
<p>Type conversion is the process of changing a value from one data type to another.</p>
</div>

<div class="conversion-grid">

<div class="conversion-card">
<h2>01. Implicit Type Conversion</h2>
<p>Python automatically converts one data type into another without the programmer specifying it.</p>

<div class="conversion-code">
<div>num1 = 5</div>
<div>num2 = 2.0</div>
<div>result = num1 + num2</div>
<div>print(result)</div>
<div class="conversion-output">Output: 7.0</div>
<div class="conversion-output">Type: float</div>
</div>
</div>

<div class="conversion-card">
<h2>02. Explicit Type Conversion</h2>
<p>The programmer manually converts a value from one data type to another using conversion functions.</p>

<div class="conversion-code">
<div>int("25")</div>
<div class="conversion-output">Output: 25</div>
<div>float("3.5")</div>
<div class="conversion-output">Output: 3.5</div>
<div>str(100)</div>
<div class="conversion-output">Output: "100"</div>
<div>bool(1)</div>
<div class="conversion-output">Output: True</div>
</div>
</div>

</div>

<div class="conversion-functions">
<h2>Common Type Conversion Functions</h2>
<div class="conversion-list">
<div><strong>int()</strong><span>Converts a value to an integer.</span></div>
<div><strong>float()</strong><span>Converts a value to a decimal number.</span></div>
<div><strong>str()</strong><span>Converts a value to a string.</span></div>
<div><strong>bool()</strong><span>Converts a value to True or False.</span></div>
</div>
</div>

</div>


<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

.conversion-page {
  width: 100%;
  box-sizing: border-box;
}

.conversion-page h1 {
  color: #147DC1;
  font-size: 23px;
  margin: 0 0 6px;
}

.conversion-intro,
.conversion-card,
.conversion-functions {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 5px 7px;
  box-sizing: border-box;
}

.conversion-intro h2,
.conversion-card h2,
.conversion-functions h2 {
  color: #BDE7FF;
  font-size: 13px;
  margin: 0 0 3px;
}

.conversion-intro p,
.conversion-card p {
  font-size: 10px;
  line-height: 1.25;
  margin: 2px 0;
}

.conversion-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
  margin-top: 6px;
}

.conversion-card {
  min-width: 0;
}

.conversion-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 4px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.4;
  overflow-wrap: anywhere;
}

.conversion-output {
  color: #BDE7FF;
  margin-bottom: 2px;
}

.conversion-functions {
  margin-top: 6px;
}

.conversion-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4px 8px;
  font-size: 10px;
}

.conversion-list div {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.conversion-list strong {
  color: #BDE7FF;
  font-family: monospace;
}

.conversion-list span {
  line-height: 1.2;
}
</style>


---

<div class="attempt-page">

<h1>Attempt This!</h1>
<p class="attempt-subtitle">Test your understanding of Python Variables and Data Types</p>

<div class="attempt-grid">

<div class="attempt-card">
<h2>01. Identify the Error</h2>
<p>What is wrong with this code? Identify and explain the error.</p>
<div class="attempt-code">
<div>name = "Musa"</div>
<div>age = 20</div>
<div>print(name + " is " + age + " years old")</div>
</div>
</div>

<div class="attempt-card">
<h2>02. Fix the Error</h2>
<p>Correct the variable names so the code runs successfully.</p>
<div class="attempt-code">
<div>first_name = "Amina"</div>
<div>last_name = "Bello"</div>
<div>full_name = firstname + " " + lastname</div>
<div>print(full_name)</div>
</div>
</div>

<div class="attempt-card">
<h2>03. Case Sensitivity</h2>
<p>Is there a difference between Age, AGE and age? Fix the code so it prints 25 three times.</p>
<div class="attempt-code">
<div>age = 25</div>
<div>print(Age)</div>
<div>print(AGE)</div>
<div>print(age)</div>
</div>
</div>

<div class="attempt-card">
<h2>04. Fix the Error</h2>
<p>Fix the error without removing any variable.</p>
<div class="attempt-code">
<div>price = "5000"</div>
<div>quantity = 3</div>
<div>total = price * quantity</div>
<div>print(total)</div>
</div>
</div>

<div class="attempt-card attempt-wide">
<h2>05. Practical Exercise: Python Data Types</h2>
<p>Create a variable for each of the following 8 data types:</p>
<div class="data-type-list">
<span>int</span>
<span>float</span>
<span>str</span>
<span>bool</span>
<span>list</span>
<span>tuple</span>
<span>dict</span>
<span>set</span>
</div>
<p>Print each variable's value and data type using <strong>print()</strong> and <strong>type()</strong>.</p>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

.attempt-page {
  width: 100%;
  box-sizing: border-box;
}

.attempt-page h1 {
  color: #147DC1;
  font-size: 25px;
  margin: 0 0 3px;
}

.attempt-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}

.attempt-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}

.attempt-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}

.attempt-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}

.attempt-card p {
  font-size: 9px;
  line-height: 1.3;
  margin: 3px 0;
}

.attempt-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.attempt-wide {
  grid-column: 1 / -1;
}

.data-type-list {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin: 6px 0;
}

.data-type-list span {
  background: rgba(255,255,255,0.12);
  border: 1px solid #38A9E8;
  border-radius: 4px;
  padding: 3px 7px;
  font-family: monospace;
  font-size: 10px;
}
</style>


---

<div class="h-full flex items-center justify-center">

# Python Operators

</div>


---

<div class="operator-page">

<h1>Python Operators</h1>

<div class="operator-intro">
<h2>What are Python Operators?</h2>
<p>Python operators are special symbols or keywords used to perform operations on values and variables.</p>
</div>

<div class="operator-list">
<h2>Types of Python Operators</h2>

<div class="operator-grid">
<div class="operator-item"><span>01</span> Arithmetic Operators</div>
<div class="operator-item"><span>02</span> Comparison Operators</div>
<div class="operator-item"><span>03</span> Assignment Operators</div>
<div class="operator-item"><span>04</span> Logical Operators</div>
<div class="operator-item"><span>05</span> Bitwise Operators</div>
<div class="operator-item"><span>06</span> Membership Operators</div>
<div class="operator-item"><span>07</span> Identity Operators</div>
</div>
</div>

</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

.operator-page {
  width: 100%;
  box-sizing: border-box;
}

.operator-page h1 {
  color: #38A9E8;
  font-size: 27px;
  margin: 0 0 12px;
}

.operator-intro,
.operator-list {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 7px;
  padding: 10px;
}

.operator-intro h2,
.operator-list h2 {
  color: #BDE7FF;
  font-size: 16px;
  margin: 0 0 6px;
}

.operator-intro p {
  font-size: 12px;
  line-height: 1.5;
  margin: 0;
}

.operator-list {
  margin-top: 12px;
}

.operator-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.operator-item {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(56,169,232,0.5);
  border-radius: 5px;
  padding: 9px;
  font-size: 12px;
}

.operator-item span {
  color: #BDE7FF;
  font-weight: bold;
  font-size: 11px;
}
</style>


---

<div class="operator-page">

<h1>Types of Python Operators (1–4)</h1>

<div class="operator-grid">

<div class="operator-card">
<h2>01. Arithmetic Operators</h2>
<p>Used to perform mathematical calculations.</p>
<div class="operator-code">
<div>+ &nbsp; Addition &nbsp;&nbsp;&nbsp;&nbsp; 5 + 2 = 7</div>
<div>- &nbsp; Subtraction &nbsp; 5 - 2 = 3</div>
<div>* &nbsp; Multiplication &nbsp; 5 * 2 = 10</div>
<div>/ &nbsp; Division &nbsp;&nbsp;&nbsp;&nbsp; 5 / 2 = 2.5</div>
<div>// Floor Division &nbsp; 5 // 2 = 2</div>
<div>% &nbsp; Modulus &nbsp;&nbsp;&nbsp;&nbsp; 5 % 2 = 1</div>
<div>** Exponentiation &nbsp; 5 ** 2 = 25</div>
</div>
</div>

<div class="operator-card">
<h2>02. Comparison Operators</h2>
<p>Used to compare two values. They return True or False.</p>
<div class="operator-code">
<div>== &nbsp; Equal to &nbsp;&nbsp;&nbsp;&nbsp; 5 == 5 → True</div>
<div>!= &nbsp; Not equal &nbsp;&nbsp; 5 != 2 → True</div>
<div>&gt; &nbsp;&nbsp; Greater than &nbsp; 5 &gt; 2 → True</div>
<div>&lt; &nbsp;&nbsp; Less than &nbsp;&nbsp;&nbsp; 5 &lt; 2 → False</div>
<div>&gt;= Greater/equal &nbsp; 5 &gt;= 5 → True</div>
<div>&lt;= Less/equal &nbsp;&nbsp;&nbsp; 2 &lt;= 5 → True</div>
</div>
</div>

<div class="operator-card">
<h2>03. Assignment Operators</h2>
<p>Used to assign or update values in variables.</p>
<div class="operator-code">
<div>= &nbsp;&nbsp; x = 5 &nbsp;&nbsp;&nbsp; Assign 5 to x</div>
<div>+= &nbsp; x += 2 &nbsp; Same as x = x + 2</div>
<div>-= &nbsp; x -= 2 &nbsp; Same as x = x - 2</div>
<div>*= &nbsp; x *= 2 &nbsp; Same as x = x * 2</div>
<div>/= &nbsp; x /= 2 &nbsp; Same as x = x / 2</div>
<div>//= x //= 2 &nbsp; Floor division assignment</div>
<div>%= &nbsp; x %= 2 &nbsp; Modulus assignment</div>
<div>**= x **= 2 &nbsp; Exponent assignment</div>
</div>
</div>

<div class="operator-card">
<h2>04. Logical Operators</h2>
<p>Used to combine or reverse conditions.</p>
<div class="operator-code">
<div><strong>and</strong> &nbsp; Both conditions must be True</div>
<div>True and True → True</div>
<div><strong>or</strong> &nbsp;&nbsp; At least one must be True</div>
<div>True or False → True</div>
<div><strong>not</strong> &nbsp; Reverses the result</div>
<div>not True → False</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}

.operator-page {
  width: 100%;
  box-sizing: border-box;
}

.operator-page h1 {
  color: #147DC1 ;
  font-size: 23px;
  margin: 0 0 7px;
}

.operator-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}

.operator-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}

.operator-card h2 {
  color: #BDE7FF;
  font-size: 13px;
  margin: 0 0 4px;
}

.operator-card p {
  font-size: 10px;
  line-height: 1.3;
  margin: 2px 0 5px;
}

.operator-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 6px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.55;
  overflow-wrap: anywhere;
}
</style>


---

<div class="bitwise-page">

<h1>5. Understanding Bitwise AND (&amp;) and OR (|)</h1>
<p class="bitwise-subtitle">Bitwise operators compare binary digits (bits) one position at a time.</p>

<div class="bitwise-grid">

<div class="bitwise-card">
<h2>01. Bitwise AND (&amp;)</h2>
<p>AND returns <strong>1 only when BOTH bits are 1</strong>. Otherwise, the result is 0.</p>

<div class="bitwise-example">
<div class="bitwise-label">Example: a = 5, b = 3</div>
<div class="bitwise-binary">
<div>5 in binary &nbsp;&nbsp; 1 &nbsp; 0 &nbsp; 1</div>
<div>3 in binary &nbsp;&nbsp; 0 &nbsp; 1 &nbsp; 1</div>
<div class="bitwise-line"></div>
<div>AND (&amp;) &nbsp;&nbsp;&nbsp;&nbsp; 0 &nbsp; 0 &nbsp; 1</div>
</div>
<div class="bitwise-result">001 in binary = 1 in decimal</div>
<div class="bitwise-code">
<div>a = 5</div>
<div>b = 3</div>
<div>print(a &amp; b)</div>
</div>
<div class="bitwise-output">Output: 1</div>
</div>

<div class="bitwise-rule">
<strong>AND rule:</strong> 1 &amp; 1 = 1; all other combinations give 0.
</div>
</div>

<div class="bitwise-card">
<h2>02. Bitwise OR (|)</h2>
<p>OR returns <strong>1 when AT LEAST ONE bit is 1</strong>. It returns 0 only when both bits are 0.</p>

<div class="bitwise-example">
<div class="bitwise-label">Example: a = 5, b = 3</div>
<div class="bitwise-binary">
<div>5 in binary &nbsp;&nbsp; 1 &nbsp; 0 &nbsp; 1</div>
<div>3 in binary &nbsp;&nbsp; 0 &nbsp; 1 &nbsp; 1</div>
<div class="bitwise-line"></div>
<div>OR (|) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 &nbsp; 1 &nbsp; 1</div>
</div>
<div class="bitwise-result">111 in binary = 7 in decimal</div>
<div class="bitwise-code">
<div>a = 5</div>
<div>b = 3</div>
<div>print(a | b)</div>
</div>
<div class="bitwise-output">Output: 7</div>
</div>

<div class="bitwise-rule">
<strong>OR rule:</strong> 0 | 0 = 0; all other combinations give 1.
</div>
</div>

</div>

<div class="bitwise-bottom">
<h2>Truth Table: AND and OR</h2>
<table class="bitwise-table">
<thead>
<tr><th>A</th><th>B</th><th>A &amp; B</th><th>A | B</th></tr>
</thead>
<tbody>
<tr><td>1</td><td>1</td><td>1</td><td>1</td></tr>
<tr><td>0</td><td>1</td><td>0</td><td>1</td></tr>
<tr><td>1</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>0</td><td>0</td><td>0</td><td>0</td></tr>
</tbody>
</table>
<p class="bitwise-note">AND: both bits must be 1. OR: at least one bit must be 1.</p>
</div>

</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.bitwise-page {
  width: 100%;
  box-sizing: border-box;
}
.bitwise-page h1 {
  color: #0D5D91;
  font-size: 23px;
  margin: 0 0 3px;
}
.bitwise-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.bitwise-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}
.bitwise-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 8px;
  min-width: 0;
  box-sizing: border-box;
}
.bitwise-card h2 {
  color: #BDE7FF;
  font-size: 14px;
  margin: 0 0 4px;
}
.bitwise-card p {
  font-size: 10px;
  line-height: 1.4;
  margin: 3px 0 6px;
}
.bitwise-example {
  background: rgba(0,0,0,0.17);
  border-radius: 5px;
  padding: 7px;
}
.bitwise-label {
  color: #BDE7FF;
  font-size: 10px;
  margin-bottom: 5px;
}
.bitwise-binary {
  font-family: monospace;
  font-size: 10px;
  line-height: 1.8;
}
.bitwise-line {
  border-top: 1px solid #BDE7FF;
  margin: 3px 0;
}
.bitwise-result {
  color: #BDE7FF;
  font-size: 10px;
  font-weight: bold;
  margin: 5px 0;
}
.bitwise-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  font-family: monospace;
  font-size: 10px;
  line-height: 1.5;
}
.bitwise-output {
  font-size: 10px;
  color: #BDE7FF;
  margin-top: 4px;
}
.bitwise-rule {
  font-size: 9px;
  margin-top: 6px;
  line-height: 1.4;
}
.bitwise-bottom {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 5px;
  padding: 4px 6px;
  margin-top: 5px;
}
.bitwise-bottom h2 {
  color: #BDE7FF;
  font-size: 10px;
  margin: 0 0 3px;
}
.bitwise-table {
  width: 65%;
  margin: 0 auto;
  border-collapse: collapse;
  font-size: 8px;
  text-align: center;
}
.bitwise-table th,
.bitwise-table td {
  border: 1px solid #38A9E8;
  padding: 2px;
  line-height: 1.1;
}
.bitwise-table th {
  color: #BDE7FF;
  background: #084B78;
}
.bitwise-note {
  font-size: 8px;
  margin: 3px 0 0;
  text-align: center;
}
</style>


---

<div class="xor-page">

<h1>Understanding Bitwise XOR (^) and NOT (~)</h1>
<p class="xor-subtitle">XOR compares two bits, while NOT reverses every bit.</p>

<div class="xor-grid">

<div class="xor-card">
<h2>03. Bitwise XOR (^)</h2>
<p>XOR returns <strong>1 when the two bits are DIFFERENT</strong>. If they are the same, it returns 0.</p>

<div class="xor-example">
<div class="xor-label">Example: a = 5, b = 3</div>
<div class="xor-binary">
<div>5 in binary &nbsp;&nbsp; 1 &nbsp; 0 &nbsp; 1</div>
<div>3 in binary &nbsp;&nbsp; 0 &nbsp; 1 &nbsp; 1</div>
<div class="xor-line"></div>
<div>XOR (^) &nbsp;&nbsp;&nbsp;&nbsp; 1 &nbsp; 1 &nbsp; 0</div>
</div>
<div class="xor-result">110 in binary = 6 in decimal</div>
<div class="xor-code">
<div>a = 5</div>
<div>b = 3</div>
<div>print(a ^ b)</div>
</div>
<div class="xor-output">Output: 6</div>
</div>

<div class="xor-rule">
<strong>XOR rule:</strong> Different bits give 1; identical bits give 0.
</div>
</div>

<div class="xor-card">
<h2>04. Bitwise NOT (~)</h2>
<p>NOT reverses every bit: <strong>1 becomes 0</strong>, and <strong>0 becomes 1</strong>.</p>

<div class="xor-example">
<div class="xor-label">Example: a = 5</div>
<div class="xor-binary">
<div>5 in binary &nbsp;&nbsp; 0 &nbsp; 0 &nbsp; 0 &nbsp; 0 &nbsp; 0 &nbsp; 1 &nbsp; 0 &nbsp; 1</div>
<div class="xor-line"></div>
<div>NOT (~) &nbsp;&nbsp;&nbsp;&nbsp; 1 &nbsp; 1 &nbsp; 1 &nbsp; 1 &nbsp; 1 &nbsp; 0 &nbsp; 1 &nbsp; 0</div>
</div>
<div class="xor-result">~5 = -6 in decimal</div>
<div class="xor-code">
<div>a = 5</div>
<div>print(~a)</div>
</div>
<div class="xor-output">Output: -6</div>
</div>

<div class="xor-rule">
<strong>NOT rule:</strong> Every bit is flipped. Python uses signed integer representation, so ~5 = -(5 + 1) = -6.
</div>
</div>

</div>

<div class="xor-bottom">
<h2>Truth Table: XOR and NOT</h2>
<table class="xor-table">
<thead>
<tr><th>A</th><th>B</th><th>A ^ B</th><th>~A</th></tr>
</thead>
<tbody>
<tr><td>0</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>0</td><td>1</td><td>1</td><td>1</td></tr>
<tr><td>1</td><td>0</td><td>1</td><td>0</td></tr>
<tr><td>1</td><td>1</td><td>0</td><td>0</td></tr>
</tbody>
</table>
<p class="xor-note">XOR: different bits produce 1. NOT: reverses each individual bit.</p>
</div>

</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.xor-page {
  width: 100%;
  box-sizing: border-box;
}
.xor-page h1 {
  color: #0D5D91;
  font-size: 23px;
  margin: 0 0 3px;
}
.xor-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.xor-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}
.xor-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 8px;
  min-width: 0;
  box-sizing: border-box;
}
.xor-card h2 {
  color: #BDE7FF;
  font-size: 14px;
  margin: 0 0 4px;
}
.xor-card p {
  font-size: 10px;
  line-height: 1.4;
  margin: 3px 0 6px;
}
.xor-example {
  background: rgba(0,0,0,0.17);
  border-radius: 5px;
  padding: 7px;
}
.xor-label {
  color: #BDE7FF;
  font-size: 10px;
  margin-bottom: 5px;
}
.xor-binary {
  font-family: monospace;
  font-size: 9px;
  line-height: 1.8;
  overflow-wrap: anywhere;
}
.xor-line {
  border-top: 1px solid #BDE7FF;
  margin: 3px 0;
}
.xor-result {
  color: #BDE7FF;
  font-size: 10px;
  font-weight: bold;
  margin: 5px 0;
}
.xor-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  font-family: monospace;
  font-size: 10px;
  line-height: 1.5;
}
.xor-output {
  font-size: 10px;
  color: #BDE7FF;
  margin-top: 4px;
}
.xor-rule {
  font-size: 9px;
  margin-top: 6px;
  line-height: 1.4;
}
.xor-bottom {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 5px;
  padding: 4px 6px;
  margin-top: 5px;
}
.xor-bottom h2 {
  color: #BDE7FF;
  font-size: 10px;
  margin: 0 0 3px;
}
.xor-table {
  width: 65%;
  margin: 0 auto;
  border-collapse: collapse;
  font-size: 8px;
  text-align: center;
}
.xor-table th,
.xor-table td {
  border: 1px solid #38A9E8;
  padding: 2px;
  line-height: 1.1;
}
.xor-table th {
  color: #BDE7FF;
  background: #084B78;
}
.xor-note {
  font-size: 8px;
  margin: 3px 0 0;
  text-align: center;
}
</style>


---

<div class="shift-page">

<h1>Understanding Bitwise Shift Operators</h1>
<p class="shift-subtitle">Shift operators move the bits of a number to the left or right.</p>

<div class="shift-grid">

<div class="shift-card">
<h2>05. Left Shift (&lt;&lt;)</h2>
<p>Moves all bits to the left. Empty positions on the right are filled with zeros.</p>

<div class="shift-example">
<div class="shift-label">Example: a = 5</div>
<div class="shift-binary">
<div>Original: &nbsp;&nbsp; 0 &nbsp; 1 &nbsp; 0 &nbsp; 1</div>
<div>Shift left: 1 &nbsp; 0 &nbsp; 1 &nbsp; 0 &nbsp; 0</div>
</div>
<div class="shift-explain">
<strong>Step-by-step:</strong>
<div>5 in binary = 101</div>
<div>5 &lt;&lt; 1 = 1010</div>
<div>1010 in decimal = 10</div>
</div>
<div class="shift-code">
<div>a = 5</div>
<div>print(a &lt;&lt; 1)</div>
</div>
<div class="shift-output">Output: 10</div>
</div>

<div class="shift-rule">
<strong>Remember:</strong> Shifting left by 1 position multiplies a positive integer by 2.
</div>
</div>

<div class="shift-card">
<h2>06. Right Shift (&gt;&gt;)</h2>
<p>Moves all bits to the right. Bits that move beyond the right end are discarded.</p>

<div class="shift-example">
<div class="shift-label">Example: a = 5</div>
<div class="shift-binary">
<div>Original: &nbsp;&nbsp; 0 &nbsp; 1 &nbsp; 0 &nbsp; 1</div>
<div>Shift right: 0 &nbsp; 0 &nbsp; 1 &nbsp; 0</div>
</div>
<div class="shift-explain">
<strong>Step-by-step:</strong>
<div>5 in binary = 101</div>
<div>5 &gt;&gt; 1 = 10</div>
<div>10 in decimal = 2</div>
</div>
<div class="shift-code">
<div>a = 5</div>
<div>print(a &gt;&gt; 1)</div>
</div>
<div class="shift-output">Output: 2</div>
</div>

<div class="shift-rule">
<strong>Remember:</strong> Shifting a positive integer right by 1 position is like dividing by 2 and taking the whole-number result.
</div>
</div>

</div>

<div class="shift-bottom">
<h2>Compare the Two Operators</h2>
<table class="shift-table">
<thead>
<tr><th>Operation</th><th>Binary Result</th><th>Decimal Result</th><th>Effect</th></tr>
</thead>
<tbody>
<tr><td>5 &lt;&lt; 1</td><td>1010</td><td>10</td><td>Multiply by 2</td></tr>
<tr><td>5 &lt;&lt; 2</td><td>10100</td><td>20</td><td>Multiply by 4</td></tr>
<tr><td>5 &gt;&gt; 1</td><td>10</td><td>2</td><td>Divide by 2</td></tr>
<tr><td>5 &gt;&gt; 2</td><td>1</td><td>1</td><td>Divide by 4</td></tr>
</tbody>
</table>
<p class="shift-note">The number after the operator tells Python how many positions to shift.</p>
</div>

</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.shift-page {
  width: 100%;
  box-sizing: border-box;
}
.shift-page h1 {
  color: #147DC1;
  font-size: 23px;
  margin: 0 0 3px;
}
.shift-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.shift-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}
.shift-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 8px;
  min-width: 0;
  box-sizing: border-box;
}
.shift-card h2 {
  color: #BDE7FF;
  font-size: 14px;
  margin: 0 0 4px;
}
.shift-card p {
  font-size: 10px;
  line-height: 1.4;
  margin: 3px 0 6px;
}
.shift-example {
  background: rgba(0,0,0,0.17);
  border-radius: 5px;
  padding: 7px;
}
.shift-label {
  color: #BDE7FF;
  font-size: 10px;
  margin-bottom: 5px;
}
.shift-binary {
  font-family: monospace;
  font-size: 10px;
  line-height: 1.8;
  white-space: nowrap;
}
.shift-explain {
  font-size: 9px;
  line-height: 1.5;
  margin-top: 5px;
}
.shift-explain strong {
  color: #BDE7FF;
}
.shift-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 10px;
  line-height: 1.5;
}
.shift-output {
  font-size: 10px;
  color: #BDE7FF;
  margin-top: 4px;
}
.shift-rule {
  font-size: 9px;
  margin-top: 6px;
  line-height: 1.4;
}
.shift-bottom {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 5px;
  padding: 5px 6px;
  margin-top: 6px;
}
.shift-bottom h2 {
  color: #BDE7FF;
  font-size: 10px;
  margin: 0 0 4px;
}
.shift-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 8px;
  text-align: center;
}
.shift-table th,
.shift-table td {
  border: 1px solid #38A9E8;
  padding: 3px;
  line-height: 1.2;
}
.shift-table th {
  color: #BDE7FF;
  background: #084B78;
}
.shift-note {
  font-size: 8px;
  margin: 4px 0 0;
  text-align: center;
}
</style>



---

<div class="operator-page">
<h1>Types of Python Operators (6–7)</h1>
<p class="operator-subtitle">Membership and Identity Operators</p>

<div class="operator-card">
<h2>06. Membership Operators</h2>
<p>Used to check whether a value exists in a sequence, such as a string, list or tuple.</p>
<table class="operator-table">
<tr><th>Operator</th><th>Description</th><th>Example</th><th>Output</th></tr>
<tr><td><code>in</code></td><td>Returns True if a value exists.</td><td><code>"Apple" in fruits</code></td><td>True</td></tr>
<tr><td><code>not in</code></td><td>Returns True if a value does not exist.</td><td><code>"Mango" not in fruits</code></td><td>True</td></tr>
</table>
<div class="operator-code">
fruits = ["Apple", "Orange", "Banana"]<br>
print("Apple" in fruits)<br>
print("Mango" not in fruits)
</div>
</div>

<div class="operator-card">
<h2>07. Identity Operators</h2>
<p>Used to check whether two variables refer to the same object in memory.</p>
<table class="operator-table">
<tr><th>Operator</th><th>Description</th><th>Example</th><th>Output</th></tr>
<tr><td><code>is</code></td><td>Returns True if both variables refer to the same object.</td><td><code>a is b</code></td><td>True</td></tr>
<tr><td><code>is not</code></td><td>Returns True if both variables refer to different objects.</td><td><code>a is not c</code></td><td>True</td></tr>
</table>
<div class="operator-code">
a = [1, 2, 3]<br>
b = a<br>
c = [1, 2, 3]<br>
print(a is b)<br>
print(a is not c)
</div>
</div>

<div class="operator-note">
<strong>Remember:</strong> Membership checks whether a value exists. Identity checks whether two variables refer to the same object.
</div>
</div>

<style>
.operator-page {
background: #0D5D91;
color: #000;
height: 100%;
padding: 10px 20px;
box-sizing: border-box;
border-radius: 12px;
}
.operator-page h1 {
text-align: center;
font-size: 24px;
margin: 0;
color: #fff;
}
.operator-subtitle {
text-align: center;
font-size: 10px;
color: #BDE7FF;
margin: 2px 0 7px;
}
.operator-card {
background: #147DC1;
border: 1px solid #38A9E8;
border-radius: 8px;
padding: 6px 9px;
margin-bottom: 5px;
}
.operator-card h2 {
font-size: 15px;
color: #fff;
margin: 0 0 2px;
}
.operator-card p {
font-size: 10px;
margin: 0 0 4px;
}
.operator-table {
width: 100%;
border-collapse: collapse;
font-size: 9px;
text-align: left;
}
.operator-table th {
background: #0D5D91;
color: #fff;
}
.operator-table th,
.operator-table td {
border: 1px solid #72BDE9;
padding: 2px 4px;
line-height: 1.2;
}
.operator-table td {
background: #176DA6;
}
.operator-table code {
color: #000;
font-size: 9px;
}
.operator-code {
background: #0D5D91;
padding: 4px 7px;
border-radius: 5px;
margin-top: 4px;
font-family: monospace;
font-size: 9px;
line-height: 1.3;
}
.operator-note {
border-left: 3px solid #38A9E8;
background: #0D5D91;
padding: 5px 7px;
font-size: 9px;
border-radius: 4px;
margin-top: 3px;
}
.operator-note strong {
color: #000;
}
</style>


---

<div class="assignment-page">
<h1>Python Operators — Exercise</h1>
<p class="assignment-subtitle">Predict the output and explain your answers.</p>

<div class="assignment-instruction">
<strong>Instructions:</strong> Study each code snippet and determine its output manually.
</div>

<div class="assignment-section">
<h2>01. Predict the Output</h2>

<div class="question">
<strong>1.</strong> What will be the output?
<div class="question-code">
a = 15<br>
b = 4<br>
print(a // b + a % b * 2)
</div>
</div>

<div class="question">
<strong>2.</strong> What will be the output? Explain the order of evaluation.
<div class="question-code">
x = 10<br>
y = 5<br>
print(x > y and x % y == 0 or y == 10)
</div>
</div>

<div class="question">
<strong>3.</strong> Determine the output of the bitwise operations.
<div class="question-code">
a = 6<br>
b = 3<br>
print(a &amp; b, a | b, a ^ b)
</div>
</div>

<div class="question">
<strong>4.</strong> What will be the output? Explain how the values change.
<div class="question-code">
x = 12<br>
print(x &lt;&lt; 2)<br>
print(x &gt;&gt; 1)
</div>
</div>
</div>

<div class="assignment-footer">
<strong>Challenge:</strong> Solve all four questions before running the code in Python.
</div>
</div>

<style>
.assignment-page {
background: #0D5D91;
color: white;
height: 100%;
padding: 9px 18px;
box-sizing: border-box;
border-radius: 12px;
}
.assignment-page h1 {
text-align: center;
font-size: 21px;
margin: 0;
color: white;
}
.assignment-subtitle {
text-align: center;
color: #BDE7FF;
font-size: 9px;
margin: 2px 0 6px;
}
.assignment-instruction {
background: #147DC1;
border-left: 3px solid #38A9E8;
padding: 5px 8px;
margin-bottom: 6px;
font-size: 9px;
}
.assignment-section {
background: #147DC1;
border: 1px solid #38A9E8;
border-radius: 7px;
padding: 7px 10px;
margin-bottom: 6px;
}
.assignment-section h2 {
font-size: 14px;
color: #BDE7FF;
margin: 0 0 3px;
}
.question {
font-size: 9px;
line-height: 1.3;
margin: 5px 0 7px;
}
.question-code {
background: #0D5D91;
padding: 4px 8px;
border-radius: 5px;
font-family: monospace;
font-size: 9px;
line-height: 1.3;
margin-top: 3px;
}
.assignment-footer {
background: #0D5D91;
border-left: 3px solid #38A9E8;
padding: 6px 8px;
font-size: 9px;
border-radius: 4px;
}
.assignment-footer strong {
color: #BDE7FF;
}
</style>


---

<div class="assignment-page">
<h1>Python Operators — Exercise</h1>
<p class="assignment-subtitle">Explain your reasoning and solve practical coding challenges.</p>

<div class="assignment-grid">
<div class="assignment-column">
<div class="assignment-section">
<h2>02. Explain Your Reasoning</h2>
<div class="question"><strong>5.</strong> What is the difference between <code>==</code> and <code>is</code>? Give an example where they produce different results.</div>
<div class="question"><strong>6.</strong> Explain why <code>not True or False and True</code> evaluates to <code>False</code>. Consider operator precedence.</div>
<div class="question"><strong>7.</strong> What is the difference between the bitwise operator <code>&amp;</code> and the logical operator <code>and</code>?</div>
</div>

<div class="assignment-section">
<h2>03. Practical Coding Challenges</h2>
<div class="question"><strong>1.</strong> Given <code>numbers = [10, 20, 30, 40, 50]</code>, check whether 30 exists and 60 does not exist in the list.</div>
<div class="question"><strong>2.</strong> Create two variables that reference the same list and a third variable containing an identical list. Use <code>is</code> and <code>==</code> to demonstrate the difference.</div>
</div>
</div>

<div class="assignment-column">
<div class="assignment-section">
<h2>04. Challenge Questions</h2>
<div class="question"><strong>12.</strong> Without using multiplication (<code>*</code>), use a bitwise operator to multiply 7 by 8.</div>
<div class="question"><strong>13.</strong> What will this code print? Explain why.
<div class="question-code">a = 5<br>b = 2<br>c = 3<br>print(a + b * c ** 2 // 2)</div>
</div>
<div class="question"><strong>14.</strong> Write a single condition using logical operators to check whether a student's score is at least 70 but below 90, and the student has completed all assignments.</div>
</div>
</div>
</div>

<div class="assignment-footer">
<strong>Instructions:</strong> Write your answers in Python and explain the logic behind each solution.
</div>
</div>

<style>
.assignment-page {
background: #0D5D91;
color: white;
height: 100%;
padding: 9px 15px;
box-sizing: border-box;
border-radius: 12px;
}
.assignment-page h1 {
text-align: center;
font-size: 21px;
margin: 0;
color: white;
}
.assignment-subtitle {
text-align: center;
color: #BDE7FF;
font-size: 9px;
margin: 2px 0 7px;
}
.assignment-grid {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 8px;
align-items: start;
}
.assignment-column {
min-width: 0;
}
.assignment-section {
background: #147DC1;
border: 1px solid #38A9E8;
border-radius: 7px;
padding: 7px 9px;
margin-bottom: 7px;
}
.assignment-section h2 {
font-size: 13px;
color: #BDE7FF;
margin: 0 0 5px;
}
.question {
font-size: 9px;
line-height: 1.35;
margin: 6px 0 8px;
}
.question code {
color: #10a0f3;
font-size: 9px;
}
.question-code {
background: #0D5D91;
padding: 5px 7px;
border-radius: 4px;
font-family: monospace;
font-size: 9px;
line-height: 1.35;
margin-top: 4px;
}
.assignment-footer {
background: #0D5D91;
border-left: 3px solid #38A9E8;
padding: 6px 8px;
font-size: 9px;
border-radius: 4px;
margin-top: 2px;
}
.assignment-footer strong {
color: #BDE7FF;
}
</style>


---

<div class="h-full flex items-center justify-center">

# Input and Output Statements

</div>

---

<div class="io-page">
<h1>Input and Output Statements</h1>
<p class="io-subtitle">How Python receives information and displays results.</p>

<div class="io-grid">

<div class="io-card">
<h2>01. Output Statement</h2>
<p>The <strong>print()</strong> function displays information on the screen.</p>
<div class="io-code">
<div>name = "Victor"</div>
<div>age = 25</div>
<div>print(name)</div>
<div>print(age)</div>
</div>
<div class="io-output">
<strong>Output:</strong>
<div>Victor</div>
<div>25</div>
</div>
</div>

<div class="io-card">
<h2>02. Input Statement</h2>
<p>The <strong>input()</strong> function allows a user to enter information.</p>
<div class="io-code">
<div>name = input("Enter your name: ")</div>
<div>print("Hello", name)</div>
</div>
<div class="io-output">
<strong>Example:</strong>
<div>Enter your name: Victor</div>
<div>Hello Victor</div>
</div>
</div>

<div class="io-card">
<h2>03. Receiving Numbers</h2>
<p>The <strong>input()</strong> function returns text (string). Convert it when you need a number.</p>
<div class="io-code">
<div>age = int(input("Enter your age: "))</div>
<div>print(age)</div>
</div>
<div class="io-output">
<strong>Example:</strong>
<div>Enter your age: 25</div>
<div>25</div>
</div>
</div>

<div class="io-card">
<h2>04. Displaying Multiple Values</h2>
<p>You can display multiple values using one <strong>print()</strong> statement.</p>
<div class="io-code">
<div>name = "Victor"</div>
<div>age = 25</div>
<div>print("Name:", name, "Age:", age)</div>
</div>
<div class="io-output">
<strong>Output:</strong>
<div>Name: Victor Age: 25</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.io-page {
  width: 100%;
  box-sizing: border-box;
}
.io-page h1 {
  color: #147DC1;
  font-size: 25px;
  margin: 0 0 3px;
}
.io-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.io-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.io-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.io-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.io-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.io-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.io-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
}
.io-output strong {
  color: #BDE7FF;
}
</style>


---

<div class="h-full flex items-center justify-center">

# Strings and String Methods

</div>


---

<div class="string-page">
<h1>Python Strings</h1>
<p class="string-subtitle">Understanding, creating and accessing characters in strings.</p>

<div class="string-grid">

<div class="string-card">
<h2>01. What is a String?</h2>
<p>A string is a sequence of characters enclosed in single, double or triple quotes.</p>
<div class="string-code">
<div>name = "Victor"</div>
<div>language = 'Python'</div>
<div>message = """Hello World"""</div>
</div>
</div>

<div class="string-card">
<h2>02. Creating a String</h2>
<p>Strings are created by assigning text to a variable using quotes.</p>
<div class="string-code">
<div>first_name = "Victor"</div>
<div>last_name = "Shotonwa"</div>
<div>print(first_name)</div>
<div>print(last_name)</div>
</div>
<div class="string-output">
<strong>Output:</strong>
<div>Victor</div>
<div>Shotonwa</div>
</div>
</div>

<div class="string-card">
<h2>03. String Slicing</h2>
<p>String slicing extracts part of a string using index positions.</p>
<div class="string-code">
<div>word = "PYTHON"</div>
<div>print(word[0:3])</div>
<div>print(word[2:5])</div>
<div>print(word[:4])</div>
<div>print(word[2:])</div>
</div>
<div class="string-output">
<strong>Output:</strong>
<div>PYT</div>
<div>THO</div>
<div>PYTH</div>
<div>THON</div>
</div>
</div>

<div class="string-card">
<h2>04. Accessing String Elements</h2>
<p>Use index numbers to access individual characters. Positive indexing starts at 0; negative indexing starts at -1.</p>
<div class="string-code">
<div>word = "PYTHON"</div>
<div>print(word[0])</div>
<div>print(word[3])</div>
<div>print(word[-1])</div>
<div>print(word[-2])</div>
</div>
<div class="string-output">
<strong>Output:</strong>
<div>P</div>
<div>H</div>
<div>N</div>
<div>O</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.string-page {
  width: 100%;
  box-sizing: border-box;
}
.string-page h1 {
  color: #147DC1 ;
  font-size: 25px;
  margin: 0 0 3px;
}
.string-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.string-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.string-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.string-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.string-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.string-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.string-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
}
.string-output strong {
  color: #BDE7FF;
}
</style>


---

<div class="format-page">
<h1>Python String Formatting Methods</h1>
<p class="format-subtitle">Learn how to insert variables and values into strings.</p>

<div class="format-grid">

<div class="format-card">
<h2>01. f-string Formatting</h2>
<p>Use an <strong>f</strong> before the quotation mark and curly braces to insert variables.</p>
<div class="format-code">
<div>name = "Victor"</div>
<div>age = 25</div>
<div>print(f"My name is {name}")</div>
<div>print(f"I am {age} years old")</div>
</div>
<div class="format-output">
<strong>Output:</strong>
<div>My name is Victor</div>
<div>I am 25 years old</div>
</div>
</div>

<div class="format-card">
<h2>02. format() Method</h2>
<p>Use curly braces as placeholders and the <strong>format()</strong> method to insert values.</p>
<div class="format-code">
<div>name = "Victor"</div>
<div>age = 25</div>
<div>print("My name is {}".format(name))</div>
<div>print("I am {} years old".format(age))</div>
</div>
<div class="format-output">
<strong>Output:</strong>
<div>My name is Victor</div>
<div>I am 25 years old</div>
</div>
</div>

<div class="format-card format-wide">
<h2>03. % Formatting</h2>
<p>Use placeholders such as <strong>%s</strong> for strings and <strong>%d</strong> for integers.</p>
<div class="format-code">
<div>name = "Victor"</div>
<div>age = 25</div>
<div>print("My name is %s" % name)</div>
<div>print("I am %d years old" % age)</div>
</div>
<div class="format-output">
<strong>Output:</strong>
<div>My name is Victor</div>
<div>I am 25 years old</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.format-page {
  width: 100%;
  box-sizing: border-box;
}
.format-page h1 {
  color: #147DC1;
  font-size: 24px;
  margin: 0 0 3px;
}
.format-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.format-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.format-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.format-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.format-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.format-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.format-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
}
.format-output strong {
  color: #BDE7FF;
}
.format-wide {
  grid-column: 1 / -1;
}
</style>


---

<div class="methods-page">
<h1>Common Python String Methods</h1>
<p class="methods-subtitle">String methods are built-in functions used to manipulate and examine strings.</p>

<table class="methods-table">
<thead>
<tr>
<th>Method</th>
<th>Description</th>
<th>Example</th>
<th>Output</th>
</tr>
</thead>
<tbody>
<tr>
<td>upper()</td>
<td>Converts all characters to uppercase.</td>
<td>"python".upper()</td>
<td>PYTHON</td>
</tr>
<tr>
<td>lower()</td>
<td>Converts all characters to lowercase.</td>
<td>"PYTHON".lower()</td>
<td>python</td>
</tr>
<tr>
<td>title()</td>
<td>Capitalizes the first letter of each word.</td>
<td>"hello world".title()</td>
<td>Hello World</td>
</tr>
<tr>
<td>capitalize()</td>
<td>Capitalizes the first character.</td>
<td>"python language".capitalize()</td>
<td>Python language</td>
</tr>
<tr>
<td>strip()</td>
<td>Removes leading and trailing spaces.</td>
<td>" hello ".strip()</td>
<td>hello</td>
</tr>
<tr>
<td>replace()</td>
<td>Replaces part of a string with another value.</td>
<td>"I like Java".replace("Java", "Python")</td>
<td>I like Python</td>
</tr>
<tr>
<td>split()</td>
<td>Splits a string into a list.</td>
<td>"red,blue".split(",")</td>
<td>['red', 'blue']</td>
</tr>
<tr>
<td>join()</td>
<td>Joins items into a string using a separator.</td>
<td>"-".join(["A", "B"])</td>
<td>A-B</td>
</tr>
<tr>
<td>find()</td>
<td>Returns the index of the first occurrence; -1 if not found.</td>
<td>"python".find("t")</td>
<td>2</td>
</tr>
<tr>
<td>count()</td>
<td>Counts how many times a value appears.</td>
<td>"banana".count("a")</td>
<td>3</td>
</tr>
<tr>
<td>startswith()</td>
<td>Checks if a string starts with a value.</td>
<td>"Python".startswith("Py")</td>
<td>True</td>
</tr>
<tr>
<td>endswith()</td>
<td>Checks if a string ends with a value.</td>
<td>"Python".endswith("on")</td>
<td>True</td>
</tr>
<tr>
<td>isalpha()</td>
<td>Checks if all characters are letters.</td>
<td>"Python".isalpha()</td>
<td>True</td>
</tr>
<tr>
<td>isdigit()</td>
<td>Checks if all characters are digits.</td>
<td>"12345".isdigit()</td>
<td>True</td>
</tr>
</tbody>
</table>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.methods-page {
  width: 100%;
  box-sizing: border-box;
}
.methods-page h1 {
  color: #147DC1;
  font-size: 23px;
  margin: 0 0 3px;
}
.methods-subtitle {
  font-size: 9px;
  margin: 0 0 7px;
}
.methods-table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
  background: #0D5D91;
  font-size: 8px;
  line-height: 1.25;
}
.methods-table th {
  background: #084B78;
  color: #BDE7FF;
  font-size: 9px;
  text-align: left;
}
.methods-table th,
.methods-table td {
  border: 1px solid #38A9E8;
  padding: 4px 5px;
  overflow-wrap: anywhere;
  vertical-align: middle;
}
.methods-table th:nth-child(1) {
  width: 15%;
}
.methods-table th:nth-child(2) {
  width: 31%;
}
.methods-table th:nth-child(3) {
  width: 34%;
}
.methods-table th:nth-child(4) {
  width: 20%;
}
.methods-table td:first-child {
  color: #BDE7FF;
  font-weight: bold;
  font-family: monospace;
}
.methods-table td:nth-child(3),
.methods-table td:nth-child(4) {
  font-family: monospace;
}
</style>


---

<div class="concat-page">
<h1>String Concatenation and Repetition</h1>
<p class="concat-subtitle">Combining strings and repeating strings using Python operators.</p>

<div class="concat-grid">

<div class="concat-card">
<h2>01. String Concatenation (+)</h2>
<p>Concatenation means joining two or more strings together using the <strong>+</strong> operator.</p>
<div class="concat-code">
<div>first_name = "Victor"</div>
<div>last_name = "Shotonwa"</div>
<div>full_name = first_name + " " + last_name</div>
<div>print(full_name)</div>
</div>
<div class="concat-output">
<strong>Output:</strong>
<div>Victor Shotonwa</div>
</div>
</div>

<div class="concat-card">
<h2>02. Concatenating Multiple Strings</h2>
<p>You can combine several strings in one expression.</p>
<div class="concat-code">
<div>first = "Learn"</div>
<div>second = "Python"</div>
<div>third = "Today"</div>
<div>print(first + " " + second + " " + third)</div>
</div>
<div class="concat-output">
<strong>Output:</strong>
<div>Learn Python Today</div>
</div>
</div>

<div class="concat-card">
<h2>03. String Repetition (*)</h2>
<p>Repetition means repeating a string a specified number of times using the <strong>*</strong> operator.</p>
<div class="concat-code">
<div>word = "Python "</div>
<div>print(word * 3)</div>
</div>
<div class="concat-output">
<strong>Output:</strong>
<div>Python Python Python</div>
</div>
</div>

<div class="concat-card">
<h2>04. Repeating Characters</h2>
<p>You can repeat individual characters to create patterns or separators.</p>
<div class="concat-code">
<div>symbol = "*"</div>
<div>print(symbol * 10)</div>
<div>print("-" * 10)</div>
</div>
<div class="concat-output">
<strong>Output:</strong>
<div>**********</div>
<div>----------</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.concat-page {
  width: 100%;
  box-sizing: border-box;
}
.concat-page h1 {
  color: #147DC1n;
  font-size: 24px;
  margin: 0 0 3px;
}
.concat-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.concat-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.concat-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.concat-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.concat-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.concat-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.concat-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
}
.concat-output strong {
  color: #BDE7FF;
}
</style>



---

<div class="number-page">
<h1>More Examples & Number Formatting</h1>
<p class="number-subtitle">Formatting strings, decimal places, percentages and large numbers in Python.</p>

<div class="number-grid">

<div class="number-card">
<h2>01. Formatting Decimal Places</h2>
<p>Use <strong>:.2f</strong> to display a number to 2 decimal places.</p>
<div class="number-code">
<div>price = 1250.5678</div>
<div>print(f"Price: {price:.2f}")</div>
</div>
<div class="number-output">
<strong>Output:</strong>
<div>Price: 1250.57</div>
</div>
</div>

<div class="number-card">
<h2>02. Formatting with Commas</h2>
<p>Use <strong>:,</strong> to add commas to large numbers.</p>
<div class="number-code">
<div>population = 2500000</div>
<div>print(f"{population:,}")</div>
</div>
<div class="number-output">
<strong>Output:</strong>
<div>2,500,000</div>
</div>
</div>

<div class="number-card">
<h2>03. Percentage Formatting</h2>
<p>Use <strong>:.1%</strong> to display a decimal as a percentage with one decimal place.</p>
<div class="number-code">
<div>rate = 0.8567</div>
<div>print(f"{rate:.1%}")</div>
</div>
<div class="number-output">
<strong>Output:</strong>
<div>85.7%</div>
</div>
</div>

<div class="number-card">
<h2>04. Currency Formatting</h2>
<p>Combine the currency symbol with comma and decimal formatting.</p>
<div class="number-code">
<div>amount = 1500000.5</div>
<div>print(f"₦{amount:,.2f}")</div>
</div>
<div class="number-output">
<strong>Output:</strong>
<div>₦1,500,000.50</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.number-page {
  width: 100%;
  box-sizing: border-box;
}
.number-page h1 {
  color: #147DC1;
  font-size: 24px;
  margin: 0 0 3px;
}
.number-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.number-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.number-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.number-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.number-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.number-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.number-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
}
.number-output strong {
  color: #BDE7FF;
}
</style>


---

<div class="align-page">
<h1>Width and Alignment Formatting</h1>
<p class="align-subtitle">Control the spacing and position of values when displaying strings.</p>

<div class="align-grid">

<div class="align-card">
<h2>01. Left Alignment (&lt;)</h2>
<p>Positions the text to the left within the specified width.</p>
<div class="align-code">
<div>name = "Python"</div>
<div>print(f"|{name:&lt;10}|")</div>
</div>
<div class="align-output">
<strong>Output:</strong>
<div>|Python    |</div>
</div>
</div>

<div class="align-card">
<h2>02. Right Alignment (&gt;)</h2>
<p>Positions the text to the right within the specified width.</p>
<div class="align-code">
<div>name = "Python"</div>
<div>print(f"|{name:&gt;10}|")</div>
</div>
<div class="align-output">
<strong>Output:</strong>
<div>|    Python|</div>
</div>
</div>

<div class="align-card">
<h2>03. Centre Alignment (^)</h2>
<p>Positions the text in the centre within the specified width.</p>
<div class="align-code">
<div>name = "Python"</div>
<div>print(f"|{name:^10}|")</div>
</div>
<div class="align-output">
<strong>Output:</strong>
<div>|  Python  |</div>
</div>
</div>

<div class="align-card">
<h2>04. Custom Fill Character</h2>
<p>Use a character before the alignment symbol to fill empty spaces.</p>
<div class="align-code">
<div>name = "Python"</div>
<div>print(f"{name:*^12}")</div>
</div>
<div class="align-output">
<strong>Output:</strong>
<div>***Python***</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.align-page {
  width: 100%;
  box-sizing: border-box;
}
.align-page h1 {
  color: #147DC1;
  font-size: 24px;
  margin: 0 0 3px;
}
.align-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.align-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.align-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.align-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.align-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.align-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.align-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
  font-family: monospace;
}
.align-output strong {
  color: #BDE7FF;
  font-family: sans-serif;
}
</style>


---

<div class="h-full flex items-center justify-center">

# Python Lists

</div>


---

<div class="list-page">
<h1>Python Lists</h1>
<p class="list-subtitle">Understanding, creating and accessing list elements.</p>

<div class="list-grid">

<div class="list-card">
<h2>01. What is a List?</h2>
<p>A list is an ordered collection of items that can store multiple values in a single variable. Lists are changeable and allow duplicate values.</p>
<div class="list-code">
<div>fruits = ["Apple", "Mango", "Orange"]</div>
<div>numbers = [10, 20, 30, 40]</div>
</div>
</div>

<div class="list-card">
<h2>02. Creating a List</h2>
<p>Lists are created using square brackets <strong>[ ]</strong>, with items separated by commas.</p>
<div class="list-code">
<div>names = ["Victor", "Musa", "Amina"]</div>
<div>numbers = [10, 20, 30]</div>
<div>mixed = ["Victor", 25, True]</div>
<div>empty = []</div>
<div>print(names)</div>
</div>
<div class="list-output">
<strong>Output:</strong>
<div>['Victor', 'Musa', 'Amina']</div>
</div>
</div>

<div class="list-card list-wide">
<h2>03. Accessing List Elements</h2>
<p>Use index numbers to access individual items. Positive indexing starts at 0, while negative indexing starts at -1.</p>
<div class="list-code">
<div>fruits = ["Apple", "Mango", "Orange", "Banana"]</div>
<div>print(fruits[0])</div>
<div>print(fruits[2])</div>
<div>print(fruits[-1])</div>
<div>print(fruits[-2])</div>
</div>
<div class="list-output">
<strong>Output:</strong>
<div>Apple</div>
<div>Orange</div>
<div>Banana</div>
<div>Orange</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.list-page {
  width: 100%;
  box-sizing: border-box;
}
.list-page h1 {
  color: #147DC1;
  font-size: 25px;
  margin: 0 0 3px;
}
.list-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.list-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.list-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.list-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.list-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.list-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.list-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
}
.list-output strong {
  color: #BDE7FF;
}
.list-wide {
  grid-column: 1 / -1;
}
</style>


---

<div class="list-edit-page">
<h1>Modifying Python Lists</h1>
<p class="list-edit-subtitle">Learn how to update, add, remove and sort list elements.</p>

<div class="list-edit-grid">

<div class="list-edit-card">
<h2>01. Modifying a List</h2>
<p>Change an existing element by assigning a new value to its index.</p>
<div class="list-edit-code">
<div>fruits = ["Apple", "Mango", "Orange"]</div>
<div>fruits[1] = "Pineapple"</div>
<div>print(fruits)</div>
</div>
<div class="list-edit-output">
<strong>Output:</strong>
<div>['Apple', 'Pineapple', 'Orange']</div>
</div>
</div>

<div class="list-edit-card">
<h2>02. Adding to a List</h2>
<p>Use <strong>append()</strong> to add one item, <strong>insert()</strong> to add at a specific position, and <strong>extend()</strong> to add multiple items.</p>
<div class="list-edit-code">
<div>fruits = ["Apple", "Mango"]</div>
<div>fruits.append("Orange")</div>
<div>fruits.insert(1, "Banana")</div>
<div>fruits.extend(["Grape", "Pear"])</div>
<div>print(fruits)</div>
</div>
<div class="list-edit-output">
<strong>Output:</strong>
<div>['Apple', 'Banana', 'Mango', 'Orange', 'Grape', 'Pear']</div>
</div>
</div>

<div class="list-edit-card">
<h2>03. Removing from a List</h2>
<p>Use <strong>remove()</strong> to remove a value, <strong>pop()</strong> to remove an item by index (last item by default), and <strong>del</strong> to delete an item by index.</p>
<div class="list-edit-code">
<div>fruits = ["Apple", "Mango", "Orange", "Banana"]</div>
<div>fruits.remove("Mango")</div>
<div>fruits.pop()</div>
<div>del fruits[0]</div>
<div>print(fruits)</div>
</div>
<div class="list-edit-output">
<strong>Output:</strong>
<div>['Orange']</div>
</div>
</div>

<div class="list-edit-card">
<h2>04. Sorting a List</h2>
<p>Use <strong>sort()</strong> to arrange list elements in ascending or descending order.</p>
<div class="list-edit-code">
<div>numbers = [40, 10, 30, 20]</div>
<div>numbers.sort()</div>
<div>print(numbers)</div>
<div>numbers.sort(reverse=True)</div>
<div>print(numbers)</div>
</div>
<div class="list-edit-output">
<strong>Output:</strong>
<div>[10, 20, 30, 40]</div>
<div>[40, 30, 20, 10]</div>
</div>
</div>

</div>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.list-edit-page {
  width: 100%;
  box-sizing: border-box;
}
.list-edit-page h1 {
  color: #147DC1;
  font-size: 25px;
  margin: 0 0 3px;
}
.list-edit-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.list-edit-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7px;
}
.list-edit-card {
  background: #0D5D91;
  border: 1px solid #38A9E8;
  border-radius: 6px;
  padding: 7px;
  min-width: 0;
  box-sizing: border-box;
}
.list-edit-card h2 {
  color: #BDE7FF;
  font-size: 12px;
  margin: 0 0 3px;
}
.list-edit-card p {
  font-size: 9px;
  line-height: 1.35;
  margin: 3px 0;
}
.list-edit-code {
  background: rgba(0,0,0,0.2);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-family: monospace;
  font-size: 8px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.list-edit-output {
  background: rgba(255,255,255,0.1);
  border-radius: 4px;
  padding: 5px;
  margin-top: 5px;
  font-size: 9px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.list-edit-output strong {
  color: #BDE7FF;
}
</style>


---

<div class="list-method-page">
<h1>Common Python List Methods</h1>
<p class="list-method-subtitle">Useful built-in methods for working with Python lists.</p>

<table class="list-method-table">
<thead>
<tr>
<th>Method</th>
<th>Description</th>
<th>Example</th>
<th>Output</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>append()</code></td>
<td>Adds an item to the end.</td>
<td><code>[1, 2].append(3)</code></td>
<td><code>[1, 2, 3]</code></td>
</tr>
<tr>
<td><code>extend()</code></td>
<td>Adds multiple items from an iterable.</td>
<td><code>[1, 2].extend([3, 4])</code></td>
<td><code>[1, 2, 3, 4]</code></td>
</tr>
<tr>
<td><code>insert()</code></td>
<td>Adds an item at a specified index.</td>
<td><code>[1, 3].insert(1, 2)</code></td>
<td><code>[1, 2, 3]</code></td>
</tr>
<tr>
<td><code>remove()</code></td>
<td>Removes the first matching value.</td>
<td><code>[1, 2, 3].remove(2)</code></td>
<td><code>[1, 3]</code></td>
</tr>
<tr>
<td><code>pop()</code></td>
<td>Removes and returns an item by index; last by default.</td>
<td><code>[1, 2, 3].pop()</code></td>
<td><code>3</code></td>
</tr>
<tr>
<td><code>clear()</code></td>
<td>Removes all items from the list.</td>
<td><code>[1, 2].clear()</code></td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>index()</code></td>
<td>Returns the index of the first matching value.</td>
<td><code>[10, 20, 30].index(20)</code></td>
<td><code>1</code></td>
</tr>
<tr>
<td><code>count()</code></td>
<td>Counts how many times a value appears.</td>
<td><code>[1, 2, 2, 3].count(2)</code></td>
<td><code>2</code></td>
</tr>
<tr>
<td><code>sort()</code></td>
<td>Sorts the list in ascending order by default.</td>
<td><code>[3, 1, 2].sort()</code></td>
<td><code>[1, 2, 3]</code></td>
</tr>
<tr>
<td><code>reverse()</code></td>
<td>Reverses the order of list items.</td>
<td><code>[1, 2, 3].reverse()</code></td>
<td><code>[3, 2, 1]</code></td>
</tr>
<tr>
<td><code>copy()</code></td>
<td>Returns a shallow copy of the list.</td>
<td><code>[1, 2].copy()</code></td>
<td><code>[1, 2]</code></td>
</tr>
</tbody>
</table>
<p class="list-method-note">Note: These methods modify the original list unless stated otherwise. <strong>index()</strong> returns a position, <strong>count()</strong> returns a number, and <strong>copy()</strong> creates a separate shallow copy.</p>
</div>

<style>
.slidev-page {
  background: #147DC1 !important;
  color: white !important;
}
.list-method-page {
  width: 100%;
  box-sizing: border-box;
}
.list-method-page h1 {
  color: #38A9E8;
  font-size: 24px;
  margin: 0 0 3px;
}
.list-method-subtitle {
  font-size: 10px;
  margin: 0 0 8px;
}
.list-method-table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
  background: #0D5D91;
  font-size: 9px;
}
.list-method-table th,
.list-method-table td {
  border: 1px solid #38A9E8;
  padding: 5px 6px;
  text-align: left;
  vertical-align: middle;
  overflow-wrap: anywhere;
  line-height: 1.3;
}
.list-method-table th {
  background: #084B78;
  color: #BDE7FF;
  font-size: 9px;
}
.list-method-table th:nth-child(1) { width: 15%; }
.list-method-table th:nth-child(2) { width: 35%; }
.list-method-table th:nth-child(3) { width: 30%; }
.list-method-table th:nth-child(4) { width: 20%; }
.list-method-table code {
  color: #38A9E8;
  font-size: 8px;
  white-space: normal;
}
.list-method-note {
  font-size: 9px;
  line-height: 1.4;
  margin: 7px 0 0;
}
</style>


---

<div class="h-full flex items-center justify-center">

# Python Tuples

</div>

