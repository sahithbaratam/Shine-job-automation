# Shine.com Job Application Automation

A Python-based Selenium automation script that automates the process of logging into Shine.com, searching for jobs, and applying to job postings.

## Features

- Automated login to Shine.com
- Job search with customizable parameters (job title, location, experience)
- Automatic job application submission
- Screenshot capture at key steps for verification
- Robust wait conditions to handle dynamic page loading

## Prerequisites

Before running this script, ensure you have the following installed:

- Python 3.7 or higher
- Google Chrome browser

## Installation

1. Clone this repository or download the script

2. Install required Python packages:

```bash
pip install selenium webdriver-manager
```

## Project Structure

```
project/
│
├── automation.py          # Main automation script
└── screenshots/           # Directory for captured screenshots
    ├── 1_login_success.png
    ├── 2_search_filled.png
    ├── 3_job_detail.png
    └── 4_applied_successfully.png
```

## Configuration

Before running the script, update the following credentials in `automation.py`:

```python
email_field.send_keys("your_email@example.com")
password_field.send_keys("your_password")
```

You can also customize the job search parameters:

```python
job_input.send_keys("Software Tester")    # Change job title
location_input.send_keys("Bangalore")      # Change location
# Experience level is set to 2 years
```

## Usage

1. Create a `screenshots` directory in your project folder:

```bash
mkdir screenshots
```

2. Run the automation script:

```bash
python automation.py
```

## Script Workflow

The automation performs the following steps:

1. **Navigate to Shine.com** - Opens the homepage
2. **Login** - Clicks login button and enters credentials
3. **Search Setup** - Clicks search container to activate search form
4. **Enter Search Criteria**:
   - Job Title: Software Tester
   - Location: Bangalore
   - Experience: 2 years
5. **Submit Search** - Executes the job search
6. **Select Job** - Clicks on the second job listing
7. **View Details** - Displays job title and company name
8. **Apply** - Clicks the apply button for the job
9. **Capture Screenshots** - Takes screenshots at each major step

## Screenshots

The script automatically saves screenshots at important stages:

- `1_login_success.png` - After successful login
- `2_search_filled.png` - After filling search criteria
- `3_job_detail.png` - Job details page
- `4_applied_successfully.png` - After successful application

## Dependencies

- **selenium** - Web automation framework
- **webdriver-manager** - Automatic ChromeDriver management

