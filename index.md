
# Luo Yawen — Data Science Portfolio

## About Me

I am a postgraduate student at the University of Macau, specializing in Data Science and Computational Linguistics.

My interests include data analysis, statistical interpretation, data visualization, and data storytelling.

## Technical Skills

- Python, pandas and NumPy
- Data cleaning and exploratory data analysis
- Jupyter Notebook
- Statistical analysis and interpretation
- Matplotlib and data visualization
- GitHub and project documentation
- Data storytelling

---

## Featured Semester Project

### Racial Disparities in Sheltered vs. Unsheltered Status across California Continuums of Care

**Course:** CISC7204 Data Science and Data Visualization

**Team:** Class L — Team 03

**Project Status:** Completed

### Research Question

How do sheltered and unsheltered rates differ across racial groups, and how are these differences associated with local shelter bed availability?

### Dataset and Approach

Our team used public Point-in-Time (PIT) and Housing Inventory Count (HIC) data from the U.S. Department of Housing and Urban Development (HUD).

We focused on California in 2024 and performed data collection, data cleaning, exploratory data analysis, statistical modelling, and data visualization.

Seven Continuums of Care reporting sheltered counts only were excluded from the primary analysis. The final analytical sample covered 37 Continuums of Care and 163,099 people.

### Visualization 1 — Racial Disparities

![Unsheltered rates by race](images/race_rates.png)

**Key Finding:** Native American people had an unsheltered rate of approximately 79.1%, while Black people had a rate of approximately 58.4%.

The difference was approximately 20.7 percentage points.

The chart uses a common percentage scale and clearly labelled group sizes to support meaningful comparisons.

### Visualization 2 — Shelter Bed Availability

![Shelter beds and unsheltered rates](images/coc_scatter.png)

**Key Finding:** Shelter bed availability showed a strong negative association with unsheltered rates, with a Spearman correlation coefficient of -0.917.

Communities with more shelter beds per 100 unhoused people generally had lower unsheltered rates.

However, this association does not establish causation.

### Visualization 3 — Statistical Model Results

![Adjusted odds ratios](images/forest_plot.png)

**Key Finding:** The statistical model examined racial differences after controlling for local shelter bed availability.

The estimated sheltered odds ratio for Native American people compared with White people was 0.713, with a 95% confidence interval of 0.593–0.858.

This suggests approximately 29% lower estimated sheltered odds at a common level of shelter bed availability.

The forest plot communicates both statistical estimates and their uncertainty.

### Visualization 4 — Differences across Bed Supply Levels

![Differences across bed supply levels](images/moderation.png)

**Key Finding:** Racial disparities remained visible across low, medium, and high levels of shelter bed availability among the groups displayed.

Native American people consistently had the highest unsheltered rate among these groups.

However, the statistical interaction tests were not significant, so the figure should be interpreted as a descriptive comparison.

### Effective Visualization Design

Our visualizations follow Alberto Cairo's principles of effective visual design:

- **Truthful:** Data sources, sample sizes, units, and uncertainty are clearly communicated.
- **Functional:** Appropriate chart types are selected to answer specific research questions.
- **Beautiful:** Consistent colours, clear layouts, and readable labels improve visual communication.
- **Insightful:** The visualizations reveal racial disparities, resource-related associations, and statistical uncertainty.

### My Individual Contributions

My role in the team was Quality Reviewer.

My individual responsibilities included:

- Meeting documentation
- Video editing
- Reviewing the accuracy of numerical results
- Delivering the project presentation

These responsibilities helped me develop my skills in teamwork, statistical interpretation, quality review, and data storytelling.

### Limitations

This study uses aggregated observational data from a single count night.

Seven CoCs reporting sheltered counts only were excluded from the primary analysis, which may affect the generalizability of the findings.

The dataset does not provide individual shelter application, refusal, or waiting-time records.

Therefore, the results describe sheltered and unsheltered status rather than directly measuring individual access to shelters.

The observed statistical associations cannot establish causal relationships.

### Project Repository

[View the project code, notebook, data and documentation on GitHub](https://github.com/LuoYawen-UM/CISC7204-Semester-Project)

---

## Learning and Future Improvements

Through this project, I developed a better understanding of data science workflows, reproducible analysis, statistical interpretation, and effective visualization.

In the future, I plan to strengthen my programming and statistical modelling skills, develop more interactive visualizations, and improve my project documentation.

I also hope to explore additional research topics and expand my data science portfolio through future academic projects.
