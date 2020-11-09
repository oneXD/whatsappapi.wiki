# whatsapp

A Whatsapp API writed in python

### Documentation

## SETUP

#### Start Whatsapp Web
> whatsapp.setup(browser, headlessmode)
> Accepted Browsers: chrome, firefox
> Accepted Browsers in headless mode: chrome

## PAGE CONTROL

#### Wait Whatsapp Web Load
> whatsapp.wait_page()

#### Close Page
> whatsapp.close()

## SEND THINGS

### Find Contact
> whatsapp.find_contact(contact)

#### Send Text Message
> whatsapp.send_text_message(message)

#### Send Images
> whatsapp.send_image(path)

#### Send Documents
> whatsapp.send_document(path)

#### Take a shot using camera and send
> whatsapp.take_shot()

#### Send a contact
> whatsapp.send_contact(sendthiscontact)

## PROFILE CONTROL

#### Change Your Profile Name
> whatsapp.change_profile_name(name)

#### Change Your Profile Picture
> whatsapp.change_profile_picture(path)

#### Change Your Profile Description
> whatsapp.change_profile_description(description)

## CONTACT CONTROL

#### Block A Contact
> whatsapp.block_contact()

#### Unblock Contact
> whatsapp.unblock_contact()

## OTHER THINGS

#### Create A Group
> whatsapp.create_group(contactlist, groupname, imagepath)

#### Change Theme (Black, Gray or White)
> whatsapp.change_theme(theme)




