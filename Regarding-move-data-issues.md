Since the beginning of this year I have been thinking on how to deal with the biggest issue of the Smash Calculator, not having move data for a character or the calculator using Smash 4 data which causes a lot of calculations have inaccurate results with Ultimate in-game, a lot of people have been asking me about this and it's not easy to do for these reasons

### Current move data
The calculator uses KuroganeHammer API which scraps the website pages and stores the data into a database and request the API to get specific data, in this case character moves. Sadly the site hasn't been updated lately (last update was on December lol) and some data is outdated due to patches like Lucina Fair and Fsmash, and a some people use these on some calculations I have seen public, with Smash 4 Roy's Double-Edge Dance 4 and pre-patch Peach Fair being the most common

### Data Viewer
I get this a lot, if I have the scripts why not dump hitbox data and put it on the calculator? Well, scripts don't have all the data needed for the calculator to output everything like landing lag, FAF and some hitboxes uses params for damage. Not only that it would use script names on the move list so you would see on Hero move list **SpecialLw17** instead of **Flame Slash**

### Store and load custom move data
It was an idea suggested to be able to save move data into a file and load into the calculator but it was hard to implement due to how movesets are implemented on the calculator and some background stuff that's done in the calculator which caused loaded moves to not work (this feature wasn't made public)

## WIP Possible solution
The current plan to solve this is linking move data (move names, FAF, landing lag,...) with hitbox and throw data from the scripts. This isn't easy since there are 14454 hitboxes coded on character scripts after being parsed with loops included, however the result is really significant due to the calculator being able to access all parameters from the hitbox while being easy to identify by users

[[img/movedata.png]]

The screenshot shown above is an experimental version of the calculator using this changes for Dark Pit moveset, as you can see move list has groups, Dair has colored text for grounded and aerial opponents only hitboxes and collateral hitboxes are shown. Not only that when selecting a move hitlag multipliers, hitbox effect and projectile checkbox are also selected automatically making it easier for users to get the results of the calculations without having to do manual inputs

## Is this coming to the calculator soon?
No, this version only has Dark Pit move data since it's still being tested and having all details figured out before moving into other characters. Also this version has KH API support removed so it would require inputting all characters move data manually with the exception of Dark Pit and that's worse than the current version lol

Also this is still being tested, there's a possibility I drop this solution if something goes wrong or gets difficult to implement with all characters