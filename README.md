# Pawfect Grooming

A web-based pet grooming management system designed to help customers manage their pets, book grooming appointments, and track appointment history. It also provides administrative features for managing customers, services, appointments, and queues.

## Features

- Customer registration and login
- Customer dashboard
- Pet profile management
- Grooming service management
- Appointment scheduling
- Appointment history
- Appointment status tracking
- Admin dashboard and management features
- Queue management

## Technology Stack

**Frontend:**
- HTML5
- CSS3
- Vanilla JavaScript

**Backend and Database:**
- Supabase
- Supabase Authentication

**Hosting and Deployment:**
- Vercel

**Version Control:**
- GitHub

## Prerequisites

Before running the project, make sure you have the following installed:

- Git
- Visual Studio Code (recommended)
- Python 3

## Installation and Setup

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/FeroseH/PawfectGrooming.git
```

### Step 2: Navigate to the Project Folder

```bash
cd PawfectGrooming
```

### Step 3: Open the Project in Visual Studio Code

```bash
code .
```

Alternatively, open Visual Studio Code and select the downloaded project folder.

### Step 4: Configure Supabase

Pawfect Grooming uses Supabase for authentication and database services.

Make sure the Supabase URL and publishable key are properly configured in:

`js/supabase.js`

If you are setting up your own Supabase project, configure the appropriate database tables, authentication settings, and Row Level Security (RLS) policies.

Do not expose private service role or secret keys.

### Step 5: Run the Local Development Server

Open the VS Code terminal in the project root directory and execute:

```bash
py -m http.server 8000
```

### Step 6: Open the Website

Open your preferred web browser and navigate to:

`http://localhost:8000`

The Pawfect Grooming website should now be accessible locally.

### Step 7: Stop the Local Server

To stop the server, return to the terminal and press:

`Ctrl + C`

## Environment Configuration

The project includes an `.env.example` file as a reference for the required Supabase configuration variable names.

Since the current project uses plain HTML, CSS, and JavaScript, environment variables are not automatically loaded from `.env` files. The Supabase configuration must be provided through `js/supabase.js`.

## Deployment

The project is deployed using Vercel.

## Repository

GitHub: https://github.com/FeroseH/PawfectGrooming