# qualifier-demo

# description
Demonstrates dependency injection with multiple implementation of the coach interface:BaseballCoach, CricketCoach, 
TennisCoach and TrackCoach.

# Error Example
Without @Qualifier spring doesn't know which object to inject or wire, and it cases ambiguity error because it finds 
multiple implementation of the same interface i.e. Coach

![img.png](img.png)

# solution
Used @Qualifier to explicitly tell spring which bean to inject. This resolves ambiguity and enforces proper 
dependency injection.

![Screenshot (545).png](screenshots/Screenshot%20%28545%29.png)
Voilà! now its running

