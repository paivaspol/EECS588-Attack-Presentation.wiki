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

Within the same text box, inject the following:

```
<script>
    alert('GG');
</script>
```

### Prevention

## CSRF

### Scenarios

### Prevention

## XSS Worm

### Scenario

We have a profile for Alex Halderman. This profile contains the virus. We ask people to view/follow/do something with the profile. This action will contain 