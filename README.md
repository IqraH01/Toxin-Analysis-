
<h1 align="center">Toxin Analysis in River Systems</h1>
<h3 align="center">Exploring lead, mercury and arsenic levels across national river systems</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logoColor=white" alt="Seaborn"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

<h2>Overview</h2>

<p>
An exploratory data analysis (EDA) of the National River Toxin dataset, looking at how levels of lead, mercury and arsenic vary between river systems and over time, and how the measured variables relate to each other.
</p>

<h2>Questions Explored</h2>

<ul>
  <li>Which river systems have the highest average lead levels?</li>
  <li>How have lead levels changed over time in each river system?</li>
  <li>Which variables are correlated with each other?</li>
</ul>

<h2>Methods</h2>

<ul>
  <li><strong>Data cleaning:</strong> Filled missing values in numeric columns with the column mean and converted dates to datetime format.</li>
  <li><strong>Aggregation:</strong> Calculated average toxin levels and ranked river systems by average lead.</li>
  <li><strong>Correlation:</strong> Built a correlation matrix across all numeric variables.</li>
  <li><strong>Visualisation:</strong> Created a bar chart, line graph and correlation heatmap.</li>
</ul>

<h2>Key Insights</h2>

<table>
  <thead>
    <tr>
      <th>Finding</th>
      <th>Detail</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Most polluted river</strong></td>
      <td>Yangtze has the highest average lead level.</td>
    </tr>
    <tr>
      <td><strong>Trend over time</strong></td>
      <td>There is no clear long-term rise or fall in lead levels.</td>
    </tr>
    <tr>
      <td><strong>Correlations</strong></td>
      <td>Arsenic and mercury show a fairly strong positive correlation (0.69), meaning they tend to rise and fall together.</td>
    </tr>
  </tbody>
</table>

<h2>Analysis Approach</h2>

<p>
A complete step-by-step breakdown of the analytical methodology used in this project is available here:
</p>

<p>
<strong>→ <a href="https://github.com/IqraH01/Toxin-Analysis-/blob/main/Analysis_Approach.md">Analysis Approach</a></strong>
</p>

<p>This document covers:</p>

<ul>
  <li>Data loading and cleaning process</li>
  <li>Missing value handling strategy</li>
  <li>Descriptive statistics and ranking of polluted river systems</li>
  <li>Time-series visualization approach</li>
  <li>Hypothesis testing (t-test) methodology and results</li>
  <li>Linear regression analysis between pH and Lead</li>
  <li>Key takeaways and interpretation of findings</li>
</ul>

<h2>Dataset Information</h2>

<p><strong>File:</strong> <code>National_River_Toxin_Dataset_1.csv</code></p>

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Date</td>
      <td>Sampling date (2018-01-01 onwards)</td>
    </tr>
    <tr>
      <td>River_System</td>
      <td>Name of the river system</td>
    </tr>
    <tr>
      <td>pH_Level</td>
      <td>Acidity / alkalinity of the water</td>
    </tr>
    <tr>
      <td>Temperature</td>
      <td>Water temperature</td>
    </tr>
    <tr>
      <td>Lead</td>
      <td>Lead concentration</td>
    </tr>
    <tr>
      <td>Mercury</td>
      <td>Mercury concentration</td>
    </tr>
    <tr>
      <td>Arsenic</td>
      <td>Arsenic concentration</td>
    </tr>
    <tr>
      <td>Nitrates</td>
      <td>Nitrate levels</td>
    </tr>
    <tr>
      <td>Phosphates</td>
      <td>Phosphate levels</td>
    </tr>
    <tr>
      <td>Dissolved_Oxygen</td>
      <td>Dissolved oxygen concentration</td>
    </tr>
  </tbody>
</table>

<p>
The dataset contains measurements from multiple major river systems over several years, allowing both cross-sectional and temporal analysis.
</p>

<h2>Key Findings from the Analysis</h2>

<h3>Overall Toxin Levels</h3>

<ul>
  <li><strong>Arsenic</strong> (~3.598) and <strong>Lead</strong> (~3.011) show the highest overall average concentrations.</li>
  <li><strong>Mercury</strong> (~0.596) is significantly lower on average than the other heavy metals.</li>
</ul>

<h3>Most Polluted River Systems (by Lead)</h3>

<ul>
  <li><strong>Yangtze</strong> recorded the highest average lead level (~4.011).</li>
  <li><strong>Mississippi</strong> followed closely (~3.478).</li>
  <li><strong>Amazon</strong> showed one of the lower average lead concentrations among the top entries (~2.031).</li>
</ul>

<h3>Statistical Insights</h3>

<ul>
  <li>
    An independent two-sample t-test between the <strong>Amazon</strong> and <strong>Nile</strong> river systems for Lead levels produced a T-statistic of approximately <strong>-20.24</strong> and a near-zero p-value, confirming a statistically significant difference in pollutant burden between the two basins.
  </li>
  <li>
    Linear regression between <strong>pH_Level</strong> and <strong>Lead</strong> indicated a positive relationship (coefficient ≈ 0.803), suggesting that higher (more basic) pH values tend to be associated with higher lead concentrations in this dataset.
  </li>
</ul>

<h3>Implications</h3>

<p>
The results highlight the importance of continuous monitoring of heavy metal accumulation and nutrient pollution in major global waterways. Differences in toxin profiles across river systems indicate that environmental policies and remediation efforts should be tailored to local industrial, agricultural, and geographical conditions rather than applying one-size-fits-all strategies.
</p>

<h2>Repository Contents</h2>

<ul>
  <li><code>Toxin Analysis in River Systems.ipynb</code>: The full analysis notebook, including Python code, outputs and visualisations.</li>
  <li><code>data/National_River_Toxin_Dataset_1.csv</code>: The dataset used for the analysis.</li>
  <li><code>Analysis_Approach.md</code>: A step-by-step breakdown of the analysis, including data cleaning, calculations, visualisations, statistical testing and key findings.</li>
  <li><code>Toxin Analysis in River Systems Breakdown.docx</code>: A Word document explaining the code used in the project, with a breakdown of the main sections and what each part does.</li>
</ul>

<h2>Connect With Me</h2>

<p align="center">
  <a href="https://www.linkedin.com/in/iqra-hussain-aa8029252/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-007ACC?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>
