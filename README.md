# Stack Overflow Developer Survey 2025 Analysis

## Motivation
This project analyzes the 2025 Stack Overflow Developer Survey to understand what factors drive developer salaries. As AI tools become increasingly common in software development, I wanted to explore whether AI adoption actually translates to higher pay — and what the data says about the skills and characteristics that matter most for earning potential.

## Libraries Used
- **pandas** — data loading and manipulation
- **numpy** — numerical operations
- **scikit-learn** — machine learning (Random Forest classifier, encoding, evaluation)
- **matplotlib** — data visualization
- **seaborn** — styled visualizations

## Files in this Repository
| File | Description |
|------|-------------|
| `stackoverflow_analysis.ipynb` | Main Jupyter notebook containing all analysis, visualizations, and modeling |
| `README.md` | Project overview and summary of findings |

> Note: The dataset (`survey_results_public.csv`) is not included due to file size. Download it from [survey.stackoverflow.co](https://survey.stackoverflow.co).

## Business Questions
1. What is the salary distribution among developers, and how skewed is it?
2. Do developers who use AI tools daily earn more than those who don't?
3. Which programming languages are associated with the highest median salaries?
4. Can we predict whether a developer earns above the median salary based on experience, education, and AI usage?
5. What would the model predict for a new mid-level developer who uses AI tools daily?

## Summary of Results
- Developer salaries are heavily right-skewed: median salary was **$75,320** vs a mean of **$101,762**, driven by a small number of very high earners.
- Contrary to expectations, **daily AI tool users earned the lowest median salary ($71,510)**, while developers who don't plan to use AI earned the most ($80,254) — suggesting AI tools are currently more prevalent among earlier-career developers.
- **Ruby, Elixir, and Perl** topped the language salary rankings, while Go and Rust also ranked highly among widely-used languages.
- A Random Forest classifier predicted above vs below median salary with **66% accuracy**, with work experience as the strongest predictor followed by organization size and education level.

## Acknowledgements
- Dataset: [Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/)
- Inspired by Josh Bernhard's blog post: [How Do YOU Become A Developer?](https://medium.com/@josh_2774/how-do-you-become-a-developer-5ef1c1c68711)
