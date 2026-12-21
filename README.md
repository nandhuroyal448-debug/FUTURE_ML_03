# Resume Screening and Candidate Ranking System

## Project Overview
This project develops a simple Resume Screening and Candidate Ranking System using Python and Natural Language Processing (NLP).

The system analyzes resumes, extracts relevant skills, compares candidate profiles with a job description, ranks candidates, and identifies missing skills.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF
- Cosine Similarity
- Google Colab

## Dataset
This project uses 10 simulated candidate resumes created for demonstration purposes.

The job role selected is **AI/ML Intern**.

## Project Workflow
1. Create a simulated resume dataset.
2. Clean and preprocess resume text.
3. Extract relevant skills from resumes.
4. Define the AI/ML Intern job description.
5. Identify required job skills.
6. Calculate skill matching scores.
7. Calculate resume similarity using TF-IDF and Cosine Similarity.
8. Combine scores to calculate the final score.
9. Rank candidates.
10. Identify missing skills for each candidate.
11. Visualize candidate rankings.

## Scoring Method

The final score is calculated using:

**Final Score = (Skill Matching Score × 70%) + (Similarity Score × 30%)**

The system gives more importance to required skills than overall text similarity.

## Candidate Ranking Results

| Rank | Candidate | Final Score |
|---|---|---:|
| 1 | Candidate 1 | 66.08 |
| 2 | Candidate 10 | 57.97 |
| 3 | Candidate 3 | 43.77 |
| 4 | Candidate 5 | 41.72 |
| 5 | Candidate 6 | 30.88 |

## Key Features
- Resume text preprocessing
- Automatic keyword-based skill extraction
- Resume-to-job description similarity
- Candidate ranking
- Missing skill identification
- Candidate ranking visualization

## Limitations
- The project uses simulated resumes rather than real candidate resumes.
- Skill extraction depends on predefined keywords and aliases.
- TF-IDF similarity is a text similarity measure, not a hiring probability.
- The scoring weights are selected for this demonstration and are not a validated recruitment standard.
- Human review is necessary before making recruitment decisions.

## Project Files
- `Resume_Screening_System.ipynb` – Complete Python implementation.
- `candidate_screening_results.csv` – Candidate ranking and skill-gap results.

## Conclusion
This project demonstrates how Python and NLP techniques can help automate basic resume screening, compare candidate skills with job requirements, rank profiles, and identify skill gaps.

The system is a beginner-level decision-support prototype for recruitment screening.
