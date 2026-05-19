# Playwright Web UI Automation

## Overview
This project contains automated UI test scripts built with **Java** and **Playwright**, utilizing **TestNG** for test execution and assertions. The suite is designed to test the core functionality of a sample e-commerce web application (SauceDemo).

## Why Playwright?
Playwright was chosen for this project over traditional tools like Selenium due to its modern architecture, built-in auto-waiting mechanism (reducing flaky tests), and seamless execution speed.

## Features Tested
* **Authentication Validation:** Automated positive and negative login scenarios.
* **Form Validation:** Verified that appropriate error messages trigger when mandatory fields (like passwords) are omitted.
* **Regression Workflows:** Designed modular setup and teardown methods (`@BeforeMethod`, `@AfterMethod`) to allow continuous test execution without memory leaks.

## Tools Used
* Java (JDK 11+)
* Microsoft Playwright (Java Binding)
* TestNG (for assertions and test execution)
* Maven (Dependency Management)