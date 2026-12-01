# DATASCI 350 - Quiz 05

## Scaling, SQL, Docker and Containers

This quiz is worth 6% of the final grade, and covers lectures 21, 22, 23 and 25. It is open-book and open-notes. It is an individual assessment: please do not discuss the questions with your colleagues during class. You have 75 minutes.

You may use AI tools on the same terms as the rest of the course: they are allowed, and you must be able to explain every command and every line you submit. The instructor may ask any student to walk through part of their work, during the quiz or right after it. An answer you cannot explain earns no marks.

### Rules

- Write every answer in `quiz-05.ipynb`, in the empty cell below each question.
- Run all the cells from the top before you submit.
- Install uv before the quiz. The first question asks you to create a project with it.
- The Docker questions are answered as text. You do not need Docker installed, and you do not need to build any image.
- **Screenshots are not accepted.** Answers go in as code that runs, or as text you typed.

### Files

The `data/` folder holds everything the questions need. The script in `script-data-generation/` recreates it if you ever need to.

- `data.csv`: country, year, GDP per capita and population, four countries
- `Brazil.parquet`, `India.parquet`, `UK.parquet`, `USA.parquet`: the same data, one file per country

### Questions overview

| Question | Topic |
|---|---|
| 1 | Setting up the environment with uv |
| 2 | A parallel map with joblib |
| 3 | Measuring parallel speedup |
| 4 | A Dask array with custom chunks |
| 5 | Choosing a chunk size |
| 6 | Reading Parquet with column selection |
| 7 | DuckDB over a pandas DataFrame |
| 8 | DuckDB straight over the Parquet files |
| 9 | Sharing the environment |
| 10 | Fixing a broken Dockerfile |
| 11 | The empty output folder |
| Bonus | Layer caching |

### Submission

Upload `quiz-05.ipynb` to Canvas, in the "Assignments" tab under Quiz 05.

Best of luck!
