To plan our objects, we need to look at the data we will store.  

A few conventions:  all times will be stored in UTC (torn time)

* Faction Data
  * torn ID
  * Name
* Member Data
  * torn ID
  * Api Key
  * Discord ID/name
  * TimeZone Offset
  * Month and Day of birthday? 
  * Not storing:
    * Pronouns (the discord pronoun bot will set a role, and using the discord library we can parse the pronoun if we need it so we ?) 
* Member Availability
  * 0-24 boolean fields:  true = available, false = not available for chain. 
* Chain
  * number of participants
  * date
  * start time
  * end time
  * duration
  * total hits
  * respect earned
* Chain Participation Info
  * Chain
  * Member
  * hits attempted
  * leaves
  * hospitalizes
  * mugs
  * fails
  * total respect
  * average respect (successful hits only counted)
* Chain Summary
  * Member
  * total hits ever attempted in chains
  * total leaves all time
  * total hospitalization all time
  * total mugs all time
  * total respect from chains
* Stats
  * Member Id
  * Date
  * Time since Prior Update
  * Combat Stats
    * Str, Speed, Def, Dex, 
  * NNB
  * Work Stats
    * Manual, Int, End
* Betting
* Lottos
  * Lotto 
    * Lotto Title
    * ID
    * Start
    * started by
    * winner
    * sendline done?
  * Lotto Entries
    * Lotto ID
    * Player
    * number of entries
    * join or hax etc?
* Tickets 
  * Member
  * Ticket count  #how to log/track where a member's tickets come from in case of errors?


