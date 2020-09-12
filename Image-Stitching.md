<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>

# Image Stitching Engine

I used Microsoft Image Composite Editor (ICE) since it does panoromic stitching work very well. The ICE engine does not have an available SDK that I could use so I had to use the GUI application and create a python script using the application's hot keys. Unfortunately, I no longer have the script files for the sequence of hotkeys to assemble all images from a directory. However, it is not hard to make using the Pynput module.


<img width=50% src="https://github.com/gitUmaru/Pathomatic/blob/master/README_images/VOA-718U-001.png?raw=true" />

**Figure 7.** Example of digitally reconstruct portion of slide using ICE

Additionally, I had an email event listener that would trigger the python script on receipt of an email. It uses simple network protocols like IMAP4 so it should also not be too hard to recreate. 

Moreover, the script would trigger Firebase script code to run which downloads the files from firebase, prompts them to be stitched, and uploads the stitched image on firebase storage. Refer below for more information on that



# Firebase API for downloading images
### Installation
`pip install firebase`
### Python Version
Firebase was written for python 3 and above and will not work correctly with python 2.

### Add Firebase to your Application
Your Google's Firebase configuration data can be found on Firebase > Settings > Project Settings Scroll to bottom > Add to web app > config

For use with only user based authentication we can create the following configuration:

`from firebase import Firebase`
```python
config = {
  "apiKey": "apiKey",
  "authDomain": "projectId.firebaseapp.com",
  "databaseURL": "https://databaseName.firebaseio.com",
  "storageBucket": "projectId.appspot.com"
}

firebase = Firebase(config)
```
Adding a service account will authenticate as an admin by default for all database queries, check out the Authentication documentation for how to authenticate users.

### Storage
The storage service allows you to upload images to Firebase.

You first need to initialise your storage object:

`storage = firebase.storage()`
### child
Just like with the Database service, you can build paths to your data with the Storage service.

storage.child("images/example.jpg")
### put
The put method takes the path to the local file and an optional user token.
```python
storage = firebase.storage()

# as admin
storage.child("images/example.jpg").put("example2.jpg")
```
# as user
storage.child("images/example.jpg").put("example2.jpg", user['idToken'])

### download
The download method takes the path to the saved database file and the name you want the downloaded file to have.
```python
storage.child("images/example.jpg").download("downloaded.jpg")
get_url
The get_url method takes the path to the saved database file and returns the storage url.

storage.child("images/example.jpg").get_url()
```
```shell
>> https://firebasestorage.googleapis.com/v0/b/storage-url.appspot.com/o/images%2Fexample.jpg?alt=media
```
I hope this helps. Read full docs: https://pypi.org/project/firebase