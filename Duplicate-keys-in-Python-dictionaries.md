I'm writing this because I find that this issue is not explicitly highlighted to any significant degree (at least, not to my satisfaction). When working on an exercise that required a dictionary, I couldn't figure out why my dictionary wasn't working. It took quite a lot of researching to finally realize the problem was that I had duplicate keys. 

I hope to spell this out in a way that other beginners will find helpful. I also suggest reading this [explainer](https://www.afterhoursprogramming.com/tutorial/python/dictionaries/) on Python dictionaries.

_How do duplicate keys work (or not work) in Python?_

Example:
dictionary1 = {'A':3, 'B':2, 'A':4}

What's the problem? Python does not support duplicate keys. As a result, the first 'A' value, 3, will be overwritten by the second 'A' value, 4.

In the example I gave, this seems fine. It makes sense. Why would you have two different keys named 'A'? The reason I want to highlight it is that in some circumstances, it can catch you off guard. When you try to apply real world situations, you may think you need a dictionary and duplicate keys might make sense. But they just won't work.

_How I figured it out_

In working on a kata on Code Wars, I made a dictionary with the keys represented by X's. For example, {'XXX':3, 'X':1, 'XXX':5}. Each 'X' represents a person in a room. The integers represent the number of chairs in each room.

In this light, it makes total sense to see two keys, 'XXX', with two different values. In your mind, these are two different rooms and, logically, there might be three people in one room and three people in another room. Each room might have a different number of chairs. 

But this is Python and that just won't work. NO DUPLICATE KEYS ALLOWED!

You must remember that Python dictionaries are associative (i.e. the keys are associated with unique values) and not positional (i.e. indexed) as with lists. If you have a need for duplicate keys, then I suggest you try something other than a dictionary or try forming your dictionary differently.

