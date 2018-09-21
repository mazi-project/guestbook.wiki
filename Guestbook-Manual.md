This is the detailed documentation for the administration of the Guestbook application. This represents the latest version of the Guestbook application documentation. Periodic snapshots of this document are frozen and copied into the releases of the MAZI toolkit (see http://nitlab.inf.uth.gr/mazi-img/mazizone-latest.zip and https://github.com/mazi-project/guides/wiki/Version-History). 

Please also refer to the MAZI Zone admin manual for configurations related to the networking settings, like changing the visible SSID to enable local installations to broadcast a custom network name when users search for available networks.

## Administration Guide

### To moderate posted content
Go to **local.mazizone.eu:8081/#admin** (username: admin password: mazizone), where you can delete any submission that is inappropriate.

### Alternative views of content
As well as standard web browser presentation of content, GuestBook supports two other views of content

**Slideshow view:** http://portal.mazizone.eu:8081/#projection *

**Tablet view:** http://portal.mazizone.eu:8081/#tablet *

* all links work when you are connected to your MAZI Zone.

## Exporting content from Guestbook:

In order to enable data analysis, or adding to another guestbook, or another form of download ("show me all the posts for the last month"), you can export all the posts from the Guestbook application of your MAZI Zone using the following link, when connected to a MAZI Zone: http://portal.mazizone.eu/admin_snapshot

## Known bugs and feature requests:

See: https://github.com/mazi-project/mazi-board/issues and please feel free to contribute.

## Advanced editing
Basic editing of the Guestbook interface can be carried out through the MAZIzone admin interface, via the Applications page. If you wish to manually edit the interface in more details, you can do this via ssh and sftp.
To change the look and feel of the interface pages, edit
**/var/www/html/mazi-board/src/www/js/templates/header_tmpl.html** and 
**/var/www/html/mazi-board/src/www/js/templates/submission_input_tmpl.html**
Other templates can be found in this folder.



## Under development features

- (this section to be filled in)


## THE FOLLOWING GUIDELINES ARE DEPRECATED
You can still follow the next sections, but for your convenience since version 2 of the toolkit, you can configure all the following through the administrator interface here http://portal.mazizone.eu/admin_guestbook.

**SSH credentials:** ssh pi@portal.mazizone.eu, password: mazizone  

### Tags

When contributing a post, users are offered predefined tag boxes to select to give profile information. These can be edited by the administrator. In order to change tags, open the config.js file, which is held here: 
**/var/www/html/mazi-board/src/www/js/config.js**
You can remove or edit a tag as you wish in this code line


      tags: ['Tag1', 'Tag2', 'Tag3', 'Tag4']
                  

### Background Image

In order to change the background image, save the image you want in the following path: 
**/var/www/html/mazi-board/src/www/images**
Replace the DSI.jpg of the following code, with the name of your image.
You can find the code in the following path: 
**/var/www/html/mazi-board/src/www/js/templates/header_tmpl.html**

                    
                   <div class="header-bar"></div>
                   <div class="header-image column"><img src="images/DSI.jpg"></div>
                    
Alternatively, you could just replace the file "header-img.png" with the new image file. If you have a hybrid letterbox, in the same folder you can also replace the "logo" image by replacing the file "logo.png" in the same repository.               


## Appearance and input

You can further modify the appearance of the GuestBook manually by editing the various templates here: 
**/var/www/html/mazi-board/src/www/js/templates/**



### Admin Password

In order to change the admin password, open the config.js file ,which takes place in this path: 
**/var/www/html/mazi-board/src/node/config.js**,
and then fill the authPassword with the password you like.

                    
                      /* AUTH DATA */
                        authName: 'admin',
                        authPassword: 'password',
                    
                  

### Message

In order to change the message, open the submission_input_tmpl.html file , which takes place in this path: 
**/var/www/html/mazi-board/src/www/js/templates/submission_input_tmpl.html**,
and then change the message (i.e., "Click here to join the Guest Book" ...) with the message you wish to be displayed. 


### Setting upload size of files and formats

To customise the file upload size and file formats allowed,
edit the following file:

**/var/www/html/mazi-board/src/node/config.js**

By default, the maximum file upload size is 1024 x 1024 x 2 bytes (2 Mb). The following file types are allowed: 'image/jpg','image/jpeg','image/png','image/gif'




### Changing font colours

The main css is available at: **/var/www/html/mazi-board/src/www/css/**


### Saving the content of a MAZI Zone deployment

If you want to record the input of a specific MAZI Zone deployment for future use or archiving, and until the corresponding admin function is properly implemented, you can copy the folder "/var/www/html/mazi-board/src/files/" to another folder (e.g., "cp -r ./files files_[date]_[place]"). This new folder can be compressed and transferred to a local storage.