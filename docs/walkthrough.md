# Travlr Getaways · Local verification

[Setup instructions](../README.md) · [Route definitions](../app_api/routes/index.js) · [Trip controller](../app_api/controllers/trips.js)

These are expected results from the source code, not recorded test runs. Use a disposable local database, a fictional user and a new trip code. No seed data is required.

## 1. Create a local session

In Postman, set the base URL to `http://localhost:3000/api`. Send JSON requests. Register through `POST /register` with a fictional name, a unique test email and a password used only for this demo. Expect HTTP 200 and a token. Use `POST /login` with the same email and password to start another session.

For authenticated steps, select Bearer Token in Postman and use the returned token. Keep it out of screenshots and version control.

## 2. Follow one disposable record

First request `GET /trips/DEMO42`. Continue only if it returns 404. If the code already exists, choose a new one throughout. For the image field, use an existing asset from the sample data if you want a working thumbnail.

```json
{
  "code": "DEMO42",
  "name": "Harbor Weekend",
  "length": "2 nights",
  "start": "2027-06-12T08:00:00Z",
  "resort": "Harbor House",
  "perPerson": "$450.00",
  "image": "reef1.jpg",
  "description": "Temporary trip for the local walkthrough."
}
```

| Request | Session | Expected result |
| --- | --- | --- |
| GET /trips | None | 200 and a list sorted by name |
| POST /trips with the sample body | None | 401 and no new record |
| POST /trips with the sample body | Signed in | 201 and the created trip |
| Repeat the same POST | Signed in | 409 because the code already exists |
| PUT /trips/DEMO42 with the full body and a new name | Signed in | 200 and the updated trip |
| GET /trips/DEMO42 | None | 200 and the revised name |
| DELETE /trips/DEMO42 | Signed in | 200 and the deleted trip |
| GET /trips/DEMO42 | None | 404 |

Before the delete step, refresh the public catalog and the Angular listing. Check the revised name in both. Log out of Angular and check that trips remain visible while the editing controls disappear. Delete only the record created during this walkthrough.

## 3. Diagnose unexpected results

- **The list is empty.** A 200 with an empty array means the query returned no trips. Create the sample record before checking the interface.
- **The dashboard cannot load trips.** Check that Express is listening on port 3000 and Angular is running at `http://localhost:4200`, the origin configured in [app.js](../app.js).
- **A signed-in write returns 401.** Sign in again and use the new token. Check that the server still uses the same local signing key.
