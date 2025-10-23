# cover-deck

A basic project access site for testing and managing projects.

## Overview

Cover Deck is a project access portal that provides a centralized location for accessing and testing various projects. Currently supports the CoverList1 project.

## Projects

### CoverList1
A testing environment for the CoverList1 project with interactive features for testing, debugging, and validation.

## Usage

To view the site locally:

1. Open `index.html` in a web browser, or
2. Run a local web server:
   ```bash
   python3 -m http.server 8080
   ```
   Then navigate to `http://localhost:8080`

## Structure

```
cover-deck/
├── index.html              # Main landing page
├── styles.css              # Global styles
├── projects/
│   └── coverlist1/
│       ├── index.html      # CoverList1 project page
│       └── coverlist1.css  # CoverList1-specific styles
└── README.md
```
