## Scenario 1
### Registration for users. User enters valid credentials.
1. User goes to registration page.
2. User enters valid credentials.
3. The system checks if credentials are valid.
4. System create new user profile.
5. User is redirected to login page.

## Scenario 2
### Registration for users. User enters invalid credentials.
1. User goes to registration page.
2. User enters invalid credentials.
3. User can't submit a form.

## Scenario 3
### Registration for users. User enters existing credentials.
1. User goes to registration page.
2. User enters existing credentials.
3. The system checks if credentials are valid.
4. User receive a notification that user with this login already exists.

## Scenario 4
### Login. User enters valid credentials.
1. User goes to the login page.
2. User enters credentials.
3. The system checks if a profile with the given credentials exists.
4. The system returns a new token and user data to the user.
5. Client save token and user data in storage.

## Scenario 5
### Login. User enters valid credentials.
1. User goes to the login page.
2. User enters invalid credentials.
3. The system check if a profile with the given credentials exists.
4. The system return a notification that user with this credentials doesn't exist. 

## Scenario 6
### Create auction. User enters valid data.
1. User goes to the create auction page.
2. User enters valid data (title, description, categories...).
3. System check if all required inputs have a value.
4. System create new auction event.

## Scenario 7
### Create auction. User enters start price more than finish price.
1. User goes to the create auction page.
2. User enters finish price _(example: 10 USD)_ less than start price _(example: 11 USD)_.
3. System check if price is correct.
4. User can't submit a form.

## Scenario 8

## Scenario 9

## Scenario 10