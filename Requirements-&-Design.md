## Client Requirements

The mobile client provides the following functionality:

* User registration
* Ongoing event listing
* Participation in Larissa Developers Meetup prize draws
* Prize claim

As such, the API must implement the following:

## API Design

In a nutshell:

```
api
.
├── accounts
│   └── ...
└── events
    └── ...
```

The API should provide the following endpoints:

#### Open

Landing page:

```
{domain}/ (GET)
```

#### Users

JWT authentication / token refresh / verification:

```
{domain}/auth (POST)
{domain}/refresh (POST)
{domain}/verify (POST)
```

User registration:

```
{domain}/api/accounts/register (POST)
```

User login:

```
{domain}/api/accounts/login (POST)
```

User password setup:

```
{domain}/api/accounts/<pk>/setup/<key> (POST)
```

Event listing:

```
{domain}/api/events (GET)
```

Event check-in:

```
{domain}/api/events/<event_id>/checkin (POST)
```

Event draw participation:

```
{domain}/api/events/<event_id>/draws/<draw_id>/participate (POST)
```

Event draw prize claim:

```
{domain}/api/events/<event_id>/draws/<draw_id>/claim (POST)
```

The fundamental principle behind registration, is that a Meetup event attendee will be able to participate only if they have registered for an account.

As a result, draw participations will be handled implicitly, based on the account data (i.e the provided email address), without requiring any additional user information to be submitted via the mobile client app.

#### Admin-specific

Django admin panel:

```
{domain}/admin (GET)
```

Perform event prize draw:

```
{domain}/api/events/<event_id>/draws/<draw_id>/perform (POST)
```

## Useful stuff

You can find valuable information on the Prizy API design principles here:

* [RESTful Design Principles](https://restfulapi.net/)
* [JSON Web Token Authentication](https://jwt.io/introduction/)