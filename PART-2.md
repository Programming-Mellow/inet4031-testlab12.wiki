## Complete the Dockerfiles

Each service needs a Dockerfile that describes how to build its container image. Two of the three are already partially written. You need to complete them.

### Step 2a: Flask Dockerfile (`app/Dockerfile`)

Open `app/Dockerfile`. It already has the base image, working directory, and package install steps. You need to add the final two instructions:

1. Copy `app.py` into the container: `COPY app.py .`
2. Tell the container what command to run on startup: `CMD ["python", "app.py"]`

The `EXPOSE` instruction and `HEALTHCHECK` are already there. Read them, they will matter when you review Docker Compose in Part 3.

> **Questions to think about:**
> - Why do we `COPY requirements.txt` and run `pip install` *before* copying `app.py`? What happens to Docker's build cache if you swap that order?
> - The `HEALTHCHECK` uses Python to make an HTTP request to `/health`. What does that endpoint need to return for the healthcheck to be considered passing?

### Step 2b: Apache Dockerfile (`apache/Dockerfile`)

Open `apache/Dockerfile`. The base image is `ubuntu:24.04`, and Apache2 is installed via `apt`, the same package you installed on your VM in an earlier lab.

You need to add two instructions:

1. **Enable the proxy modules** that allow Apache to forward requests to Flask. The modules are `proxy` and `proxy_http`.
   ```
   Syntax: RUN a2enmod <module1> <module2>
   ```

2. **Start Apache in the foreground.** Normally Apache runs quietly in the background (daemonized). In Docker, the container stops the moment its main process exits, so Apache must stay in the foreground. The flag for that is `-D FOREGROUND` and the command to start Apache is `apache2ctl`.
   ```
   Syntax: CMD ["command", "flag-name", "flag-value"]
   ```

The `COPY` and `a2ensite`/`a2dissite` lines are already there. Read them to understand how `flask-app.conf` gets loaded. Then look at `flask-app.conf` and trace through what happens when a request hits Apache on port 80 and the path starts with `/api/`.

**Research the following questions and document your answers into your group's doc:**
> - `flask-app.conf` uses `http://app:5000` as the address for Flask. Where does `app` come from, and how does Apache know how to reach it?
> - What would happen if you changed `app` to the container's IP address? Would that be better or worse? Why?