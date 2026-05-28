# Secure Coding Review - Flask Web Application

## Introduction

This project is a security code review of a Python Flask web application. The review was performed using automated tools and manual testing based on OWASP Top 10 security risks.

## Objectives

* Identify security vulnerabilities in the application
* Analyze insecure coding practices
* Provide secure coding recommendations
* Improve application security

## Tools Used

* Python Flask
* Bandit
* OWASP Top 10
* Kali Linux

## Vulnerabilities Found

* SQL Injection
* Cross-Site Scripting (XSS)
* Command Injection
* Weak Password Hashing (MD5)
* Path Traversal
* Insecure Deserialization
* Hardcoded Credentials
* Missing Authentication
* Debug Mode Exposure

## Methodology

1. Automated scanning using Bandit
2. Manual code inspection
3. OWASP Top 10 checklist review
4. Testing vulnerable endpoints

## Security Improvements

* Use parameterized SQL queries
* Replace MD5 with bcrypt
* Validate user input
* Remove hardcoded credentials
* Disable debug mode
* Add authentication and authorization

## Conclusion

This project helped understand common web application vulnerabilities and secure coding practices. It also provided practical experience in performing security audits and applying remediation techniques.

## Note

This project is for educational and cybersecurity learning purposes only.
