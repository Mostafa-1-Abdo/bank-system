<div align="center">

# Bank Management System

**Object-Oriented Banking Console Application**

[![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white)](bank-system.vcxproj)
[![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white)](Bank-System.slnx)
[![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square)](#getting-started)

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started)

</div>

## Overview

A menu-driven banking management application built in C++ as part of the Programming Advices roadmap. The project applies object-oriented programming, permission-based access control, input validation, and file handling to everyday banking operations.

## Features

| Module | Capabilities |
| --- | --- |
| **Client Management** | List, add, find, update, and delete clients; generate account numbers |
| **Transactions** | Deposits, withdrawals, transfers, total account balances, and transfer history |
| **User Management** | Create, find, update, and delete users; assign individual access permissions |
| **Authentication** | Login, logout, failed login attempt limits, and login history |
| **Currency Exchange** | List and search currencies, update exchange rates, and calculate conversions |

## Architecture

The application is organized into domain classes, console screens, and shared utility classes.

| Component | Responsibilities |
| --- | --- |
| [Application](Bank-System.cpp) | Application entry point and login/main menu flow |
| [Domain Models](clPerson.h) | Person, client, user, and currency classes; business rules and data persistence |
| [Console Screens](clMainMenuScreen.h) | Menu navigation, user input, permissions, and feature-specific screens |
| [Utilities](clUtil.h) | Shared date, string, file, and input-validation helpers |

Client and user records, currency rates, and activity logs are stored in local text files. The application does not require an external database.

## Getting Started

### Requirements

- Windows
- Visual Studio with the **Desktop development with C++** workload
- C++20 support and the MSVC v145 toolset (or retarget the project to an installed compatible toolset)

### Run locally

1. Clone the repository:

   ```powershell
   git clone https://github.com/Mostafa-1-Abdo/bank-system.git
   cd bank-system
   Copy-Item Users.txt.template Users.txt
   ```

2. Open [Bank-System.slnx](Bank-System.slnx) in Visual Studio.
3. Build and run with **Ctrl + F5**.

Use `Admin` / `1234` to log in with the included demo account.

> **Scope:** Educational project, not production banking software. It uses local text-file storage and reversible password obfuscation; do not enter real customer, financial, or password data.
