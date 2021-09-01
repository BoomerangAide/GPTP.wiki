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

2020/10/07:

Version 5.930 released, with harvest orders, burrow orders, and more.    
Will still go around the possible orders before going back to other stuff.    
I'm a bit concerned over needing something significant to justify getting into
version 6 and above, I'm further from that than expected.

2020/09/17:

Still working on stuff related to the "roots of orders" after an update that brought some things.    
After the "interceptor return to carrier" order, and the larva order "what make the larva roam around and die off creep",
I'm currently in the Harvest orders, but those seems to have some complexity, will take more time, possibly even enough
to justify making an update once whatever is done is done with those.    
**Note**: keeping the previous entry for now, probably will delete it (and others if there are more) once I'm done with
the "roots of orders" and there isn't a link between entries anymore.

2020/08/21:

I've worked on the "roots of orders" functions.The pair of functions of the corresponding hook define what an unit do depending on its **mainOrderId** and **secondaryOrderId**.  
This is something I wanted to do a long time ago, because it was the only way to get an infestation to work on Protoss buildings (because if they are unpowered, they can't run an infestation order, so nothing happen).  
While that pair of functions doesn't have that much potential through being edited, it effectively identify ALL orders functions, including those that I had no references of (especially basic move orders, orders related to burrowing, and others).  
Now that the roots have been dealt with, my ongoing activity is to add various orders around hook/orders existing or not existing hooks.  
At the time I'm writing this, I'm on the attack functions of scarabs and interceptors, but many more things (I've not made a list) are still to do before an update.