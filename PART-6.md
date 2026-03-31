## Run the Check Script

Make the script executable and run it:

```bash
chmod +x check-lab.sh
./check-lab.sh
```

The script will run through each condition and print `PASS` or `FAIL` with a hint for anything that fails. All checks must pass before you submit.

**Once you have ensured all checks have passed, please take a screenshot of the check script's output and paste it into your group's document. In addition, update the `README.md` in the `inet4031-testlab12` directory with your own content in each section. We expect a complete README.**

**Once your repository has been completed and updated, upload your repository onto GitHub, and link it into your group's document.**

## If You Get Stuck

Work through these in order before asking for help:

1. Read the error message carefully, Docker error output is usually specific
2. Run `docker compose logs <service>` for the service that is failing
3. Check that your `.env` values match what the service expects
4. Confirm that `depends_on` conditions are set to `service_healthy`, not just the default (which only waits for `running`)
5. If MariaDB fails to initialize, run:
   ```bash
   docker compose down -v
   docker compose up --build
   ```
   The `-v` flag removes the volume so `init.sql` runs fresh on the next startup.