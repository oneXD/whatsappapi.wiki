# WhatsappAPI

A Whatsapp API writed in python

### Documentation

## SETUP

#### Start Whatsapp Web
> WhatsappAPI.setup(browser)
> Accepted Browser: chrome, firefox

## PAGE CONTROL

#### Wait Whatsapp Web Load
> WhatsappAPI.wait_page()

#### Close Page
> WhatsappAPI.close()

## SEND THINGS

### Find Contact
> WhatsappAPI.find_contact(contact)

#### Send Text Message
> WhatsappAPI.send_text_message(message)

#### Send Images
> WhatsappAPI.send_image(path)

#### Send Documents
> WhatsappAPI.send_document(path)

#### Take a shot using camera and send
> WhatsappAPI.take_shot()

#### Send a contact
> WhatsappAPI.send_contact(sendthiscontact)

## PROFILE CONTROL

#### Change Your Profile Name
> WhatsappAPI.change_profile_name(name)

#### Change Your Profile Picture
> WhatsappAPI.change_profile_picture(path)

#### Change Your Profile Description
> WhatsappAPI.change_profile_description(description)

## CONTACT CONTROL

#### Block A Contact
> WhatsappAPI.block_contact()

#### Unblock Contact
> WhatsappAPI.unblock_contact()

## OTHER THINGS

#### Create A Group
> WhatsappAPI.create_group(contactlist, groupname, imagepath)

#### Change Theme (Black, Gray or White)
> WhatsappAPI.change_theme(theme)




