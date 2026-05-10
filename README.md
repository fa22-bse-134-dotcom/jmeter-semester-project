# \# JMeter Semester Project

# 

# \*\*Course:\*\* CSE482 — Software Testing

# \*\*Semester:\*\* Spring 2026

# \*\*Student:\*\* \Aima Saif — \FA22-BSE-134
# \*\*Instructor:\*\* Ms. Yella Mehroze

# 

# \## Overview

# 

# This repository contains a JMeter performance test plan and an automated CI/CD

# pipeline that runs the test on every push to the `main` branch.

# 

# The test plan exercises a public REST endpoint

# (`https://jsonplaceholder.typicode.com/posts`) under load:

# \- 20 virtual users

# \- 5 loops per user

# \- 100 total samples

# 

# \## How to Run Locally

# 

# Prerequisites: Java 11+ and JMeter 5.6+.

# 

# ```bash

# jmeter -n \\

# &#x20; -t tests/load\_test.jmx \\

# &#x20; -l results/results.jtl \\

# &#x20; -e -o reports/

# ```

# 

# Open `reports/index.html` in a browser to view the dashboard.

# 

# \## How to View CI Results

# 

# 1\. Go to the \*\*Actions\*\* tab of this repository.

# 2\. Click the most recent successful run.

# 3\. Scroll to the \*\*Artifacts\*\* section at the bottom.

# 4\. Download `jmeter-report` and open `index.html` locally.

# 

# \## Performance SLA Targets

# 

# | Metric            | Target       |

# |-------------------|--------------|

# | Avg Response Time | < 2000 ms    |

# | 90th Percentile   | < 3000 ms    |

# | Error Rate        | < 1%         |

# | Throughput        | ≥ 5 req/sec  |

# 

# \## Files

# 

# \- `tests/load\_test.jmx` — JMeter test plan

# \- `.github/workflows/jmeter.yml` — GitHub Actions CI/CD workflow

