# 50 States, 50 Jobs: U.S. Pay Comparison by Sex

An ethical analysis of the pay differences between men and women across the 50 U.S states and the District of Columbia (DC), using U.S Census Bureau data (2021 to 2024).

## Live dashboard: [50 States, 50 Jobs: U.S. Pay Comparison by Sex](https://us-pay-comparison-f10666d4b9bc.herokuapp.com/)

**What the dashboard can / cannot show:** While the dashboard and data can show how average pay differs between men and women across states and jobs, it can not show why. It also can not show whether any state or individual employer is meeting equal pay law as set out by Congress, enforced by [U.S. Equal Employment Opportunity Commission (EEOC)](https://www.eeoc.gov/statutes/equal-pay-act-1963).

## Data

- **Source:** U.S. Census Bureau, American Community Survey (ACS) 1 year Public Use Microdata Sample (PUMS), downloaded from [https://data.census.gov](https://data.census.gov/) using the [Microdata Access Tool (MDAT)](https://data.census.gov/mdat).
- **Use and citation** As a work of the U.S.Government, Census Bureau data is not protected by U.S. copyright [17 U.S.C. § 105](https://uscode.house.gov/us/usc/t17/s105/). It is cited in line with the [Census Bureau citation policy](https://census.gov/about/policies/citation.html). The Census Bureau is the source of the original data, though all calculations, opinions and conclusions are my own. This project is not affiliated or endorsed by the U.S Census Bureau. This project has been produced as part of a [Code Institute](https://codeinstitute.net/) assessment.

## Context

Pay differences for men and women are widely documented across the world, and America is no different. This project is to investigate how those differences vary across the 50 states of America and the District of Columbia, across common jobs, between 2021 and 2024.

## Who it is for

A national careers advice and jobs service is deciding whether to invest time and money into specific states to encorage men or women into certain job roles. The same tool can be used by careers advisers in each of the individual states to see if pay differs between men and women, compared to other states over time.

## Key ethical questions

These questions we will explore through this project and look to answer them at the end, allowing the findings from the data itself answer them:

- (A) Is it fair that there is so much being said about gender pay differences and does the data truely show that is it still the case?
- (B) Is it fair to steer careers advice by using pay differences?
- (C) How can pay be made more transparent to expose any disparities without violating anyone's privacy or 'naming and shaming' employers?
- (D) Does the data defining [sex](https://www.census.gov/glossary/?term=Sex) as male or female only, not [gender](https://www.census.gov/glossary/?term=Gender) identity limit what it can be fairly used for?

## Key questions and hypothesis

1. Does average pay for men and women differ in each state - if so by how much?
2. Which states and which jobs have the biggest and smallest pay differences?
3. Which jobs pay the most, and are they the same for men and women?
4. Do men and women work in the highest paying jobs in similar numbers?
5. How has the pay difference changed from 2021 to 2024 and can average pay be predicted from sex, state, job and year?

**Hypothesis**

- ***H0:*** This is no statistically significant difference between men's and women's average pay in the same job and state.
- ***H1:*** This is a statistically significan difference between men's and women's average pay in the same job and state.

## Project plan

1. Setup - Repo from template and file structure, venv, Heroku setup.
2. Data - Download data and add to project data file.
3. Plan project - README first draft and define ethical and key questions.
4. ETL notebook - inspect, clean and combine (output 1 clean dataset).
5. EDA notebook - explore data, answer questions.
6. Statistics and modelling notebook - to investigate hypothesis and prediction.
7. app.py - Streamlit dashboard.
8. Update README - Answer ethical and key questions and limitations.
9. Update README - Ensure README is complete and carry out project fixes.
10. Fixes and project submit.

**Maintenance, update and evaluation**

- When the U.S. Census Bureau releases a new year of data, it could be downloaded with the same filters. Then we can re-run the notebooks, to allow for further analysis and updated conclusions.
- Re-deploy the Heroku dashboard after any update and ensure that the live app still works.
- Review the answers to the key questions, and the hypothesis and compare them against the current results. We should also review and update limitations.

## Project structure

```
us-pay-comparison/
├── data/
│ ├── raw                 8 MDAT exports from United States Census Bureau
│ └── clean               Cleaned data from 01_ETL: `pay_cleaned.csv`
├── jupyter_notebooks/    ETL, EDA, statistics and modelling
│ ├── 01_etl.ipynb        Extract, Transform & Load data
│ ├── 02_eda.ipynb        Exploratory Data Analysis
├── app.py                Streamlit dashboard
└── requirements.txt      Python packages required to run this project
```

## Tools and technologies used in this project

- **Tools:**
- **AI use:**

**Charts:** I discussed ways to speed up the project with Claude to meet the project deadline. AI Claude suggested building the charts once in Plotly, so the code could be reused in both the notebook and the dashboard. However, interactive Plotly charts do not show in notebooks on GitHub. First, I considered saving the images to the README, but decided against as it would look messy and mean going between the notebook and README for each chart. The next option was to make the charts static in the notebook `02_eda.ipynb` and interactive in the dashboard. Claude suggested using the `kaleido` package to do this. A test chart was added to test (which rendered), this was then removed to continue with the notebook.


## Answers to key questions


## Limitations
- **Catch-all job groups:** in `01_etl.ipynb` We find that some job titles such as 'Other Managers' group multiple jobs together. This means that a pay difference between men and women within them may come from men and women in different jobs within that group, not from differing pay for the same job. 
   - We kept these rows, though they have been flagged using a 'catch_all' column.

- **45.3% of rows have under 1,000 weighted workers** Due to PUMS data being only a sample of roughly 1% information of the United States population. A row with under 1,000 weighted workers is based on a small number of survey responses, so its average wage is less reliable. The most affected state is Wyoming (82.3%), and the least affected is California (6.3%).
   - We kept these rows and have flagged them using a 'low_count' column.

- **Analyse full-time, full-year workers** With everyone included, women's average pay in 2024 is 71.8% of men's across all 50 jobs together. Part of that difference is from hours and weeks worked, a bigger share of women work part-time (26.8% of women and 17.0% of men) and part-year (21.0% of women and 18.0% of men). The reason we will do this is for fairness - even though the number of overall workers that we are not including is a relatively high percentage, a fair comparison is more important than including every worker.

- **All 50 jobs together** Only the 50 most common jobs (out of 529) are included. State and national averages add all 50 jobs together, so they reflect the different jobs that men and women do in each state, it does not tell us why pay differs or unequal pay for the same job.

- **Biggest and smallest state differences** PUMS data only covers around 1% of people, as we learnt from `01_etl.ipynb`, so when two states are very close (such as Hawaii and D.C. - `02_eda.ipynb`), we can not be certain which has the smaller difference, so our results are simply a guide.



## Challenges and how I overcame them

## Project reflection

## Credits and research used for this project

([Bureau of Labor Statistics - Consumer Price Index Database](https://www.bls.gov/cpi/data.htm)) - U.S. city average, All items - CUUR0000SA0 - Date: 28/12/2026. Consumer Price Index - CPI annual figures and screenshot, used in `01_etl.ipynb`


[U.S. Census Bureau: AMERICAN COMMUNITY SURVEY 2024 1-YEAR - PUMS User Guide and Overview](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/2024ACS_PUMS_User_Guide.pdf) - Used for research and to check PUMS data being only a sample of roughly 1% information of the United States population. Used for low worker count flag in `01_etl.ipynb`.


[U.S. Census Bureau](https://www.census.gov/library/reference/code-lists/ansi/ansi-codes-for-states.html#accordion-455dd4b1cd-item-2c5946f1b7). - Used to reference state codes required for heatmap in `02_eda.ipynb` and dashboard.

<br>
<br>
<br>
<br>
<br>

---

---

---

## How to use this repo

1. Use this template to create your GitHub project repo. Click the **Use this template** button, then click **Create a new repository**.
2. Copy the URL of your repository to your clipboard.
3. In VS Code, select **File** -> **Open Folder**.
4. Select your `vscode-projects` folder, then click the **Select Folder** button on Windows, or the **Open** button on Mac.
5. From the top menu in VS Code, select **Terminal** > **New Terminal** to open a new terminal.
6. In the terminal, type `git clone` followed by the URL of your GitHub repository. Then hit **Enter**. This command will download all the files in your GitHub repository into your vscode-projects folder.
7. In VS Code, select **File** > **Open Folder** again.
8. This time, navigate to and select the folder for the project you just downloaded. Then, click **Select Folder**.
9. A virtual environment is necessary when working with Python projects to ensure each project's dependencies are kept separate. You need to create your virtual environment, also called a venv, and then activate it whenever you return to your workspace.
   Click the gear icon in the lower left-hand corner of the screen to open the Manage menu and select **Command Palette** to open the VS Code command palette.
10. In the command palette, type: *create environment* and select **Python: Create Environment…**
11. Choose **Venv** from the dropdown list.
12. Choose the Python version you installed earlier. Currently, we recommend Python 3.12.8
13. **DO NOT** click the box next to `requirements.txt`; you need to complete additional steps before installing your dependencies. Click **OK**.
14. You will see a `.venv` folder appear in the file explorer pane, indicating that the virtual environment has been created.
15. **Important**: Note that the `.venv` folder is in the `.gitignore` file so that Git won't track it.
16. Return to the terminal by clicking on the TERMINAL tab, or click on the **Terminal** menu and choose **New Terminal** if no terminal is currently open.
17. In the terminal, use the command below to install your dependencies. This may take several minutes.

```console
 pip3 install -r requirements.txt
```

1. Open the `jupyter_notebooks` directory, and click on the notebook you want to open.
2. Click the **Kernel** button, then choose **Python Environments**.

Note that the kernel says `Python 3.12.8` as it inherits from the venv, so it will be Python-3.12.8 if that is what is installed on your PC. To confirm this, you can use the command below in a notebook code cell.

```console
! python --version
```

## Deployment Reminders

* The `.python-version`, `.slugignore`, `Procfile` and `setup.sh` files are necessary only if you are deploying a Streamlit app to Heroku as part of your submission for units 2 and 3.
* Set the `.python-version` Python version to a [Heroku-22](https://devcenter.heroku.com/articles/python-support#supported-runtimes) stack, currently supported version that most closely matches what you used in this project.
* The project can be deployed to Heroku using the following steps.

1. Log in to Heroku and create an App
2. At the **Deploy** tab, select **GitHub** as the deployment method.
3. Select your repository name and click **Search**. Once it is found, click **Connect**.
4. Select the branch you want to deploy, then click **Deploy Branch**.
5. The deployment process should happen smoothly if all deployment files are fully functional. Click the button **Open App** at the top of the page to access your App.
6. If the slug size is too large, then add large files not required for the app to the `.slugignore` file.
