# Protocol

## Login
### Route
In order to login an `HTTP route` is open on `POST /login/`. 

### Request 
It expects a `request` with a `JSON body` that conforms to: 
```` javascript
{
     username: <string>
}
````

### Return
If the request is well formed and username retrieved in the user database, the server will respond `HTTP STATUS 200` containing 
```` javascript
{
    success: 'User profile was found',
    data: {
        token: < string >
    }
}
````

** *This token must be used when calling following `HTTP routes`.* **


If the `request body` does not have the field `username` or if the given user can not be found in the user database, the server will respond `HTTP STATUS 400` containing :
```` javascript
{
     error: <string>
}
````


***

## Retrieve a dashboard

### Route

In order to get a specific dashboard for a specific user a `HTTP route` is open on `GET dashboard/view/:token/:dashboard`.

* `token` is the user token returned on `/login/` called,
* `dashboard` specify the dashboard the user wants to see. It can be `'personal'` or a `team id`.


### Return

```` javascript

{
    data: {
        goals: {
            canTakeGoal: 'specify if the current user can take goal on requested dashboard :boolean',
            goalsData: [{
                id: 'a goal ID :string',
                name: 'a goal name :string'
            }]
        },
        badges: [{
            number: 'how many time the current user has got the current badge :number',
            badge: {
                name: 'a badge name :string',
                points: 'a reward :number'
            }
        }],
        challenges: [{
            id: 'a challenge id :string',
            type: 'team | user',
            startDate: 'a date in iso format :string',
            endDate: 'a date in iso format :string',
            goal: 'a goal name :string',
            user: 'current user name :string',
            takenBy: 'entity that has taken the current challenge :string',
            progress: {
                conditions: [{
                    description: 'condition description :string',
                    percentageAchieved: 'percentage achieved for the current condition :number',
                    achieved: 'if the current condition is achieved :boolean'
                }],
                percentageAchieved: 'global achievement of the current challenge :number',
                achieved: 'if the current challenge is achieved :boolean',
                durationAchieved: 'duration achieved of the current challenge :number',
                finished: 'if the current challenge is finished :boolean'
            },
            status: 'a number indicating the challenge status (0, 1, 2, 3 - > WAIT, RUN, SUCCESS, FAIL)'
        }],
        user: {
            username: 'the name of who has made the request :string',
            dashboard: 'the dashboard name ("Personnel" or teamName) :string'
        },
        dashboardList: [{
            id: 'a team ID :string',
            name: 'a team name :string'
        }]
    }
}
````


***


## Create a goal

### Route

In order to create a goal a `HTTP route` is open on `POST /goals/new`.

### Request

```` javascript
{
    name: Clim,
    validityPeriod: {
        start: 'a date in iso format :string',
        end: 'a date in iso format :string'
    },
    recurringPeriod: 'day | week | month',
    conditions: [{
        description: 'a condition description :string',
        expression: {
            valueLeft: {
                value: 'a value. It can be a number or a string',
                symbolicName: 'Indicates if the "value" specified must by considered as a external value, that is required in order to evaluate the expression :boolean'
            },
            valueRight: {
                value: 'a value. It can be a number or a string',
                symbolicName: 'Indicates if the "value" specified must by considered as a external value, that is required in order to evaluate the expression :boolean'
            },
            comparison: '< | > | == | != | <= | >= :string'
        },
        type: 'comparison | overall',
        filter: {
            dayOfWeekFilter: 'all | working-week | week-end :string',
            periodOfDayFilter: ['all | morning(8a.m, 11a.m) | afternoon(12a.m, 18p.m) | night(19p.m, 7a.m)']
        },
        threshold: 'If type equals comparison, it indicates of how much it has to increase of decrease. If type equals overall, it indicates how many times the expression must be true :number',
        referencePeriod: {
            numberOfUnitToSubtract: 'number of unit of time to subtract :number',
            unitToSubtract: 'day | week | month | year :string'
        }

    }],
    badgeID: 'the badge id, linked to the current goal :string'
}
````

### Return

If the request is well formed the server will respond `HTTP STATUS 200`. If not, the server will respond `HTTP STATUS 400` containing the description of the error.


***


## Create a badge

### Route

In order to create a badge a `HTTP route` is open on `POST /badges/new`.

### Request

```` javascript
{
	name: 'a badge name :string',
	points: 'a reward :number'
}
````

### Return 

If the request is well formed the server will respond `HTTP STATUS 200` containing :

```` javascript
{
    success: 'Badge successfully created',
    info: 'the id of the badge just created :string'
    description: {
        id: 'the badge id :string',
        name: 'the badge name :string',
        points: 'the badge points :number'
    }
}
````

If not, the server will respond `HTTP STATUS 400` containing the description of the error.