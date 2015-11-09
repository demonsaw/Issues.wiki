Welcome to the demonsaw wiki!

2015-11-06  
DS ANNOUNCEMENT  
The demonsaw 3.0 Design/Architecture sessions will be scheduled for Sat/Sun Dec 12-13th  
We will have 4, 2-4 hr sessions to cover everything  
More information to come soon  

2.5 Beta 6  
* keep refresh selection in messages (move commnd to window)  
* Select new client should auto-scroll down to end  
* Fix file save with : character  
* display pm/message # in client list  
* setup up socket linger=0  
* Router, client versions (Major : 2, Minor: 5.0)  
  -> store as string: "2.5.0"  
* when chat history limited is reached, autoscroll works backwards  
* chat/message turn tab icons green (if tab not in focus)  
  -> message, on/off, alert/tab  

11/1/2015
---------------------------------------------------------------------------
[Prime Generation]
* prime.xml to re-stage prime sets for clients/routers
* Seth wants his rng to pre-stage this file
* read in prime.xml, zero out, then delete file when router/client starts
* fallback to generate realtime

[DS Community Involved]
* Unit testing
* Alpha/Beta Android DS Chat (end of Jan)
* Alpha opportunity (feature-based)
* Arch/Design (prioritize features, finalize arch, timelines)
* COntinue ti support/promote DS
* Internship for programmer

[Docs]
* Check for update (opt-in & in help menu)
* Wizard (Terms of Service, Privacy policy)
* Video Tutorials

[3.0 Notes]
* Upload should tell router file is queued so downloader can be notified
* CLI into daemon

* Android
* Router groups
* Data router chunk distributions
* File Sync
* Demonsaw streaming (stations/channels)
   -> demonsaw streaming comes in 2 forms: 1) Normal realtime streaming - just like download now but you don't save the entire contents of the file (just chunks that are needed to watch), 2) stations/channels that contuinually broadcast a constant stream that anybody can "watch"
* HTTPS & self-signed certs
* group config export facility