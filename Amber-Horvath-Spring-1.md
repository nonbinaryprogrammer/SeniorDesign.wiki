Hi all.

Sorry, but I had almost no progress this week due to being in Boise due to a family emergency.
However, over spring break, I did look into the SD Card issues more and found out that the reason a function was having undefined behavior (returning success and failure seemingly simultaneously) I found that this function was actually being called in a previous library function call that I had failed to take into account during my stack trace. This was a breakthrough in that it proved this me and this function weren't losing our "minds" but also left me with the original problem I had of not knowing why the function was failing in the first place.

The next plan is to continue investigating why this is failing to work and move implementation, hopefully, more towards the arm as the ME's and EE's are getting that in a good place for us to test it.