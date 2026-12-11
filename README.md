# CodeAlpha-StudentGradeTracker<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Student Grade Tracker | CodeAlpha Java Internship</title>
<style>
:root {
  --paper: #fbfcfd;
  --panel: #f0f4f8;
  --ink: #17233a;
  --muted: #55627a;
  --rule: #cfd9e6;
  --pen: #c8312b;
  --code-bg: #14213a;
  --code-ink: #e6edf7;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root {
    --paper: #0f1624;
    --panel: #172033;
    --ink: #e8eef8;
    --muted: #9aa8c0;
    --rule: #2a3a56;
    --pen: #ff6b63;
    --code-bg: #0a101c;
    --code-ink: #dbe6f7;
    color-scheme: dark;
  }
}
* { box-sizing: border-box; }
html { font-size: 17px; }
body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: Charter, "Bitstream Charter", "Sitka Text", Cambria, Georgia, serif;
  line-height: 1.7;
}
main { max-width: 52rem; margin: 0 auto; padding: 3rem 1.25rem 4rem; }
h1, h2, h3 { font-family: "Gill Sans", "Trebuchet MS", Candara, "Segoe UI", sans-serif; line-height: 1.2; }
h1 { font-size: 2.6rem; margin: 0 0 .4rem; letter-spacing: -.02em; }
h2 { font-size: 1.45rem; margin: 3rem 0 .8rem; padding-bottom: .4rem; border-bottom: 2px solid var(--rule); }
h3 { font-size: 1.05rem; margin: 1.6rem 0 .3rem; }
p { margin: .6rem 0; max-width: 40rem; }
.lead { font-size: 1.15rem; color: var(--muted); max-width: 38rem; }
.mark {
  display: inline-block;
  border: 3px solid var(--pen);
  color: var(--pen);
  border-radius: 50%;
  width: 3.2rem; height: 3.2rem;
  line-height: 2.7rem;
  text-align: center;
  font: 700 1.6rem "Gill Sans", "Trebuchet MS", sans-serif;
  transform: rotate(-9deg);
  vertical-align: middle;
  margin-right: .7rem;
}
.badges { display: flex; flex-wrap: wrap; gap: .5rem; margin: 1.2rem 0 0; padding: 0; list-style: none; }
.badges li { background: var(--panel); border: 1px solid var(--rule); border-radius: 4px; padding: .15rem .65rem; font: .85rem "Gill Sans", "Trebuchet MS", sans-serif; }
ul.plain { padding-left: 1.2rem; }
ul.plain li { margin: .35rem 0; }
pre, code { font-family: ui-monospace, "SF Mono", Consolas, "Liberation Mono", monospace; }
code { background: var(--panel); border: 1px solid var(--rule); border-radius: 3px; padding: .05rem .35rem; font-size: .88em; }
pre {
  background: var(--code-bg);
  color: var(--code-ink);
  border-radius: 6px;
  padding: 1rem 1.2rem;
  overflow-x: auto;
  font-size: .86rem;
  line-height: 1.55;
  margin: .9rem 0;
}
pre code { background: none; border: 0; padding: 0; font-size: inherit; }
.scroll { overflow-x: auto; }
table { border-collapse: collapse; width: 100%; font-size: .95rem; }
th, td { text-align: left; padding: .55rem .8rem; border-bottom: 1px solid var(--rule); }
th { background: var(--panel); font-family: "Gill Sans", "Trebuchet MS", sans-serif; font-weight: 600; }
td.num, th.num { text-align: right; font-variant-numeric: tabular-nums; }
.report { border: 1px solid var(--rule); border-radius: 6px; padding: 1.1rem 1.2rem 1.2rem; background:
  repeating-linear-gradient(to bottom, transparent 0, transparent 1.69rem, color-mix(in srgb, var(--rule) 55%, transparent) 1.69rem, color-mix(in srgb, var(--rule) 55%, transparent) 1.75rem); }
.report h3 { margin-top: 0; }
.report .grade-a { color: var(--pen); font-weight: 700; }
.steps { counter-reset: step; list-style: none; padding: 0; }
.steps > li { counter-increment: step; position: relative; padding-left: 2.6rem; margin: 1.1rem 0; }
.steps > li::before {
  content: counter(step);
  position: absolute; left: 0; top: .1rem;
  width: 1.8rem; height: 1.8rem; border-radius: 50%;
  background: var(--ink); color: var(--paper);
  font: 600 .9rem/1.8rem "Gill Sans", "Trebuchet MS", sans-serif;
  text-align: center;
}
nav { margin: 1.6rem 0 0; display: flex; flex-wrap: wrap; gap: .4rem 1.2rem; font-family: "Gill Sans", "Trebuchet MS", sans-serif; font-size: .95rem; }
a { color: var(--ink); text-decoration-color: var(--pen); text-underline-offset: 3px; text-decoration-thickness: 2px; }
a:hover { color: var(--pen); }
a:focus-visible { outline: 3px solid var(--pen); outline-offset: 2px; }
footer { margin-top: 3.5rem; padding-top: 1rem; border-top: 1px solid var(--rule); color: var(--muted); font-size: .9rem; }
@media (max-width: 520px) { h1 { font-size: 2rem; } html { font-size: 16px; } }
</style>
</head>
<body>
<main>
<header>
  <h1><span class="mark" aria-hidden="true">A</span>Student Grade Tracker</h1>
  <p class="lead">A console-based Java program to enter student grades, work out averages, highest and lowest scores, and print a summary report for the whole class.</p>
  <ul class="badges">
    <li>Java 8 or newer</li>
    <li>Console app</li>
    <li>CodeAlpha Java Internship, Task 1</li>
  </ul>
  <nav aria-label="Page sections">
    <a href="#features">Features</a>
    <a href="#run">How to run</a>
    <a href="#menu">Menu</a>
    <a href="#report">Sample report</a>
    <a href="#grading">Grading scale</a>
    <a href="#structure">Project structure</a>
    <a href="#data">Saved data</a>
  </nav>
</header>

<h2 id="features">What it does</h2>
<ul class="plain">
  <li>Adds, views and removes students, stored in an <code>ArrayList</code>.</li>
  <li>Accepts one grade or many at once, such as <code>85 92 78</code> or <code>85, 92, 78</code>. Anything outside 0 to 100, or not a number, is skipped with a message.</li>
  <li>Calculates each student's average, highest score, lowest score and letter grade.</li>
  <li>Prints a summary report with the class average, the single highest and lowest scores, the top performer and the grade distribution.</li>
  <li>Saves everything to <code>grades.csv</code> when you exit and loads it again the next time you start.</li>
</ul>

<h2 id="run">How to run</h2>
<ol class="steps">
  <li>
    <strong>Install Java.</strong> You need JDK 8 or newer. Check with:
    <pre><code>javac -version</code></pre>
  </li>
  <li>
    <strong>Open a terminal in the project folder</strong> (the one that contains <code>src</code>) and compile:
    <pre><code>javac -d out src/*.java</code></pre>
  </li>
  <li>
    <strong>Start the program:</strong>
    <pre><code>java -cp out Main</code></pre>
  </li>
</ol>

<h2 id="menu">Using the menu</h2>
<div class="scroll">
<table>
  <thead><tr><th>Option</th><th>What happens</th></tr></thead>
  <tbody>
    <tr><td>1. Add a new student</td><td>Asks for a name, then offers to enter grades straight away.</td></tr>
    <tr><td>2. Add grade(s) to a student</td><td>Lists students, asks for an ID, then reads one or more grades.</td></tr>
    <tr><td>3. View a student's details</td><td>Shows every grade plus average, highest, lowest and letter grade.</td></tr>
    <tr><td>4. Remove a student</td><td>Asks for confirmation before deleting.</td></tr>
    <tr><td>5. Display summary report</td><td>Prints the class table and statistics.</td></tr>
    <tr><td>6. Save data</td><td>Writes <code>grades.csv</code> immediately.</td></tr>
    <tr><td>0. Save &amp; Exit</td><td>Saves, then closes the program.</td></tr>
  </tbody>
</table>
</div>

<h2 id="report">Sample report</h2>
<p>This is what option 5 prints for three students. Rohan has no grades yet, so he shows dashes and is left out of the statistics.</p>
<div class="report">
<pre><code>                       SUMMARY REPORT
----------------------------------------------------------------------
ID   Name                   Count   Average   Highest   Lowest    Grade
----------------------------------------------------------------------
1    Aarav Sharma           3       85.00     92.00     78.00     B
2    Priya Verma            3       94.00     99.00     88.00     A
3    Rohan                  0       -         -         -         N/A
----------------------------------------------------------------------
Total students        : 3
Class average         : 89.50
Highest single score  : 99.00 (Priya Verma)
Lowest single score   : 78.00 (Aarav Sharma)
Top performer         : Priya Verma (avg 94.00)
Needs most support    : Aarav Sharma (avg 85.00)
Grade distribution    : A=1  B=1  C=0  D=0  F=0
----------------------------------------------------------------------</code></pre>
</div>

<h2 id="grading">Grading scale</h2>
<p>The letter grade comes from the student's average.</p>
<div class="scroll">
<table>
  <thead><tr><th>Average</th><th>Letter</th></tr></thead>
  <tbody>
    <tr><td>90 and above</td><td>A</td></tr>
    <tr><td>80 to 89.99</td><td>B</td></tr>
    <tr><td>70 to 79.99</td><td>C</td></tr>
    <tr><td>60 to 69.99</td><td>D</td></tr>
    <tr><td>Below 60</td><td>F</td></tr>
    <tr><td>No grades yet</td><td>N/A</td></tr>
  </tbody>
</table>
</div>

<h2 id="structure">Project structure</h2>
<pre><code>CodeAlpha_StudentGradeTracker/
├── src/
│   ├── Student.java       one student, their grades and statistics
│   ├── GradeTracker.java  the ArrayList, class statistics, CSV save and load
│   └── Main.java          console menu and input handling
├── README.html
├── README.md
└── .gitignore</code></pre>

<h2 id="data">Saved data</h2>
<p>Grades are stored in <code>grades.csv</code> in the folder you run the program from. Each line holds the student ID, the name and the grades separated by semicolons:</p>
<pre><code>1,Aarav Sharma,85.0;92.0;78.0
2,Priya Verma,95.0;88.0;99.0
3,Rohan,</code></pre>
<p>Delete this file to start with an empty class.</p>

<h2>Concepts used</h2>
<ul class="plain">
  <li>Object-oriented design with classes and encapsulation</li>
  <li><code>ArrayList</code> for storing and managing data</li>
  <li>Input validation and exception handling</li>
  <li>File handling with <code>BufferedReader</code> and <code>BufferedWriter</code></li>
</ul>

<footer>Built for the CodeAlpha Java Programming Internship.</footer>
</main>
</body>
</html>
