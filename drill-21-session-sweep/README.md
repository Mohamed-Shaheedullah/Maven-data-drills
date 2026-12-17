## Maven Data Drill 21 Session Sweep
[Link to exercise](https://mavenanalytics.io/data-drills/session-sweep)
## Your Objective

Your dataset contains ~40,000 timestamped pageview events across ~1,500 users on an e-commerce site.

Your task is to group these events into user sessions by **assigning a session identifier to each pageview**.

- A user’s first event begins a new session
    
- Any event that occurs more than 30 minutes after the user’s previous event begins a new session
    
- All other events belong to the user’s current session

_See example below:_

![alt text](image.png)
