# Assignment 3: Continuous EDA

## Overview
This is the third programming assignment for SEIS-631: Data Preparation and Analysis. You will continue working with the Craigslist car listings dataset, this time focusing on **numerical variables** and the tools for exploring them: distributions, summary statistics, visualizations, and transformations.

A key feature of this assignment is that you will choose a **second make/model** to study alongside the Ford F-150 and compare them throughout the assignment.

This assignment is designed to take about 2–3 hours. This assignment is a "choice" assignment. It is not required, but can count toward your contracts. 

### What does successful work look like?

Your work should demonstrate that you can describe and visualize numerical distributions, compute and interpret summary statistics, apply a log transformation to clarify a skewed relationship, and reason clearly about what the patterns you observe mean in context. Successful completion means your code runs without errors, your plots are well-labeled, and your written answers go beyond restating numbers — they offer interpretation and reasoning. See the **Evaluation Criteria** section for detailed expectations.

---

## Learning Objectives
By the end of this assignment you should be able to:

- Describe the shape, center, and spread of a numerical distribution using histograms, density plots, and box plots
- Compute and interpret mean, median, standard deviation, and IQR, and explain when each measure is most appropriate
- Apply a log transformation to a skewed variable and explain how it changes what is visible in a plot
- Compare distributions across groups using side-by-side box plots and overlaid density plots
- Construct and interpret a scatterplot of two numerical variables, including after a transformation

---

## Data
You will use the same `car_listings.csv` dataset from Assignments 1 and 2. A copy has been placed in this repository. As before, do not commit the CSV file to Git.

The columns most relevant to this assignment are:

| Column       | Description                                          |
|--------------|------------------------------------------------------|
| `make`       | Vehicle manufacturer (e.g., ford, toyota)            |
| `model`      | Vehicle model (e.g., f150, camry)                    |
| `price`      | Asking price in U.S. dollars                         |
| `odometer`   | Reported odometer reading (miles)                    |
| `year`       | Vehicle model year                                   |
| `car_age`    | Computed: years since manufacture                    |
| `age_group`  | Binned car_age: New (0–5), Mid (6–12), Old (13+)     |
| `price_tier` | Binned price: Budget, Mid-Range, Premium             |

---

## Instructions
Complete all work in the provided Jupyter Notebook (`Continuous EDA.ipynb`). Some setup steps have been provided as starter code.

### Part 1: Data Preparation and Warm-Up
Repeat the cleaning steps from Assignment 2 (deduplication, string standardization, `car_age`, price filter, `age_group`, `price_tier`). Then choose a second make/model and produce histograms, density plots, box plots, and summary statistics for both the F-150 and your chosen vehicle.

### Part 2: Deep Dive — Your Chosen Make/Model
Examine how price varies by age group for your chosen vehicle. Then explore the relationship between price and odometer — first on the raw scale, then after a log transformation — and describe what the transformation reveals.

### Part 3: F-150 vs. Your Chosen Make/Model
Bring the two vehicles together and compare their price distributions using overlaid density plots, a shared summary table, and a faceted scatterplot of price vs. log(odometer). Your written answers here should do more than describe the plots: they should offer reasoning about *why* the two vehicles behave differently.

### Part 4: Reflection
Write a short reflection on the assignment.

---

## Deliverables

When you have completed your work, **follow these steps carefully before submitting**:

### 1. Clear All Outputs
- In the notebook menu, select **Kernel → Restart & Clear Output**
- This removes all previously generated output and resets the kernel

### 2. Run Everything from Top to Bottom
- Select **Run → Run All Cells**
- Ensure there are no errors and all outputs appear as expected
- **Read** your Markdown cells — they should be polished and complete, just as you would review an essay before submitting it

### 3. Commit and Push to GitHub
```bash
git add "Continuous EDA.ipynb"
git commit -m "Ready for review"
git push
```

**Final checklist before submitting:**
- [ ] Kernel restarted and all outputs cleared
- [ ] All cells run successfully from top to bottom
- [ ] All `Q:` cells answered in Markdown
- [ ] Changes committed and pushed to GitHub

---

## AI Policy
You may use AI to *ask questions* if you are stuck or need clarification. Do not use AI code-completion or copy/paste code from AI. The purpose of this assignment is for you to gain fluency with these tools by writing code yourself.

---

## Evaluation Criteria

### Code Functionality

**Exemplary**: All code executes flawlessly from top to bottom. All required tasks are completed correctly, including data cleaning, visualizations, summary statistics, and the log transformation. Variable names are clear and the notebook is easy to follow.

**Proficient**: Code executes with only minor issues. All required tasks are attempted and most are completed correctly. Any errors are minor and do not indicate fundamental misunderstandings.

**Developing**: Code has some execution errors or several tasks are incomplete. Core functionality is present but needs refinement. Some required visualizations or statistics are missing or incorrect.

**Beginning**: Code does not run or has major execution errors. Multiple required tasks are missing or fundamentally incorrect.

---

### Data Analysis & Interpretation

**Exemplary**: All `Q:` cells are answered with clear, data-supported explanations that go beyond restating numbers. Demonstrates strong ability to connect statistical patterns to real-world context. The reasoning in Part 3 in particular shows genuine engagement with why the two vehicles differ, not just that they differ.

**Proficient**: Most questions are answered correctly and with adequate reasoning. Some answers may stay closer to surface-level description, but the overall understanding is evident and grounded in the data.

**Developing**: Some questions are answered incorrectly or incompletely. Answers tend to restate what the plots show without offering interpretation or context. Some `Q:` cells may be left blank or given one-line responses.

**Beginning**: Many `Q:` cells are unanswered or show little evidence of analytical thinking. Responses do not engage with the data or the context in a meaningful way.

---

### Finished Product

**Exemplary**: Code is clean, well-organized, and uses pandas and matplotlib/seaborn appropriately. All plots have informative titles and axis labels. Markdown cells provide clear context and commentary. The notebook reads as a coherent piece of analysis, not just a list of code blocks.

**Proficient**: Code is generally clean and readable. Plots are labeled and organized. Minor inconsistencies in style or presentation may exist but do not impede understanding.

**Developing**: Code works but has readability issues or the notebook feels disorganized. Some plots may be missing labels. Markdown commentary is sparse.

**Beginning**: Code is difficult to read, plots are unlabeled, or the notebook lacks meaningful organization.

---

### Reflection

In the reflection section, I am looking for thoughtful engagement with the learning process: what you found challenging, what surprised you, and what questions remain open for you.
