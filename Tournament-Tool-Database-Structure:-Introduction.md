# Intro
I've tried to make the TTool backend as human readable as possible.
That being said, I find it always nice to have a guide offering more information should a user not understand a term being used.

## Terms:
* **Player** : A player is simply a 'Person'. Players have basic information such as name, gamertag, nationality etc. The plan is to have Players hooked into some API system, allowing tournament organisers to quickly fetch this data. 

* **Team** : A team is a collection of one or more **Players**. Additional information such as team name and branding images are required.

* **Match** : A match is used to match up two or more teams via ID. Matches also have additional information, such as ID, Name, Teams[], Winner and map etc. This additional information will be expanded upon in future releases. 

* **Round** : A round is a collection of matches. For example, we might have 4 matches in 'Round::ID1' and only 2 matches in 'Round::ID2'.

* **Tournament** :A tournament is a collection of rounds. At the end of the tournament, a winner can be declared.

