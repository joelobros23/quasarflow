# QuasarFlow - HCVPMAJ

[![Build Status](https://github.com/your-org/quasarflow-hcvpmaj/actions/workflows/main.yml/badge.svg)](https://github.com/your-org/quasarflow-hcvpmaj/actions/workflows/main.yml)
[![Code Coverage](https://codecov.io/gh/your-org/quasarflow-hcvpmaj/branch/main/graph/badge.svg)](https://codecov.io/gh/your-org/quasarflow-hcvpmaj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/rails-7.1.3-blue.svg)](https://rubyonrails.org/)

## Table of Contents

*   [About QuasarFlow - HCVPMAJ](#about-quasarflow---hcvpmaj)
    *   [The Vision](#the-vision)
    *   [Why QuasarFlow?](#why-quasarflow)
    *   [Technology Stack](#technology-stack)
*   [Key Features](#key-features)
    *   [Comprehensive Program & Participant Management](#comprehensive-program--participant-management)
    *   [Intuitive Property & Lease Administration](#intuitive-property--lease-administration)
    *   [Robust Financial Operations & Payment Processing](#robust-financial-operations--payment-processing)
    *   [Streamlined Workflow Automation & Compliance](#streamlined-workflow-automation--compliance)
    *   [Powerful Reporting & Advanced Analytics](#powerful-reporting--advanced-analytics)
    *   [Secure Document Management & E-Signature Integration](#secure-document-management--e-signature-integration)
    *   [Integrated Communication Hub](#integrated-communication-hub)
    *   [Scalable Security & Audit Trails](#scalable-security--audit-trails)
*   [Installation](#installation)
    *   [Prerequisites](#prerequisites)
    *   [Getting Started](#getting-started)
    *   [Environment Configuration](#environment-configuration)
    *   [Database Setup](#database-setup)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
    *   [Asset Compilation (Production)](#asset-compilation-production)
*   [Contributing](#contributing)
    *   [Code of Conduct](#code-of-conduct)
    *   [How to Contribute](#how-to-contribute)
    *   [Development Workflow](#development-workflow)
    *   [Coding Style & Standards](#coding-style--standards)
    *   [Testing Guidelines](#testing-guidelines)
    *   [Pull Request Process](#pull-request-process)
*   [License](#license)
*   [Acknowledgements](#acknowledgements)
*   [Contact](#contact)

---

## About QuasarFlow - HCVPMAJ

Welcome to **QuasarFlow - HCVPMAJ**, a revolutionary, cutting-edge Housing Choice Voucher Program Management and Analytics Platform built on the robust Ruby on Rails framework. At its core, QuasarFlow aims to transform the complex, often labyrinthine processes of managing housing assistance programs into a seamless, efficient, and transparent experience for Public Housing Authorities (PHAs), landlords, and program participants alike.

In the realm of housing assistance, efficiency, compliance, and accurate data are paramount. Manual processes, disparate systems, and fragmented information can lead to bottlenecks, errors, and significant delays in delivering critical aid. QuasarFlow addresses these challenges head-on by providing a unified, intelligent platform designed to streamline every aspect of the Housing Choice Voucher Program (HCVP), from initial application to ongoing subsidy management and comprehensive reporting.

### The Vision

Our vision for QuasarFlow is to empower housing authorities with the tools they need to operate with unparalleled agility, precision, and participant focus. We envision a future where HCVP managers can dedicate more time to community outreach and support, rather than being mired in administrative overhead. By leveraging modern web technologies and best-in-class design principles, QuasarFlow is set to become the gold standard for HCVP management, fostering greater collaboration, reducing administrative burdens, and ultimately, improving outcomes for families and individuals in need of stable housing.

### Why QuasarFlow?

*   **Efficiency Redefined:** Automate routine tasks, reduce paperwork, and accelerate program cycles.
*   **Data-Driven Decisions:** Gain actionable insights with real-time analytics and customizable reports.
*   **Enhanced Compliance:** Maintain strict adherence to HUD regulations and local policies with built-in checks and audit trails.
*   **Improved Participant Experience:** Offer transparency, self-service options, and timely communication.
*   **Scalable & Secure:** Built with enterprise-grade security and designed to grow with your program's needs.
*   **User-Centric Design:** An intuitive interface ensures quick adoption and high user satisfaction across all stakeholders.

### Technology Stack

QuasarFlow is meticulously crafted using a modern and proven technology stack, ensuring robustness, maintainability, and scalability:

*   **Backend Framework:** Ruby on Rails (version 7.1.x)
    *   Leverages Rails' convention-over-configuration philosophy for rapid development and maintainability.
    *   Utilizes Action Mailer for email notifications, Active Job for background processing, and Action Cable for real-time features.
*   **Programming Language:** Ruby (version 3.2.x)
    *   Known for its elegant syntax and developer-friendliness.
*   **Database:** PostgreSQL
    *   A powerful, open-source object-relational database system renowned for its reliability, feature robustness, and performance.
*   **Frontend:**
    *   Stimulus.js: A modest JavaScript framework by Basecamp, seamlessly integrated with Rails for dynamic, interactive elements.
    *   Tailwind CSS: A utility-first CSS framework for rapidly building custom designs directly in your HTML.
    *   ERB Templates: Standard Rails templating for dynamic content rendering.
*   **Background Jobs:** Sidekiq
    *   Efficiently handles asynchronous tasks such such as report generation, bulk notifications, and data processing.
*   **Testing Frameworks:** RSpec, Capybara
    *   Ensures code quality and application reliability through comprehensive unit, integration, and system tests.
*   **Asset Management:** Vite (with `vite-ruby`)
    *   Modern and fast frontend build tool, providing an excellent development experience.
*   **Version Control:** Git
    *   For collaborative development and history tracking.

---

## Key Features

QuasarFlow - HCVPMAJ is packed with a comprehensive suite of features designed to cater to every aspect of Housing Choice Voucher Program administration. Each module is carefully engineered to deliver maximum efficiency, transparency, and compliance.

### Comprehensive Program & Participant Management

*   **Applicant & Waitlist Management:**
    *   **Dynamic Application Portal:** Enables online application submissions with secure document uploads and progress tracking for applicants.
    *   **Intelligent Waitlist Prioritization:** Configurable rules engine for automatically ranking applicants based on program preferences, preferences, and federal guidelines, including complex tie-breaking scenarios.
    *   **Automated Communication:** Schedule and send automated notifications (email/SMS) to applicants regarding status changes, document requests, and interview scheduling.
*   **Participant Lifecycle Tracking:**
    *   **Detailed Participant Profiles:** Centralized repository for all participant data, including demographics, income, household composition, historical program involvement, and critical alerts.
    *   **Eligibility & Certification Workflow:** Guided processes for initial eligibility determination, annual recertifications, interim recertifications, and move-in/move-out procedures, ensuring all necessary steps and documents are collected and verified.
    *   **Voucher Issuance & Tracking:** Seamless creation, assignment, and tracking of Housing Choice Vouchers, including portability management and voucher expiration alerts.

### Intuitive Property & Lease Administration

*   **Landlord & Property Database:**
    *   **Comprehensive Property Listings:** Manage an extensive database of rental properties, including unit details, amenities, landlord contact information, and historical inspection records.
    *   **Landlord Portal:** A dedicated portal for landlords to list available units, submit payment requests, view payment histories, and communicate securely with PHA staff.
*   **Lease & Contract Management:**
    *   **Digital Lease Agreements:** Generate, manage, and securely store digital lease agreements, integrating with e-signature solutions for streamlined execution.
    *   **Rent Reasonableness Determination:** Tools to assist in determining rent reasonableness, comparing proposed rents with market rates to ensure fair housing costs.
    *   **Automated Lease Renewals & Adjustments:** Proactive notifications and guided workflows for lease renewals, rent increases, and other contractual adjustments.
*   **Inspection Scheduling & Tracking:**
    *   **Integrated Inspection Module:** Schedule, manage, and track all types of inspections (initial, annual, special, lead-based paint) with integrated mobile forms for inspectors.
    *   **Deficiency Tracking & Resolution:** Log deficiencies, assign resolutions, track remediation progress, and generate follow-up inspection requests.

### Robust Financial Operations & Payment Processing

*   **Housing Assistance Payment (HAP) Processing:**
    *   **Automated HAP Calculation:** Accurately calculates Housing Assistance Payments based on participant income, rent portions, payment standards, and utility allowances.
    *   **Batch Payment Generation:** Facilitates secure, efficient batch processing for direct deposit payments to landlords.
    *   **Payment History & Ledger:** Maintains a detailed, auditable ledger of all HAP payments, utility reimbursements, and other financial transactions.
*   **Utility Allowance Management:**
    *   **Configurable Utility Schedules:** Manage and apply various utility allowance schedules based on unit type, size, and geographic location.
    *   **Automated Calculations:** Automatically factors utility allowances into HAP calculations, ensuring accurate subsidy determination.
*   **Audit-Ready Financial Records:**
    *   **Comprehensive Transaction Logging:** Every financial transaction is logged with timestamps, user details, and associated program data for complete transparency and auditability.
    *   **Reconciliation Tools:** Features to assist in reconciling financial records with bank statements and other accounting systems.

### Streamlined Workflow Automation & Compliance

*   **Customizable Workflow Engine:**
    *   **Task Management:** Assign and track tasks related to applications, certifications, inspections, and payments, ensuring no step is missed.
    *   **Approval Workflows:** Implement multi-stage approval processes for critical decisions (e.g., income adjustments, move-in approvals) with audit trails.
*   **Regulatory Compliance Tools:**
    *   **HUD Reporting (PIC & VMS):** Generate reports compliant with HUD's Public and Indian Housing Information Center (PIC) and Voucher Management System (VMS) requirements.
    *   **Error Checking & Validation:** Built-in data validation and compliance checks to minimize errors and ensure adherence to federal and local regulations.
    *   **Document Versioning & Retention:** Securely store and manage all program documents with version control and automated retention policies.
*   **Automated Notifications & Alerts:**
    *   **Proactive Reminders:** Send automated reminders for upcoming deadlines (recertifications, inspections, lease expirations) to staff, participants, and landlords.
    *   **Critical Event Alerts:** Notify relevant staff of critical events such as potential fraud alerts, program violations, or overdue payments.

### Powerful Reporting & Advanced Analytics

*   **Dynamic Dashboards:**
    *   **Real-time Program Overview:** Interactive dashboards provide a quick glance at key performance indicators (KPIs) such as current caseload, voucher utilization, upcoming deadlines, and financial summaries.
    *   **Customizable Views:** Users can personalize their dashboards to focus on the metrics most relevant to their roles.
*   **Custom Report Builder:**
    *   **Drag-and-Drop Interface:** Easily create custom reports by selecting data fields, applying filters, and grouping information without requiring technical expertise.
    *   **Scheduled Report Generation:** Schedule frequently used reports to run automatically and be delivered via email or stored securely within the platform.
*   **Data Visualization:**
    *   **Interactive Charts & Graphs:** Visualize program data through various charts (bar, line, pie) to identify trends, outliers, and areas for improvement.
    *   **Geospatial Mapping:** Potentially integrate mapping tools to visualize program participant distribution, property locations, and service areas.
*   **Compliance & Audit Reports:**
    *   **Pre-built Compliance Reports:** Access a library of pre-configured reports designed to meet specific federal and local auditing requirements.
    *   **Audit Trail Reports:** Generate detailed reports on all system activities, user actions, and data modifications for complete accountability.

### Secure Document Management & E-Signature Integration

*   **Centralized Document Repository:**
    *   **Secure Storage:** Encrypted and organized storage for all program-related documents (applications, leases, certifications, inspection reports).
    *   **Categorization & Tagging:** Easily categorize, tag, and search for documents, improving retrieval efficiency.
*   **Version Control:**
    *   **Document History:** Track all versions of a document, with the ability to view previous iterations and restore if needed.
    *   **Audit Logs:** Maintain a clear audit trail of who accessed, modified, or downloaded each document.
*   **E-Signature Integration:**
    *   **Streamlined Approvals:** Seamlessly integrate with leading e-signature providers (e.g., DocuSign, Adobe Sign) for secure, legally binding electronic signatures on leases, contracts, and consent forms.
    *   **Reduced Paperwork:** Significantly reduces reliance on physical paperwork, accelerating processes and enhancing environmental sustainability.

### Integrated Communication Hub

*   **In-App Messaging System:**
    *   **Secure & Direct Communication:** Facilitate direct, secure communication between PHA staff, participants, and landlords within the platform.
    *   **Threaded Conversations:** Organize communications into clear threads for easy follow-up and historical reference.
*   **Email & SMS Integration:**
    *   **Mass Notifications:** Send bulk emails or SMS messages to specific groups of participants or landlords for program updates, policy changes, or emergency alerts.
    *   **Automated Reminders:** Configure automated reminders and notifications based on workflow triggers.
*   **Participant & Landlord Portals:**
    *   **Self-Service Access:** Dedicated, secure portals allowing participants and landlords to access their information, submit documents, check status, and communicate with PHA staff, reducing inbound inquiries.
    *   **Transparency:** Provides participants with greater visibility into their application and program status.

### Scalable Security & Audit Trails

*   **Role-Based Access Control (RBAC):**
    *   **Granular Permissions:** Define specific roles (e.g., Administrator, Case Manager, Inspector, Financial Officer) with precise permissions, ensuring users only access the data and functions necessary for their duties.
*   **Data Encryption:**
    *   **In-Transit & At-Rest Encryption:** All sensitive data is encrypted both when stored in the database and when transmitted over the network (TLS/SSL), protecting participant privacy.
*   **Comprehensive Audit Logs:**
    *   **Immutable Records:** Every action performed within the system – from data entry to deletions, logins to report generations – is logged with timestamps, user IDs, and detailed descriptions. This provides an irrefutable audit trail crucial for compliance and accountability.
*   **Regular Security Audits:**
    *   Designed with security best practices in mind, and prepared for external security audits and penetration testing to identify and mitigate vulnerabilities proactively.
*   **HIPAA & Privacy Compliance:**
    *   Built with features and processes to support compliance with relevant privacy regulations, safeguarding sensitive personal and financial information.

---

## Installation

This section provides a detailed guide on how to get QuasarFlow - HCVPMAJ up and running on your local development machine. Please ensure you meet all prerequisites before proceeding.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.x` (We recommend using `rbenv` or `RVM` for managing Ruby versions).
    *   Verify with: `ruby -v`
*   **Bundler:** Ruby's dependency manager.
    *   Install with: `gem install bundler`
    *   Verify with: `bundle -v`
*   **Ruby on Rails:** Version `7.1.x`
    *   Install with: `gem install rails`
    *   Verify with: `rails -v`
*   **PostgreSQL:** Version `14.x` or higher.
    *   Ensure the PostgreSQL server is running and you have a user with sufficient privileges.
    *   Verify with: `psql --version`
*   **Node.js:** Version `18.x` or higher.
    *   Required for JavaScript runtime and asset compilation.
    *   Verify with: `node -v`
*   **Yarn (or npm):** Package manager for JavaScript dependencies. We primarily use Yarn.
    *   Install with: `npm install --global yarn` (if not already installed)
    *   Verify with: `yarn -v`
*   **Git:** For cloning the repository.
    *   Verify with: `git --version`

### Getting Started

1.  **Clone the Repository:**
    First, clone the QuasarFlow repository to your local machine:

    ```bash
    git clone https://github.com/your-org/quasarflow-hcvpmaj.git
    cd quasarflow-hcvpmaj
    ```

2.  **Install Ruby Gems:**
    Install all the required Ruby gems using Bundler:

    ```bash
    bundle install
    ```
    This command will read the `Gemfile` and install all necessary Ruby libraries.

3.  **Install JavaScript Dependencies:**
    Install the JavaScript packages specified in `package.json` using Yarn:

    ```bash
    yarn install
    ```
    This will set up the frontend dependencies for Vite.

### Environment Configuration

QuasarFlow uses environment variables for sensitive data and configuration specific to different environments (development, test, production). We recommend using `dotenv-rails` for local development.

1.  **Create `.env` File:**
    Create a new file named `.env` in the root directory of the project. A `.env.example` file is provided as a template. Copy its contents:

    ```bash
    cp .env.example .env
    ```

2.  **Configure Environment Variables:**
    Edit the `.env` file and fill in the necessary details. Key variables include:

    ```ini
    # Database Configuration
    DATABASE_HOST=localhost
    DATABASE_PORT=5432
    DATABASE_USERNAME=your_pg_username # e.g., postgres
    DATABASE_PASSWORD=your_pg_password # if applicable, otherwise leave empty
    DATABASE_NAME_DEVELOPMENT=quasarflow_development
    DATABASE_NAME_TEST=quasarflow_test

    # Rails Secrets
    RAILS_MASTER_KEY=your_rails_master_key # Run 'rails secret' to generate a strong key
    # You can also use `EDITOR="code --wait" rails credentials:edit` to manage secrets.

    # Mailer Configuration (for development, consider Mailhog or Letter Opener)
    MAILER_DELIVERY_METHOD=test # or :smtp for real emails
    MAILER_ADDRESS=smtp.example.com
    MAILER_PORT=587
    MAILER_DOMAIN=example.com
    MAILER_USERNAME=your_email@example.com
    MAILER_PASSWORD=your_email_password
    MAILER_FROM_ADDRESS=no-reply@quasarflow.com

    # Other Service Integrations (e.g., e-signature, SMS gateway)
    # DOCUSIGN_API_KEY=
    # TWILIO_ACCOUNT_SID=
    # TWILIO_AUTH_TOKEN=
    # ... any other API keys or external service credentials
    ```
    **Important:** Never commit your `.env` file to version control. It's already in `.gitignore`.

### Database Setup

1.  **Create Databases:**
    QuasarFlow requires a PostgreSQL database. Ensure your PostgreSQL server is running. Then, create the development and test databases:

    ```bash
    rails db:create
    ```
    This command will use the `DATABASE_NAME_DEVELOPMENT` and `DATABASE_NAME_TEST` from your `.env` file.

2.  **Run Migrations:**
    Apply the database migrations to set up the schema:

    ```bash
    rails db:migrate
    ```

3.  **Seed Initial Data (Optional but Recommended for Development):**
    To populate your development database with sample data, run the seed file:

    ```bash
    rails db:seed
    ```
    This will create initial users, program configurations, and sample participants, making it easier to explore the application.

### Running the Application

1.  **Start the Rails Server:**
    Launch the Rails development server:

    ```bash
    rails s
    ```
    The server will typically run on `http://localhost:3000`.

2.  **Start the Vite Development Server:**
    In a *separate* terminal window, start the Vite development server for frontend assets:

    ```bash
    bin/vite dev
    ```
    This will compile your JavaScript and CSS assets and serve them.

3.  **Access QuasarFlow:**
    Open your web browser and navigate to `http://localhost:3000`. You should see the QuasarFlow login page.
    If you ran `rails db:seed`, you might find default login credentials in the `db/seeds.rb` file or in the console output after running `db:seed`.

### Running Tests

It's crucial to run tests to ensure everything is working as expected and before submitting any contributions.

1.  **Run RSpec Tests:**
    ```bash
    bundle exec rspec
    ```

2.  **Run System Tests (Capybara):**
    These require a headless browser like Chrome or Firefox to be installed.
    ```bash
    rails test:system
    ```
    or if using RSpec system tests:
    ```bash
    bundle exec rspec spec/system
    ```

### Asset Compilation (Production)

For production deployment, you'll need to precompile your assets for optimal performance and security.

```bash
RAILS_ENV=production bundle exec rails assets:precompile
```

---

## Contributing

We are thrilled you're considering contributing to QuasarFlow - HCVPMAJ! Your contributions, whether big or small, are invaluable in making this platform robust, user-friendly, and impactful for Public Housing Authorities and the communities they serve. This project thrives on collaboration and open-source spirit.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, QuasarFlow adheres to a strict [Code of Conduct](CODE_OF_CONDUCT.md). Please read it carefully before participating. We expect all contributors to uphold these principles.

### How to Contribute

There are many ways you can contribute to QuasarFlow:

1.  **Report Bugs:**
    *   Encountered an issue? Please open a new issue on our [GitHub Issue Tracker](https://github.com/your-org/quasarflow-hcvpmaj/issues) describing the bug in detail. Include steps to reproduce, expected behavior, actual behavior, and your environment (browser, OS).

2.  **Suggest Enhancements:**
    *   Have an idea for a new feature, an improvement to an existing one, or a usability enhancement? We'd love to hear it! Open an issue on the [GitHub Issue Tracker](https://github.com/your-org/quasarflow-hcvpmaj/issues) to discuss your suggestion. Provide a clear description of the feature, its benefits, and potential use cases.

3.  **Improve Documentation:**
    *   Found a typo, an unclear explanation, or a missing piece of documentation? Contributions to our README, wiki, or inline code comments are always welcome.

4.  **Write Code:**
    *   This is where your development skills shine! Whether it's fixing a bug, implementing a new feature, or refactoring existing code, we appreciate your efforts. Please follow the guidelines below for submitting pull requests.

### Development Workflow

We follow a standard Git workflow:

1.  **Fork the Repository:** Start by forking the `quasarflow-hcvpmaj` repository to your personal GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-github-username/quasarflow-hcvpmaj.git
    cd quasarflow-hcvpmaj
    ```
3.  **Add Upstream Remote:** Add the original repository as an "upstream" remote to easily pull updates:
    ```bash
    git remote add upstream https://github.com/your-org/quasarflow-hcvpmaj.git
    ```
4.  **Create a Feature Branch:** Always work on a new branch for your feature or bug fix. Use descriptive names (e.g., `feature/add-landlord-portal`, `bugfix/fix-payment-calculation`):
    ```bash
    git checkout main
    git pull upstream main # Ensure your main branch is up-to-date
    git checkout -b feature/your-feature-name
    ```
5.  **Make Your Changes:** Implement your feature or fix the bug.
6.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages. A good commit message explains *what* changed and *why*.
    ```bash
    git add .
    git commit -m "feat: Add landlord portal with payment history view"
    ```
    (We encourage Conventional Commits, e.g., `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`)
7.  **Push to Your Fork:** Push your branch to your forked repository on GitHub:
    ```bash
    git push origin feature/your-feature-name
    ```
8.  **Open a Pull Request (PR):** Go to the original QuasarFlow GitHub repository and you'll see an option to open a Pull Request from your branch.

### Coding Style & Standards

We strive for consistent and readable code. Please adhere to the following guidelines:

*   **Ruby:** Follow the [Ruby Style Guide](https://github.com/rubocop/ruby-style-guide). We use RuboCop to enforce this automatically. Run `bundle exec rubocop` before committing.
*   **Rails:** Adhere to the standard Rails conventions and best practices.
*   **JavaScript:** Use standard JavaScript practices. For Stimulus controllers, follow the conventions recommended by Basecamp.
*   **CSS (Tailwind CSS):** Utilize Tailwind's utility-first approach. Custom CSS should be minimal and well-organized if necessary.
*   **HTML (ERB):** Ensure proper indentation and semantic structure.
*   **Comments:** Use comments judiciously to explain complex logic, but prefer self-documenting code where possible.
*   **Linting:** Ensure all linters (RuboCop, Prettier if configured) pass before submitting.

### Testing Guidelines

Comprehensive testing is crucial for the stability and reliability of QuasarFlow.

*   **Write Tests:** All new features and bug fixes must be accompanied by appropriate tests (unit, integration, system).
*   **Run Tests Locally:** Always run the test suite (`bundle exec rspec`) before submitting a pull request to ensure your changes haven't introduced regressions.
*   **Test Coverage:** Aim for high test coverage for any new code.
*   **Meaningful Tests:** Tests should be clear, concise, and test specific functionalities. Avoid overly broad or brittle tests.

### Pull Request Process

When you open a Pull Request (PR):

1.  **Provide a Clear Description:** Explain the purpose of your PR, what problem it solves, how you solved it, and any relevant context. Include screenshots or GIFs for UI changes.
2.  **Reference Issues:** Link your PR to any relevant issues using keywords like `Closes #123` or `Fixes #456`.
3.  **Pass CI/CD Checks:** Ensure all automated checks (tests, linters) pass on your PR before requesting a review.
4.  **Request Review:** Once ready, request a review from one of the project maintainers. Be responsive to feedback and iterate on your changes.
5.  **Squash Commits:** If your PR has many small, iterative commits, please squash them into a few meaningful commits before merging, or as requested by the reviewer.

---

## License

QuasarFlow - HCVPMAJ is open-source software licensed under the [MIT License](LICENSE). This means you are free to use, modify, and distribute this software, subject to the conditions outlined in the license.

---

## Acknowledgements

We extend our sincere gratitude to:

*   The entire Ruby on Rails community for building and maintaining such an incredible framework.
*   The creators and maintainers of all open-source libraries and tools used in this project.
*   Our early contributors and testers for their invaluable feedback and dedication.
*   Public Housing Authority professionals for their critical insights into the real-world challenges of HCVP management.

---

## Contact

For any inquiries, questions, or further information, please reach out to the project maintainers:

*   **Email:** support@quasarflow.com
*   **GitHub Issues:** [https://github.com/your-org/quasarflow-hcvpmaj/issues](https://github.com/your-org/quasarflow-hcvpmaj/issues)
*   **Website:** [www.quasarflow.com](https://www.quasarflow.com) (coming soon)

Thank you for being a part of the QuasarFlow - HCVPMAJ journey! Let's build something amazing together.