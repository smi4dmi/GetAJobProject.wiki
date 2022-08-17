## Test Plan
AUT is NewBook.

### General

Info: Test Plan describes TestingAct task

Author: Dmitriy Smirnov

Preparation date: 23.07.2022

Version: 1.0

Status: in progress

### Application under test

Web-based application on stage environment (NewBook) [Discover, Cast, Book & Pay Models Directly - Newbook](https://stage.newbookmodels.com/) 

Web app (monolith), social network for setting up and booking models

### Introduction

This document describes the methods and procedures that will be used to test web application

This Test Plan document for the NewBook app supports the following objectives:

* Identify existing project information and software components to be tested

* Recommendation and description of the testing strategies to be employed

* Identify required resources and provide a test effort estimate

### In scope

Testing of NewBook app is in the scope of this test plan. The following components and functions would be tested:

* Registration as a Client

* Login and password recovery

* Upload files (media/docs)

* Social share function

* Edit and save of a user profile

### Out of scope

The following components and functions should not be tested:

* Payment

* Registration as a Model

* Blog Page

### Test Plan and Strategy

![TestPlanTableUntitled](https://user-images.githubusercontent.com/99080245/185109991-8352587b-64c6-43fa-80bd-7673512b6bd0.png)




Functional testing

Test objective

Ensure proper target-of-test functionality

Technique

Execute each test scenario, test case or function, using valid and invalid data, to verify the following::

The expected result occur when valid data is used

The appropriate error or warning messages are displayed when invalid data is used

Each rule is properly applied

Entry criteria

Requirements are written and approved by all participants

The app construction is completed

Necessary devices, instruments and other equipment are acquired

The test environment is prepared, and the application is released to the test environment

Completion criteria

All the planned tests are performed

The ratio of PASSED TCs to ALL is at least 0.85

There are no show-stoppers

All the errors oh high priority and/or critical and serious severity are fixed

The test results are evaluated, discussed and approved

 

Test Procedure

The procedure assumes the next points:

Writing TCs for manual testing according to requirements

Assessment of requirements coverage by TCs using traceability matrix

Optimization of TCs set if necessity

TCs execution

Reporting of found software bugs

The main testing types that would be executed:

Functional testing (exploratory and via TCs)

UI testing

REST API testing (NewBook API Description: [Newbook API description](https://newbookalliance.github.io/API/)  )

Browser compatibility testing (Chrome, Opera, Edge, Mozilla)

Performance testing

Regression testing

During this test round the next types of testing will NOT be applied:

Security testing

Usability testing

Bug reports

Defect Severity is classified into four categories:

Critical (blocker) – crashing, freezing, data loss/corruption – no work around

Serious – failure of the system, but there are some processing alternatives which allow further operations (work around)

Minor – does not result in failure but cause the system to show incorrect, incomplete or inconsistent result

Enchantment – kind of suggestion, it is not a bug at all (some things nice to have)

The information that is mandatory in bug report:

The software product name

Build number

Environment (browser + platform)

Short description

Steps to reproduce

Severity

Priority

Status

Attachments if applicable (screenshot and/or video capture, browser logs)

Resources

Tools:

Bug Tracking – Jira

Test Cases – Testrail

Test Plan – Confluence

The list of browsers:

Google Chrome

Mozilla FireFox

MS Edge

The criteria of quality

The product should operate according to the requirements and the functional specification (if present)

The product should not contain critical bugs and blocking defects (show stoppers) in the final version of the product

Testing process risks

The next issues may influence testing works

changes and modifications of the software product that were not planned and discussed with the test team beforehand

changes in the software requirements that were not planned and discussed with the test team beforehand

delays in correcting/fixing bugs

delays in delivering new builds to the test team

Test team expectations

The test team must be provided with valid, updated documentation during whole testing process

All the required equipment, instruments, devices and software (TMS, BTS, etc.) must be acquired and prepared before the beginning of the testing process

All show-stopping bugs must be fixed as soon as possible

Release notes should be added to each software release to the test team. The note must explain which elements, functions and features were added to the program and how these additions affect the software

The developers should fix all the bugs in the software modules before releasing a new version

Responsibilities of test team members

Project manager

managing the whole testing process

providing all the needed resources for the testing activities

QA tech lead

managing the QA team from a technical perspective

analyzing the tasks and distributing them between team members

communicating with the client team and discussing all issues, providing recommendations before an update or release

experience in participation of different SDLC models like Agile, Scrum, Kanban, Sequential, Iterative and Incremental

creating test documentation, including test cases, test plans, etc

proposing best practices and tools for a project

QA Engineer

QA process/logging found bugs into the approved bug tracking system

Deliverables

Test Plan

List of requirements

Set of TCs

Bug reports and reports regarding the testing progress