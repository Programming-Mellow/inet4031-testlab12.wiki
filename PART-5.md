## Manual Verification

Before running the check script, confirm each of these yourself:

**1.** `docker compose ps` shows `db` and `app` as `healthy`:
```bash
docker compose ps
```

**2.** The frontend dashboard loads in a browser, open `http://<your-VM-IP>:80` on your computer. You should see the Ticket System page with a green "API healthy" indicator and the seed ticket listed.

**Take a screenshot of the frontend dashboard. Ensure that it has the healthy green indicator and at least 2 tickets visible, then paste it into your group's document.**

You can also test from the CLI by running this command:
```bash
curl http://localhost:80/
```
Confirm you get an HTML response.

**3.** The Flask health endpoint is reachable through Apache:
```bash
curl http://localhost:80/health
```
Expected: `{"database": "connected","status": "healthy"}`

**Take a screenshot of your CLI showing `curl http://localhost:80/health` is returning the expected outcome above. Put it into your group's document.**

**4.** The API returns the seed ticket from the database:
```bash
curl http://localhost:80/api/tickets
```
Expected: a JSON array with at least one ticket.

**5.** You can create a new ticket via the website form and through curl:
```bash
curl -X POST http://localhost:80/api/tickets \
  -H "Content-Type: application/json" \
  -d '{"title": "My first ticket", "description": "Testing the API"}'
```
Expected: `{"id": 2, "message": "Ticket created successfully"}; You should also see the ticket you created via the website form.`

**6.** Data persists after restarting the database container:
```bash
docker compose stop db
docker compose start db
# Wait ~30 seconds for db to become healthy again
curl http://localhost:80/api/tickets
```
The ticket you created in step 5 should still be there.

If any of these fail, diagnose and fix before running the check script. The check script tests these exact conditions, so there is no point running it until all manual checks pass.