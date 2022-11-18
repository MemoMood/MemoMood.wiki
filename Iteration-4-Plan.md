## Goal
Important Goal is to create a system to authenticate users with oauth. Users will be able to verify their identity through Username-password or through provider
## Features
1. User can register website.
2. User can login to website with username and password.
3. User can login to website with providers (Google, Github).

## Milestone
1. The app can authenticate user with username-password and with providers.

## Tasks
All tasks should be recorded on [Project Board for Iteration 4](https://github.com/orgs/MemoMood/projects/2/views/5).  
1. Implement django-allaouth.
2. generate providers keys.
3. Link oauth with providers.
4. Implement templetes for oauth.
5. Link oauth path to main application.


## Evaluation Criteria
1. django-allauth can work properly
2. User can register/login to website.

## Retrospective
### What went right?
* User can login with oauth.

### What went wrong?
* The application still can't connect with other features.
* Daily mood can't show only the user. It show everyone daily mood.

### What has been learned?
* We learn that in daily mood should show only the user.

### Way to improve
* We need to implement a new model to connect with user login.

