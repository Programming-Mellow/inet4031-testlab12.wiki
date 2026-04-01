## Bring the Stack Up

Once you have completed both Dockerfiles, build and start the stack:

```bash
docker compose up --build
```

Watch the output carefully. You will see:

- MariaDB initializing (this takes 20–30 seconds the first time)
- Flask starting and connecting to the database
- Apache starting and becoming available

However, you may have ran into the issue of getting a similar error:

```bash
Error response from daemon: failed to set up container networking: driver failed 
programming external connectivity on endpoint inet4031-testlab12-web-1
(47e67dad7ff3cdf834fc69a236200f0ba2c71c84230a083c5eaae327e5515b5e): failed to bind  
host port 0.0.0.0:80/tcp: address already in use     
```

We can see that Docker is trying to tell us that port 80 (HTTP) is in use. Since we used port 80 to host our CRUD application from previous labs, Docker can't share the same port as our previous CRUD application. To fix this, we can disable Apache2 on the host VM to free up port 80.

```bash
sudo systemctl stop apache2
```

Now, try running this command again and your containers should build properly this time.

```bash
docker compose up --build
```

If everything starts correctly, open a second terminal window, navigate into your directory using `cd` and check container status:

```bash
docker compose ps
```

The `db` and `app` containers should show a `healthy` status. The `web` container will show `running`, this is expected, as it has no healthcheck.

**Take a screenshot of your command that shows that `db` and `app` containers are of `healthy` status and add it into your group's document.**

If `db` or `app` show `starting` after a couple of minutes, something is wrong. Listed below are some helpful debugging commands. If you're unsure of how to decipher the outputs, paste them into a LLM and have it assist you in troubleshooting!

### Useful Debugging Commands

```bash
docker compose logs db         # See MariaDB startup output
docker compose logs app        # See Flask output and any errors
docker compose logs web        # See Apache output
docker compose logs -f         # Follow all logs in real time
docker inspect <container-id>  # Full details including healthcheck history
```