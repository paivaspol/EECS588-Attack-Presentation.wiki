Welcome to the EECS588-Attack-Presentation wiki!

# Components to Implement

* SQL injection
* XSS

* CSRF

# Demo Design

A dummy social network site for demonstrate this. We can have two copies of the site. One with the vulnerabilities and the other without. We can implement a Twitter-like social network / paper review system, so it is not too complicated.

# Demonstrations

## SQL Injection

### Scenario
This should be trivial. Make the field vulnerable by not using `PreparedStatement`.

### Prevention

Use `PreparedStatement` in the back-end.

## XSS

### Scenario

Include the script that invokes Follow and Unfollow.

### Prevention

## CSRF

### Scenarios

Include script that changes the profile picture and the display name which requires authentication.

### Prevention

## XSS Worm

### Scenario

We have a profile for Alex Halderman. This profile contains the virus. We ask people to view/follow/do something with the profile. This action will contain 