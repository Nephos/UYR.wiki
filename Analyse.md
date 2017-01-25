# Hide information with video+image


[UYRStepic.py:92](https://github.com/Nephos/UYR/blob/master/uyr/UYRStepic.py#L92)
```python
    found = False #infinite loop here
    for msgChar in msgList:
        while not(found):
            found = foundChar(msgChar, c)
            c = (c+1) % count
        found = False
# ....
###########################################################################################
# Function to search for char in frame
###########################################################################################
def foundChar(msgC, Fnum):
# ....
```

It looks like if it create a index of char based on the video, as foundChar searches for a char in a specific frame and the foundChar call is inside a loop.