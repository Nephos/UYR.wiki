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
./uyr.py --image image --video video -m
```

- image is the key file to use
- video is the video with the message

It will ask for a secret.
The local file generated is valid (it will be a PNG in the current directory named like the image file in input).

It is not sure for now how it works but it seems to upload the image (``./uyr -t image.png``).

It should not work as twitter convert the image during the process, so the original steganographied bits should be lost.
~~Furthermore, twitter seems to convert png to jpe.~~

It is possible to recover a png file from twitter even if only a jpg version is presented.
The url of the jpg image can be modified (change the .jpg at the end of the url with .png).
But still it is not the same image.

md5|file 
---|---
ace6239738e11da0764133e67200c9b0 | steno.png
76b85d76f60bc059ae6099211fc57049 | downloaded.png

As expected, the downloaded file does not contain the message.
Twitter reformat the images uploaded, LSB technique seems totally inefficient in this case.



```
./uyr.py --video video --extract image
```

- image is the key (generated from the first command)
- video is the video with the message