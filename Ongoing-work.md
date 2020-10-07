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