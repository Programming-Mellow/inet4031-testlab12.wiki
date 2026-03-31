## Understand the Repository Structure

Before writing anything, look at what is already here:

```bash
ls -R
```

You should see:

```
.:
apache 
app 
check-lab.sh 
docker-compose.yml — Already complete — read it, do not edit it
README.md          — Once you complete the lab and verify your application works, you'll fill this out!
— Once you complete the lab and verify your application works, you'll fill this out!     — You won't see this, but this is your template for environment variables.

.apache/
  Dockerfile       — YOU WILL COMPLETE THIS
  flask-app.conf   — Apache virtual host configuration
  **index.html**       — Website application code

.app/
  app.py           — The Flask application
  Dockerfile       — YOU WILL COMPLETE THIS
  init.sql         — SQL that sets up the database on first run
  requirements.txt — Python dependencies
```

Open each file and read it before making any changes. Pay attention to:

- What environment variables does `app.py` expect?
- What does `init.sql` create?
- What do the comments in `flask-app.conf` tell you about how Apache finds Flask?

### Step 1a: Create your .env file

Docker Compose reads credentials from a file called `.env`. It is never committed to version control because it contains passwords.

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder values with your own passwords. You can make them whatever you want, just keep them consistent.

Additionally, you will create a `.gitignore` file in your inet4031-testlab12 directory. You NEVER want to commit your credentials and API keys into your repository for everybody to see. Once you have your `.gitignore` file created, add one line, `.env`, to it and you should see within your VSCode window that the file name greys out. That means you successfully told GitHub to not add that file into your public repository!

> **Research this:** If a teammate cloned your repository and ran `docker compose up`, what would happen? What would they need to provide that is not in the repo?