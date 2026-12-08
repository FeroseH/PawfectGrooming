# Pawfect Grooming

A web-based pet grooming management system with customer and admin features, appointment scheduling, and queue management.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Supabase (Backend and Database)
- Vercel (Deployment and Hosting)

## Setup

### Prerequisites

- Git
- Visual Studio Code (recommended)
- Python 3 (for running a local development server)

### Installation Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/FeroseH/PawfectGrooming.git
   ```

2. Open the downloaded project folder in Visual Studio Code.

3. Copy `.env.example` and rename the copied file to `.env`.

   ```bash
   copy .env.example .env
   ```

4. Install the VS Code Live Server extension if preferred, or use Python's built-in HTTP server.

5. Open the terminal in the project root directory.

6. Run the local server:

   ```bash
   py -m http.server 8000
   ```

7. Open the following address in your browser:

   `http://localhost:8000`

### Backend Configuration

Pawfect Grooming uses Supabase for authentication and database services.

The required configuration variable names are listed in `.env.example`.

**Note:** This is a static HTML/CSS/JavaScript project. Python's HTTP server does not load `.env` variables automatically. The existing Supabase configuration in `js/supabase.js` must be configured separately unless the project is updated to use a build tool such as Vite.

### Local Development Command

```bash
py -m http.server 8000
```

### Deployment

The website is deployed using Vercel.