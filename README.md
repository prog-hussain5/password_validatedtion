# Password Validation Flutter Project

![Flutter](https://img.shields.io/badge/Flutter-3.8.1+-blue.svg)
![Dart](https://img.shields.io/badge/Dart-3.8.1+-blue.svg)

## Overview

A simple Flutter app for creating a password input field with real-time validation requirements. The app displays password requirements interactively and validates them in real-time.

## Project Concept

The goal of this project is to provide a simple interface for checking password strength while typing. The app displays 5 basic requirements:

- ✅ At least 1 uppercase letter [A-Z]
- ✅ At least 1 lowercase letter [a-z]
- ✅ At least 1 numeric digit [0-9]
- ✅ At least 1 special character [!@#$%^&*]
- ✅ Minimum 6 characters

## How It Works

When the user types a password, each requirement is checked instantly:
- If requirement is met: Shows in blue color with ✅ icon
- If requirement is not met: Shows in gray color with ⚪ icon

## Quick Start

```bash
flutter pub get
flutter run
```

## Main Files

- `main.dart` - Main app interface
- `validated_field.dart` - Password field with validation
- `requirement_widget.dart` - Display each requirement
