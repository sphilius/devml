# CLAUDE.md - DevML Project Documentation

## Repository Overview

**DevML** is a developer productivity analytics platform that combines machine learning, statistics, and utilities to analyze developer, company, and project productivity. This project is part of the workplace analytics field and is sponsored by Pragmatic AI Labs.

**Version:** 0.5.1
**License:** MIT
**Primary Language:** Python 3.6+
**Author:** Noah Gift

## Purpose and Problem Statement

DevML addresses the challenge of understanding and measuring developer productivity through quantitative analysis of git repositories. It provides:

- **Workplace Analytics**: Quantifiable metrics about developer activity and code quality
- **Predictive Insights**: Uses code churn analysis to predict potential defects (based on Microsoft Research findings)
- **Organizational Intelligence**: Aggregate statistics across entire GitHub organizations
- **Data-Driven Decisions**: Pandas-based analysis enabling data science workflows

### Real-World Applications

The project has been featured in:
- Harvard Business Review article on People and Workplace Analytics
- IBM Developerworks (Parts 1 & 2)
- Chapter 8 of "Pragmatic AI: An Introduction to Cloud-Based Machine Learning"

## Architecture and Key Components

### Core Modules (999 total lines of Python)

1. **mkdata.py** (202 lines)
   - Converts git logs to pandas DataFrames
   - Supports GitHub and IBM Engineering Workflow Manager (EWM/RTC)
   - Handles organization-wide repository aggregation
   - Git log parsing and CSV export

2. **stats.py** (131 lines)
   - Author commit counting and ranking
   - Active days calculation
   - Activity ratio metrics (probability of working on a given day)
   - Percentile and descriptive statistics

3. **post_processing.py** (168 lines)
   - Code churn analysis (file modification frequency)
   - Relative churn calculation (churn/lines of code ratio)
   - File deletion tracking
   - Author-specific churn metrics

4. **fetch_repo.py** (85 lines)
   - GitHub organization repository cloning
   - PyGithub API integration
   - Batch repository operations

5. **org_stats.py**
   - Organization-level reporting
   - JSON report generation

6. **ts.py**
   - Time series analysis
   - Date conversion and indexing

7. **state.py**
   - Configuration management
   - Project metadata handling

8. **util.py**
   - Utility functions

9. **author_stats.py**
   - Author-specific statistics

10. **code_counts.py**
    - Code counting utilities

### Command-Line Interface (dml)

The `dml` CLI tool provides multiple commands:

```bash
# Author statistics
dml gstats author --path <repo-path>

# Activity analysis
dml gstats activity --path <repo-path> --sort active_days

# Churn analysis
dml gstats churn --path <repo-path> --limit 10 --ext .py

# Meta-churn statistics
dml gstats metachurn --path <repo-path> --ext .py --statistic median

# Author churn metadata
dml gstats authorchurnmeta --author "Name" --path <repo-path> --ext .py

# Deletion statistics
dml gstats deleted --path <repo-path>

# GitHub download
dml github download --org <org-name> --token <token>
```

### Python API

```python
from devml import mkdata, stats

# Analyze a repository tree
org_df = mkdata.create_org_df(path="/path/to/repos")
author_counts = stats.author_commit_count(org_df)

# Get activity statistics
activity = stats.author_unique_active_days(org_df)

# Analyze EWM/RTC projects
projectarea_df = mkdata.create_projectarea_df(
    ccmServer="https://server:9443/ccm",
    projectArea="Your Project Area",
    userId="yourId",
    password="yourPassword"
)
```

## What's Been Accomplished

### ✅ Core Functionality
- [x] GitHub organization repository cloning
- [x] Git log parsing and DataFrame conversion
- [x] Author commit statistics
- [x] Active days and activity ratio calculation
- [x] Code churn analysis (absolute and relative)
- [x] File deletion tracking
- [x] Time series support with date indexing
- [x] IBM EWM/RTC integration (added in PR #29)
- [x] CLI tool with multiple subcommands
- [x] Python library API
- [x] PyPI package distribution

### ✅ Data Analysis Capabilities
- Author commit counts with percentile rankings
- Activity duration and ratio metrics
- Churn prediction for defect analysis
- Cross-repository aggregation
- Descriptive statistics (mean, median, std, quantiles)
- Time-based analysis

### ✅ Infrastructure
- [x] CircleCI continuous integration
- [x] Pytest testing framework
- [x] Pylint code quality checks
- [x] Makefile for automation (setup, install, test, lint, all)
- [x] Jupyter notebooks for exploration (7 notebooks)
- [x] Code of Conduct and Contributing guidelines
- [x] Codacy quality monitoring

### ✅ Documentation
- [x] Comprehensive README with examples
- [x] Jupyter notebook demonstrations
- [x] API usage examples
- [x] CLI help documentation
- [x] IBM Developerworks articles

## What's Working Well

### Strong Points

1. **Clean Architecture**: Well-separated concerns with focused modules
2. **Dual Interface**: Both CLI and Python API for different use cases
3. **Pandas Integration**: Leverages powerful data analysis ecosystem
4. **Real Research Foundation**: Based on Microsoft Research paper on code churn and defects
5. **Practical Application**: Successfully used in real-world analytics scenarios
6. **Extensible Design**: Easy to add new statistics and metrics
7. **CI/CD Pipeline**: Automated testing and linting via CircleCI

### Successful Implementations

- **Git Log Parsing**: Robust handling of various encodings (UTF-8, ISO-8859-1)
- **Organization Cloning**: Efficient batch operations for entire GitHub orgs
- **Statistical Analysis**: Percentile calculations, activity ratios, and churn metrics
- **Multi-Platform Support**: GitHub and IBM EWM/RTC
- **Data Export**: CSV and JSON reporting capabilities

## Known Issues and Limitations

### ⚠️ Test Coverage Issues

Current coverage: **42%** (needs improvement)

Low coverage modules:
- `author_stats.py`: 0%
- `fetch_repo.py`: 22%
- `org_stats.py`: 28%
- `post_processing.py`: 30%
- `stats.py`: 22%

### ⚠️ Technical Debt

1. **Python Version**: Requires Python 3.6 (released 2016, now outdated)
   - Should support Python 3.8+ as minimum
   - Type hints could be improved with modern syntax

2. **Dependencies**: Some may be outdated
   - `sensible` library for logging
   - Should audit all dependencies for security updates

3. **Error Handling**: Limited validation and error messages
   - No explicit exception types in many places
   - Could provide better user feedback

4. **Documentation**: While good, could be enhanced
   - No API reference documentation
   - Limited docstring coverage
   - No changelog/release notes

### ⚠️ Functional Limitations

1. **OAuth Typo**: Config uses "oath" instead of "oauth" (minor but confusing)
2. **Git Protocol Dependency**: Notebooks require SSH keys (git@github.com)
3. **Path Assumptions**: Some hardcoded paths in CLI (`/mmi/data/projects/`)
4. **No Async Support**: Cloning multiple repos is synchronous
5. **Limited VCS Support**: Only Git (GitHub/EWM) supported

## What's Next: Roadmap

### High Priority

1. **Improve Test Coverage** (Target: 80%+)
   - Add comprehensive unit tests for all modules
   - Integration tests for git operations
   - Mock GitHub API for testing
   - Add test fixtures for sample repositories

2. **Python Version Update**
   - Support Python 3.8-3.12
   - Remove Python 3.6 constraint
   - Update syntax to use modern features (f-strings, type hints)

3. **Fix OAuth Typo**
   - Rename "oath" to "oauth" throughout
   - Provide migration guide for existing configs

4. **Documentation Enhancement**
   - Generate API documentation with Sphinx
   - Add troubleshooting guide
   - Create video tutorials
   - Document all statistics formulas

### Medium Priority

5. **Performance Optimization**
   - Async/parallel repository cloning
   - Caching for git operations
   - Incremental updates instead of full scans
   - Database backend option for large datasets

6. **Extended Analytics**
   - Machine learning models for defect prediction
   - Team collaboration patterns
   - Code review metrics
   - Pull request analytics
   - Contribution graphs and visualizations

7. **Better Error Handling**
   - Custom exception types
   - Validation for inputs
   - Helpful error messages
   - Recovery strategies for failed operations

8. **Security Improvements**
   - Secure token storage (keyring integration)
   - Input sanitization
   - Dependency security audits
   - HTTPS enforcement

### Low Priority

9. **Additional VCS Support**
   - GitLab integration
   - Bitbucket support
   - Azure DevOps

10. **Web Interface**
    - Dashboard for visualizations
    - Interactive reports
    - REST API

11. **Export Formats**
    - Excel export
    - PowerPoint reports
    - PDF generation

## Development Workflow

### Setup Development Environment

```bash
# Clone repository
git clone <repo-url>
cd devml

# Create virtual environment
python3 -m venv ~/.devml
source ~/.devml/bin/activate

# Install dependencies
make install

# Run all checks (lint + test)
make all
```

### Testing

```bash
# Run tests with coverage
make test

# Expected output format
python -m pytest -vv --cov=devml --cov=dml tests/*.py
```

### Linting

```bash
# Run pylint (warnings and errors only)
make lint

# Direct command
pylint --disable=R,C,W1203 devml dml
```

### Deployment

```bash
# Deploy to PyPI (maintainers only)
make deploy-pypi
```

## Configuration

### Project Structure

```
project/
└── config.json
```

### config.json Format

```json
{
    "project": {
        "org": "pallets",
        "checkout_dir": "/tmp/checkout",
        "oath": "<GitHub Personal Access Token>"
    }
}
```

### GitHub Token Setup

1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate new token with `repo` scope
3. Copy token to config.json

### SSH Key Setup (for notebooks)

1. Generate SSH key: `ssh-keygen -t ed25519 -C "your_email@example.com"`
2. Add to GitHub: Settings → SSH and GPG keys
3. Test: `ssh -T git@github.com`

## Key Metrics and Statistics Explained

### Active Days
- **Definition**: Unique days where at least one commit was made
- **Use Case**: Measure developer engagement and consistency

### Active Ratio
- **Formula**: `active_days / active_duration_days`
- **Example**: 0.28 means 28% probability of working on any given day
- **Use Case**: Compare engagement patterns across developers/projects

### Code Churn
- **Definition**: Number of times a file has been modified
- **Research Basis**: Microsoft Research found correlation with defects
- **Use Case**: Identify high-risk files needing review

### Relative Churn
- **Formula**: `churn_count / line_count`
- **Example**: 0.13 median for Flask project
- **Use Case**: Size-normalized churn for fair comparison
- **Interpretation**: Higher values indicate more instability

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Quick Start:**
1. Create an issue describing the proposed work
2. Fork the repository
3. Create a feature branch
4. Ensure tests and lint pass (`make all`)
5. Submit pull request

## Code of Conduct

This project follows the Contributor Covenant Code of Conduct. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Resources

### Official Links
- **GitHub**: https://github.com/noahgift/devml
- **PyPI**: https://pypi.org/project/devml/
- **Documentation**: See README.md and Jupyter notebooks

### Academic References
- [Microsoft Research: Code Churn and Defects](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/icse05churn.pdf)
- [Harvard Business Review: People Analytics](https://hbr.org/2018/05/how-people-analytics-can-help-you-change-process-culture-and-strategy)
- [IBM Developerworks Part 1](https://www.ibm.com/developerworks/library/ba-github-analytics-1/index.html)
- [IBM Developerworks Part 2](https://www.ibm.com/developerworks/opensource/library/ba-github-analytics-2/index.html)

### Related Projects
- Pragmatic AI Labs: http://paiml.com
- Noah Gift's website: https://noahgift.com/
- Book: "Pragmatic AI: An Introduction to Cloud-Based Machine Learning"

## Support and Contact

- **Issues**: GitHub issue tracker
- **Email**: consulting@noahgift.com
- **Questions**: Create GitHub discussions

---

**Last Updated**: 2025-11-16
**Document Version**: 1.0
**Project Version**: 0.5.1
