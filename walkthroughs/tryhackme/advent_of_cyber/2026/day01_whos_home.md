# URL
https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91
# Concept
* Windows log forensics
* Email enumeration
# Method of solve
## Q1 Who is the Employee of the Month?
* This answer is found in the emails, accessible from the desktop
## Q2 Who is the new intern?
* This answer found on the Notice Board
## Q3 What is the flag you receive after disabling the imposter's account?
* go to the Event Viewer
* click on Windows Logs -> Security
* filter by `4720` Account Creation
* note that the `Administrator` account created a new account `betti_user` in one of the entries
* disable the filter
* once again, in Windows Logs -> security
* filter by `4624` Login Event
* click on Date and Time, so that the latest dates appear at the top of the list
* there are only 3 events from last night (Dec 1st)
* 2 events are from established users, and 1 event is from the new user, who is the imposter
* click on the Local Users and Groups App
* double-click on the imposter user
* click on the `Account is disabled` button
* click on `Apply`
