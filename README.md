# Travlr Getaways

**Full-stack travel catalog** · Angular 17 · Node.js · Express · MongoDB

<img src="docs/dusk.svg" alt="A sailboat crossing a mountain bay at dusk" width="480">

**[Open the interactive walkthrough ↗](https://fatimamubasherr.github.io/cs465_full_stack_web_application/)** · [Download for offline use](https://github.com/fatimamubasherr/cs465_full_stack_web_application/raw/refs/heads/main/docs/index.html)

Try three simulated API requests to see how Travlr handles public browsing and authenticated edits.

## About Travlr

When I built the Shopify store for Riabeel Botanical Beauty, I spent a lot of time on the part customers never see. Once someone places an order, how does the person packing it book a shipment and keep track of it?

That’s the side of Travlr I wanted to explore, too. Imagine the Gale Reef trip moves from Friday to Saturday. A traveler needs to see the right date. Someone on the team needs a way to change it. And both of them need to be looking at the same trip.

I extended this coursework project with an Angular dashboard and an Express REST API backed by MongoDB. My favorite test takes the dashboard out of the picture entirely. Send the edit from Postman without a login token. Does the server still say no?

[Read the routes](app_api/routes/index.js) · [Trace a trip update](app_api/controllers/trips.js) · [Run the walkthrough](docs/walkthrough.md)

## Follow an edit

1. **Sign in.** Passport checks local credentials. The [user model](app_api/models/user.js) issues a JSON Web Token that expires after one hour.
2. **Submit a change.** The Angular client attaches the token to a request such as `PUT /api/trips/GALR210214`. The trip code identifies the record independently of its display name.
3. **Save the trip.** Express verifies the token before the controller passes the update to Mongoose. The [trip schema](app_api/models/travlr.js) requires a unique code.
4. **Check the result.** Read the trip back through the public endpoint. A successful response in the editor is only one part of the check.

## Two interfaces, one catalog

| Component | Responsibility |
| --- | --- |
| [Public site](app_server/) | Express and Handlebars render the traveler-facing pages at `/travel`. |
| [Management interface](app_admin/src/app/app.routes.ts) | Angular handles listing, login, add and edit screens. |
| [REST API](app_api/routes/index.js) | Public reads, authenticated writes and account endpoints. |
| [Data layer](app_api/models/) | Mongoose models store trips and users in MongoDB. |

**Scope.** This is a local learning project. Registration is open and any authenticated account can edit trips. A public deployment would need a separate staff authorization policy.

## Run locally

Use Node.js with npm, a local MongoDB instance and two terminals. Run these commands from the repository root in a macOS or Linux shell.

**Terminal 1 · Express**

```sh
npm install
export JWT_SECRET="$(node -p "require('node:crypto').randomBytes(32).toString('hex')")"
npm start
```

The server reads `JWT_SECRET` from its environment. The command generates a temporary local key. Keep the same terminal open for the session. By default MongoDB uses the `travlr` database on `127.0.0.1`.

**Terminal 2 · Angular**

```sh
cd app_admin
npm install
npm start
```

Open [the public catalog](http://localhost:3000/travel) and [the dashboard](http://localhost:4200). The [trip list](http://localhost:3000/api/trips) returns an empty array if there are no records.

> **Optional sample data**  
> The [seed script](app_api/models/seed.js) deletes every existing trip before importing [sample trips](data/trips.json). Only run `npm run seed` from the repository root against a disposable database. The walkthrough also works without seeding.

## Verification

The [manual test guide](docs/walkthrough.md) covers the complete trip lifecycle, duplicate codes and missing credentials. The [original coursework test notes](MODULE7_TESTING.md) include the Postman and Angular login exercises.
