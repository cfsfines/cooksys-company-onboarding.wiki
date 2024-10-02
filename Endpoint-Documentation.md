# API Data Types

### CredentialsDto
``` javascript
{
  username: string,
  password: string
}
```

### ProfileDto
``` javascript
{
  firstname: string,
  lastname: string,
  email:string,
  phone: string
}
```

### BasicUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string
}
```

### FullUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string,
  companies: [CompanyDto],
  teams: [TeamDto]
}
```

### UserRequestDto
``` javascript
{
  credentials: CredentialsDto,
  profile: ProfileDto,
  isAdmin: boolean,
}
```

### TeamDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  users: [BasicUserDto]
}
```

### CompanyDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  teams: [TeamDto],
  users: [BasicUserDto]
}
```

### AnnouncementDto
``` javascript
{
  id: long,
  date: timestamp,
  title: string,
  message: string,
  author: BasicUserDto
}
```

### ProjectDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  active: boolean,
  team: TeamDto
}
```

---

# API Endpoints

### `POST /users/login`
Logs a user into the application. If any required fields are missing or the `credentials` passed in do not match those of an active user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `GET company/{id}/users`
Retrieves a list of all active users that work for the given company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['FullUserDto']
```

### `GET company/{id}/announcements`
Retrieves a list of all non-deleted announcements for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['AnnouncementDto']
```

### `GET company/{id}/teams`
Retrieves a list of all non-deleted teams for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['TeamDto']
```

### `GET company/{id}/teams/{id}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectDto']
```

### `POST company/{companyId}/teams/{teamId}/projects`
Creates a new project associated with the given company and team ID.

#### Request
``` javascript
'ProjectDto'
// example:
{
    "name": "testTeam",
    "description": "Im testing a team here",
        "teammates": [
            {
                "id": 3,
                "profile": {
                    "firstName": "Kendall",
                    "lastName": "Roy",
                    "email": "kroy@email.com",
                    "phone": "(222) 222-2222"
                },
                "admin": false,
                "active": false,
                "status": "PENDING"
            },
            {
                "id": 1,
                "profile": {
                    "firstName": "Greg",
                    "lastName": "Hirsch",
                    "email": "ghirsch@email.com",
                    "phone": "(000) 000-0000"
                },
                "admin": false,
                "active": true,
                "status": "PENDING"
            }
        ]
}
```

#### Response
``` javascript
['ProjectDto']
```


### `PATCH /projects/{projectId}`
Edits an existing project associated with the given project.

#### Request
``` javascript
'ProjectDto'
// example
{
    "name": "renamed project test",
    "description": "renamed project description",
    "active": true
}
```

#### Response
``` javascript
['ProjectDto']
```


### `POST /company/{companyId}/users`
Creates a new user and adds them to the respective company. Checks for nulls and if user already exists.

#### Request
``` javascript
'UserRequestDto'
// example
{
    "credentials": {
        "username":"yshtolarhul",
        "password": "littlesun"
    },
  "profile": {
        "firstName": "Y'Shtola",
        "lastName": "Rhul",
        "email": "yshtolarhul@email.com",
        "phone": "(999) 999-999"   
    },

    "admin": "false"
}
```

#### Response
``` javascript
['FullUserDto']
```

### `POST company/{companyId}/announcements`
Creates an announcement and adds it to the respective company
### Request
``` Javascript
'AnnouncementDto'
{
  "date": "2024-09-23T12:34:56",
  "title": "Team Meeting",
  "message": "Test Announcement",
  "author": {
    "id": 9
  }
}
```
Returns an AnnouncementDto with given author id information

### `POST company/{companyId}/teams`
Creates a team for the given company
### Request
``` Javascript
'TeamDto'
{
  "name": "Development Team",
  "description": "The team responsible for software development",
  "teammates": [
    {
      "id": 1,
      "profile": {
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "phone": "+1234567890"
      },
      "admin": true,
      "active": true,
      "status": "Online"
    },
    {
      "id": 2,
      "profile": {
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "jane.smith@example.com",
        "phone": "+1234567891"
      },
      "admin": false,
      "active": true,
      "status": "Offline"
    }
  ]
}
```
Returns a TeamDto


### `GET /projects/company/{companyId}`
Retrieves a list of projects a given company has. Also includes the team that's working on it.

#### Response
``` javascript
['ProjectDto']
```
