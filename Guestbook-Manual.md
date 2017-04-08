This is the detailed documentation for the administration of the mazi-board application. Please refer to the MAZI Zone admin manual for configurations related to the networking settings, like changing visible SSID to enable local installation to broadcast custom name when users search for available networks, and other settings.

Expected level of expertise: Competent at working on the command line. The credentials are: ssh pi@local.mazizone.eu, password: mazizone  


## Administration Guide

To moderate the content, you go to local.mazizone.eu:8081/#admin
(username: admin password: mazizone), where you can delete any submission that is inappropriate.

For slideshow local.mazizone.eu:8081/#projection


## Appearance and input

You can modify the appearance of the GuestBook


### Tags

In order to change tags, open the config.js file, which takes place in this path: /var/www/html/mazi-board/src/www/js/config.js
You can remove or edit a tag as you wish in this code line


      tags: ['Artist', 'Activist', 'Male', 'Female', 'Student', 'Professor', 'DSIMaker', 'PolicyMaker']
                  

### Background Image

In order to change the background image, save the image you want in the following path: /var/www/html/mazi-board/src/www/images
Replace the DSI.jpg of the following code, with the name of your image.
You can find the code in the following path: /var/www/html/mazi-board/src/www/js/templates/header_tmpl.html

                    
                   <div class="header-bar"></div>
                   <div class="header-image column"><img src="images/DSI.jpg"></div>
                    
Alternatively, you could just replace the file "header-img.png" with the new image file. If you have a hybrid letterbox, in the same folder you can also replace the "logo" image by replacing the file "logo.png" in the same repository.               

### Admin Password

In order to change the admin password, open the config.js file ,which takes place in this path: /var/www/html/mazi-board/src/node/config.js,
and then fill the authPassword with the password you like.

                    
                      /* AUTH DATA */
                        authName: 'admin',
                        authPassword: 'password',
                    
                  

### Message

In order to change the message, open the submission_input_tmpl.html file , which takes place in this path: /var/www/html/mazi-board/src/www/js/templates/submission_input_tmpl.html,
and then change the message (Click here to join the Guest Book...) with the message you wish to be displayed. 


### Setting upload size of files and formats

To customise file upload size and file formats,
edit the following file:

/var/www/html/mazi-board/src/node/config.js


### Changing font colours

To enable localisation of look-and-feel


### Changing text in submission forms

To enable localisation of look-and-feel





## Known bugs and feature requests:

See: https://github.com/mazi-project/mazi-board/issues and please feel free to contribute.


## Under development features

- Exporting content from Guestbook: to enable data analysis, or adding to another guestbook, or another form of download ("show me all the posts for the last month")


