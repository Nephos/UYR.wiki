# In the initial version of the project -- after update to opencv 3.1.0

## Dependencies

not documented in the project

- ``opencv2`` (``sudo pip2 install cv2wrap``)
- ``ffmpeg``
- ``numpy``
- ``python-twitter``

## Configuration

### Twitter

Go to [twitter dev](https://apps.twitter.com/app/new) and setup a new app. It it possible from there to create the required tokens and put them in the .init file.

## Start

```
./uyr.py --image image --video video -m -t image
```

- image is the key file to use
- video is the video with the message

It will ask for a secret and the tweet text.
It is not sure for now how it works but it seems to upload the image (``-t image``).
It should not work as twitter convert the image during the process, so the original steganographied bits should be lost.
If ``-t image`` is not specified, it will not upload the image. The local file created is valid and the message can be extracted.


```
./uyr.py --video video --extract image
```

- image is the key (generated from the first command)
- video is the video with the message