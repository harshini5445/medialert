# **MediAlert: A Smart Medicine Reminder and Health Tracker**

## Problem Statement


-Many people forget to take their medicines on time due to busy schedules or memory issues. Missing doses can lead to serious health complications, especially for elderly patients and individuals with chronic illnesses. Manual tracking of medicines is inefficient and unreliable.

## Solution Overview

-MediAlert is a smart application that helps users schedule medicines, receive timely reminders, and track their medication history. The system automates alerts and maintains records to ensure users never miss important doses, improving overall healthcare management.

## Features

-User registration and login

-Add, edit, and delete medicines

-Set reminder notifications for each dose

-Track daily medicine intake history

-Simple and user-friendly interface

## Tech Stack

-Programming Language: Python

-Libraries / Frameworks:

-Flask

-SQLite

-Tools:

-GitHub

-VS Code / IDE

## System Architecture

-Flow of the system:

User → Input medicine details → Database storage → Reminder processing → Notification → Output display

## How It Works

-User logs into the system

-Adds medicine details (name, dosage, time)

-Data is stored in the database

-Reminder service checks scheduled time

-Notification alert is sent to the user

-User marks medicine as taken, and history is recorded

## Installation & Setup

-git clone <repository-link>

-cd mediAlert

-pip install -r requirements.txt

-python app.py

Then open the browser at:
http://localhost:5000

## Sample Input / Output

Input: Add medicine "Paracetamol" at 8:00 AM

Output: Reminder notification at scheduled time

## Learning Outcomes

-Learned CRUD operations

-Understood database management with SQLite

-Implemented reminder/notification system

-Built a complete end-to-end healthcare application

-Improved frontend and backend integration skills

## Limitations

-Works only on local machine

-No cloud sync

-Single-user support

## Future Enhancements

-SMS/email alerts

-Caregiver notifications

-Health analytics dashboard

-Mobile app version

-Cloud deployment

## Contributors

Harshini Geesala
