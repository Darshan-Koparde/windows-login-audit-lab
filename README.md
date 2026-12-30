# Windows Login Audit Lab

## Objective
To understand Windows login monitoring using Event Viewer. I checked failed login and successful login events.

## Tools Used
- Windows 10
- Event Viewer
- Windows Security Logs

## What I Did
1. Opened Event Viewer > Windows Logs > Security
2. Tried wrong password to create a failed login
3. Logged in with correct password to create a successful login
4. Filtered and checked Event ID 4625 and 4624

## Event ID 4625 - Failed Login
This event is created when a user enters a wrong password. Security teams monitor this to detect brute force attacks.

![Failed Login List](1-failed-list.png)
![Failed Login Details](2-failed.png)

## Event ID 4624 - Successful Login
This event is created when a user logs in successfully with the correct password.

![Successful Login List](3-success-list.png)
![Successful Login Details](4-success.png)

## What I Learned
- 4625 = Failed login attempt
- 4624 = Successful login
- Many 4625 events in a short time can mean a password attack
- Event Viewer is important for SOC Analysts to investigate login activity
