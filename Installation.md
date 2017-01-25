# In the initial version of the project -- after update to opencv 3.1.0

## Dependencies

not documented in the project

- ``opencv2`` (``sudo pip2 install cv2wrap``)
- ``ffmpeg``
- ``numpy``

## Start

```
echo "My ugly message" | ./uyr.py --image image --video video -m
```

- image is the key file to use
- video is the video with the message


```
./uyr.py --video video --extract image
```

- image is the key (generated from the first command)
- video is the video with the message