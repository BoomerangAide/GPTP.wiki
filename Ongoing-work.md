2021/12/26:

I've been in a slump again for a while, but I will be able to pull through
eventually, and maybe go back once in a while in the code in the mean time.  
I think I will completely split the functions with events instead of mixing 
the code in like I had been doing, make it easier for who would just want to
read the code to know how SC work.

2021/11/04:

Currently working on version 6.100. The big leap is because the current thing
worked on will be an events system.  
At the time I'm writing this, it is being set on the interfaces functions. This
is notable useful if you want to replace the name of an unit that can use several
forms (unit/building/transport...) since each status display make a different call,
but with a single event, you can catch all the names setting cases (unless I miss one X_X).  
It is still quite experimental, and may change shape, but I don't think I may
give up on it at this point.

2021/09/15:

Currently investigating the thing that make Starcraft non-Broodwar campaign
non functional. 3 of my 4 hacks in initialize (disabled by default) are most
likely unnecessary at this point.
The thing is, I received a report of those hacks breaking something in modding
at some point (would have to look for where and when exactly this happened 🤷 ).
I will go ask on StarEdit if needing testing I guess, that's probably where.

2021/09/07:

Finally, a release!🎉  
Ended up being 5.950 because all weapon damage manipulation being covered
was valuable enough.  
Now due to the bunker_hook function being actually an order (a guard order,
sort of), I'm thinking of moving it, but before that, I will study the other
function in the same file, to know what to do with it.  
I wanted to know more about summoning overlays anyway, though that is usually
handled by Iscript, and functions related to that are more uncharted territory.

2021/09/01:

I've heard for a long time that Mind Control given as an effect to a weapon
would result in a crash. But I had never seen evidence of it in the code...
until today.  
If I managed to hook that thing, it may be possible to eliminate that annoyance
(that apparently would also crash with the Feedback effect).  
Aiming to release something before the Code root display "12 months ago" or "1 year ago"
as the date of last update.  
I don't think I will grant it a version number better than 5.941 at this time though.

2021/08/25:

Finally got to come back into the project, and just give up the save/load for
now. It's a great loss, especially for my ideal of allowing unlimited types
of units, but the project look like it's dying right now, have to cut that.  
While getting back in it, currently I'm looking into bunker-related stuff, 
trying to figure the process leading an unit to go to a bunker, and
eventually try to enter it.  
Not a lot of motivation, but if I meet a little success, maybe the spark
will be reignited.  
And hopefully, will manage to never display "1 year since last upload" in
the code...how frightening.

2021/05/18:

Tried to get back in the save/load hooking, but it's depressingly confusing and
nonsensical. Giving up again for a while now.  
But maybe next time I will just give up on that specific stuff, and restart
making hooks more within my reach.  
Sorry that I can't do better than that, it's frustrating to not be able to do
all there's to do (talking about GPTP and other matters).

2021/03/29:

Due to other projects and health issues, I didn't give any time for GPTP
recently. Hopefully I will find some time for it soon again.  
Writing this may put some pressure on myself to get back in earlier.

2021/02/11:

I decided to tackle CMDRECV_SaveGame and CMDRECV_LoadGame, very useful
for advanced mods since the normal versions don't even work that well
merely with "use maps settings".  
But obviously, it will be hard, probably impossible to completely hook
the "save" one, though the "load" one seems surprisingly shorter, so
might be easier.  
But even if I know I won't make a full hook, still need to study the
whole thing to know where I can add interactions, changes, and debug
that mess.

2021/02/04:

Actually, I wasn't done with the root of orders.  
In next version, a new function will be added there, notably
adding the handling of units within a bunker.  
Another change will be a hack (rather than a regular hook)
allowing to change the displayed portrait. May not be the
cleanest or easy to use solution, but still can be useful.  
And other things are worked on...

2020/12/29:

Finally done with things from the "roots of orders" with version 5.940.  
Things that may be seen as incomplete:
* I didn't hook `orders_LiftOff` and `orders_DroneLand` as they are code for
the alpha/beta flying version of the Zerg Drone, and may not be compatible
with the way things evolved later, so could malfunction/crash even if perfectly
hooked.
* I didn't hook `orders_WatchTarget`, seems to be an AI-related order, probably
not meaningful.
* I ignored the CTFCOP related orders.
* `orders_ComputerAI` would probably be deeply flawed as many things to use it
would require hooking more functions themselves requiring more hooks and so on,
and the whole thing would not be test-friendly, so didn't push my luck with this one.
* `orders_HarassMove` and `orders_AIPatrol` may be simpler to use, maybe, but still
the issue of testing.
* I didn't hook `orders_Neutral`, a weird function that seemed to turn the entire owner
of the neutral unit against a single autotarget
* I didn't hook `orders_InitPsiProvider`, **hooks\psi_field_util.cpp** provides the `addPsiField`
function that is similar enough (just lack "return to idle" actions (that vary a bit depending
on the code used) before returning.
* Some hooked functions may not be fully useful due to lack of deeper hooking (I think the
harvest functions split a lot).

Now next advancements will be in 2021, not sure what hooks I will have a look at next, there's
still plenty to do.