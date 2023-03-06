As stated in the "How it Works" page, there are a few flaws to storing the FishContext object as a blob. I will reiterate and put down more points:
1) Extraneous storage/bandwidth
   - The whole object is being sent, not just attributes that are specifically needed
   - Some client-sided/session-based objects are stored and then cleared each time a user starts a session.
2) Risk of corrupting/overwriting the data
