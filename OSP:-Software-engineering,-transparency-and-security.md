# 1.	Software Engineering
The Open Systems Pharmacology Suite (**OSP Suite**) is the open-source platform. The OSP Suite is the result of over 15 years of effort from experts in software development, database management, mathematics, biology, physiology, pharmacokinetics, pharmacology, and systems biology. This multi-million dollar platform was made open-source in early 2017 to accelerate the development and application of PBPK models and systems modeling in the drug development process. 
## 1.1 SOURCE CONTROL
The OSP Suite uses **GitHub** as a source control platform.
![grafik](https://user-images.githubusercontent.com/25061876/72162139-b06f2480-33c1-11ea-92e8-e778d7cdbaf0.png)

GitHub is a web-based hosting service for version control using _Git_. It offers all of the distributed version control and source code management (SCM) functionality of Git as well as adding its own features. It provides access control and several collaboration features such as bug tracking, feature requests, task management, and wikis for every project.

GitHub offers plans for both private repositories and free accounts, which are commonly used to host open-source software projects. All Repositories in the scope of the OSP Suite are public. As of May 2019, GitHub reports having over 37 million users and more than 100 million repositories (including at least 28 million public repositories), making it the largest host of source code in the world.

In addition to source code, GitHub supports the following formats and features:

* Documentation, including automatically rendered README files in a variety of Markdown-like file formats
* Issue tracking (including feature requests) with labels, milestones, assignees and a search engine
* Wikis
* Pull requests with code review and comments
* Commits history
* Graphs: pulse, contributors, commits, code frequency, punch card, network, members
* Email notifications and the option to subscribe someone to notifications by @ mentioning them
* GitHub Pages: small websites can be hosted from public repositories on GitHub. This is what we have done for the OSP Suite where the site http://www.open-systems-pharmacology.org/ is a user friendly gateway to the OSP Platform
* PDF document viewer

## 1.2 ISSUE TRACKING
The OSP Suite uses GitHub as an issue tracker. Every user with a valid GitHub account can submit an issue and participate in discussions. Issues are related to bugs and features. They have a life cycle and different issues can be linked to each other. GitHub supports collaboration over issues such that members can comment and discuss publicly. 
![grafik](https://user-images.githubusercontent.com/25061876/72162317-0a6fea00-33c2-11ea-996b-c33a4ad86dc9.png)

## 1.3 FORUM
The Forum is used e.g. for scientific discussions related to the OSP platform and is realized as a GitHub repository.
http://forum.open-systems-pharmacology.org/
<img alt="Pic01" src="https://user-images.githubusercontent.com/25061876/72165749-5756bf00-33c8-11ea-8cf6-b4b2888dafb4.png">
Issue tracking and the Forum are actively moderated by selected OSP community members.

## 1.4 RELEASE PLANNING
Release planning is realized via the GitHub “Projects” feature. Issues are organized by milestones and effort estimates are proposed and tracked. Release planning is done by the OSP Management Team.
<img width="692" alt="Pic02" src="https://user-images.githubusercontent.com/25061876/72165910-9553e300-33c8-11ea-9bc0-3f8719b69220.png">
Approved “official” releases of the OSP Suite are published on the GitHub Platform and can be downloaded by any user (no GitHub account is required for this). Full release histories are available on GitHub and include any changes made in the release from the previous version and any Release Notes.
<p align="center"><kbd><img width="300" src="https://user-images.githubusercontent.com/25061876/72165993-b87e9280-33c8-11ea-86f5-3f4ec13a7404.png"></kbd></p>

## 1.5 CONTINUOUS INTEGRATION
Continuous Integration (CI) is a software development practice that aims at preventing code integration problems and improving overall software quality. It requires developers to update their code (commit) into a code repository. Periodically or even after each commit, the code is verified by an automated build running on the Continuous Integration Server (CI Server). Upon build completion, teams are notified of any defects or issues that were found thus allowing developers to detect and fix problems early. The Continuous Integration Process (CI Process) describes the tasks to be performed by the automated build.

Continuous integration of the OSP Suite is realized through Integration of AppVeyor with GitHub. AppVeyor is a hosted, distributed continuous integration service used to build and test projects hosted on GitHub for Windows and Linux. It provides following features:

* Test automation
  * Run unit tests on each commit of the source code
  * Run integration/module/systems tests periodically (e.g. nightly) because slower tests are run less frequently 
  * Logging mechanism and test reports
  * Notify team when build or unit tests are failing
* Build automation
  * Setups of different OSP Platform tools as well as of the whole Suite are created nightly 
* Code quality analysis (e.g. static code analysis, test coverage)
* Artifact repository (setup, reports): Nightly builds that incorporate any new features/fixes can be accessed by anyone for beta testing. Full testing and code coverage reports can be accessed and investigated by all for each build.

## 1.6 VALIDATION
Validation of computerized system:  Comprehensive library of test cases that grows with every newly released feature, including manual or automatic with validated programs.
1. Testing correct behavior of software modules. Tests triggered with every software build (Unit Tests, Integration Tests …). S. 1.5 Continuous Integration for details)
2. Comparison of simulation outputs to verified standards for specific combinations of compounds, organisms, calculation methods, and model options.
3. Automated tests in different software environments (different operating systems etc.)
4. Test of new features by the scientific experts (e.g. via creation of various simulation scenarios and comparing of simulated results with published study data)

## 1.7 GENERAL QUALIFICATION OF THE PBPK PLATFORM
* Qualification of the model structure

  * Qualified by design
    * Based on biological structure (physiologically based) and relevant biological processes ( absorption, distribution, metabolism, excretion)
    * Only slight structural changes between species (human, monkey, dog, rat, mouse, beagle, rabbit, minipig) <br><br>

  * Qualification of physiological parameters
    * Some of them qualified by design, e.g. input from studies (weight, height, …)
    * Others qualified by prior information: Literature values, different project experience, learning...<br><br>

  * Qualification of proteins, enzyme, transporter parameters
    * From experiments, taken as a priori information
    * Inferred parameters from estimation based on data<br><br>

* Qualification for intended use

The "qualification for intended use” introduced in the European Medicines Agency guideline translates into the following two major challenges:
1. The provision of a sufficient package of successful prediction case studies
2. Full transparency of the approach, processes, tools and models used

Automated qualification support is a built-in functionality of the OSP suite.

A qualification repository consists of:
1. (references to) model project files and experimental data
2. formal qualification plan describing the simulations, visualizations, and reporting to be automatically generated by a qualification engine.

Several qualification repositories for drug–drug interactions and pediatric applications have already been published on GitHub.

Details are given in:
* https://docs.open-systems-pharmacology.org/shared-tools-and-example-workflows/qualification 
* http://onlinelibrary.wiley.com/doi/10.1002/psp4.12473

# USER ROLES AND RESPONSIBILITIES
* Management Team (**MT**)
  * Community and OSP membership management
  * Regular review, endorsement & publication of roadmap for OSP development
  * Certification of software platform, models and other Systems Pharmacology content qualifications and trainings
  * Release of certified platform versions
  * Organization of contributions to scientific and regulatory community and publication of whitepapers
* Sounding Board (**SB**)
  * Review of scientific and technical content
  * Identification of scientific and regulatory trends
  * Scientific and technical consultancy for the management team
* Core Developers (**DEV**)
  * Development and testing of OSP software platform and tools
  * Review of proposed software changes
  * Integration of proposed software changes into the platform
* OSP Community Members (**OSP Members**)
  * Development of Systems Pharmacology content, in particular
    * data and models
    * software requirements
    * methods
    * best practices and qualification frameworks
    * training material
  * Development and testing of OSP software platform and tools
  * Qualification of Systems Pharmacology applications
  * Validation of OSP software platform
  * Experience exchange and active contributions to OSP forum
* Users
  * Use of OSP content and software platform and reporting of observations, needs and issues
  * Experience exchange and active contributions to OSP forum (e.g. Q&A)

# 2 Transparency and security
## 2.1 SOURCE CODE MODIFICATIONS
The whole source code of the OSP Suite is stored and versioned on GitHub.

As of May 2019, GitHub reports having over 37 million users and more than 100 million repositories (including at least 28 million public repositories), making it the largest host of source code in the world.

Among others, GitHub is used by companies like Google or Microsoft for the code hosting.
https://github.com/google
https://github.com/microsoft 

Source code on the OSP can be modified by the **OSP Maintainers only**. **OSP Maintainers** consists of a very limited number of people (and is a subset of OSP Management Team (**MT**), OSP Sounding Board (**SB**) and OSP Core Developers (**DEV**)).

When source code modifications must be done, the procedure is as following:

* Any user can **propose changes** for the software by creating a so called Pull Request (**PR**)
https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests

* Those changes are by no way automatically integrated into the software

* Instead members of the **SB** and **DEV** team review this proposal and decide if proposed changes **could be** integrated

* In case of positive decision: **revalidation** of the software with integrated proposed changes is performed

* If the outcome of the revalidation is positive: proposed changes are accepted as part of the official release

This is a well-established procedure used particularly by GitHub for open source and closed source (commercial) software, used by millions of customers.

## 2.2 BUILD PROCESS
Building of the OSP Libraries and Setups is realized in a fully automated manner via integration of Continuous Integration (CI) service **AppVeyor** with GitHub (s. section 1.5 for details).

AppVeyor is used by over 50,000 developers and has run more than 10 million builds so far. AppVeyor is trusted by such companies as Microsoft, Google, Facebook, Mozilla, Slack, GitHub and many others. (s. https://www.appveyor.com/about/ for details).

AppVeyor provides standard build environments (software images with installed operating system and development tools required for a build).

When building a library or a setup: the corresponding source code from the OSP is transferred into such a build environment and a build process is triggered; resulting build artifacts (libraries/setups) are stored in the AppVeyor cloud.

This process is fully automated. Particularly:

* Nobody (except AppVeyor administrators) can change a standard build environment.

* Nobody can modify a source code, which is transferred from GitHub to AppVeyor.

* Nobody can modify produced build artifacts.

## 2.3 TRANSPARENCY

### 2.3.1	Source code

* All source code is public.

* All code changes are tracked and saved in the history, including:
  * Full list of changes
  * Date and time stamp
  * Names of the contributor
  * Names of the Reviewers
  * Name of the person who has integrated the changes (accepted the corresponding PR)
  * Links to associated validation reports

Example: https://github.com/Open-Systems-Pharmacology/Suite/commits/master  

* Code changes history entries cannot be modified


### 2.3.2	Software builds

  * All software builds are tracked and saved in the build history, including:
  * Link to the used version of the source code on GitHub
  * Date and time stamp
  * Full build log
  * Test protocols of all automated tests
  * All produced build artifacts

Example: https://ci.appveyor.com/project/open-systems-pharmacology-ci/suite/history 

  * Build history entries cannot be modified

### 2.3.3	Software validation and qualification

An overview of validation steps and links to validation/test reports are published with every OSP Suite release on GitHub 
(https://github.com/Open-Systems-Pharmacology/Suite/tree/master/validation%20and%20qualification)
E.g., the test reports of the OSP Suite version 8 contain more than 10.000 tests.

Qualification reports of the OSP platform are published on GitHub. Examples:
* https://github.com/Open-Systems-Pharmacology/Pediatric_Qualification_Package_GFR_Ontogeny/releases
* https://github.com/Open-Systems-Pharmacology/Pediatric_Qualification_Package_CYP3A4_Ontogeny/releases
* https://github.com/Open-Systems-Pharmacology/Pediatric_Qualification_Package_CYP2C8_Ontogeny/releases
