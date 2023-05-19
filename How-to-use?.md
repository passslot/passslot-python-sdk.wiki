## Basic knowledge about PassSlot Python SDK Library:

The [example.py](https://github.com/passslot/passslot-python-sdk/blob/master/example.py) is a good place to start.
The minimal you'll need to have is:
```python
import passslot    
engine = passslot.PassSlot.start('<YOUR APP KEY>')   
pspass = engine.create_pass_from_template(<Template ID>)  
print(pspass.url)
```

(Assuming you have already setup a template that does not require any values)

***

## Download a pass:

Downloading a pass refers to the process of fetching a created pass from the PassSlot API and storing it locally. The downloaded pass can be opened and viewed in appropriate applications.

```python
import passslot

appKey = '<YOUR APP KEY>'
passTemplateId = '<TEMPLATE ID>'

values = {
          'name': 'John',
          'Level': 'Platinum',
          'Balance': 20.50
}

images = {
          'thumbnail': open('thumbnail.png', 'rb')   
}


try:
    engine = passslot.PassSlot.start(appKey)
    pspass = engine.create_pass_from_template(passTemplateId, values, images)
    
    # Download the generated pass
    downloaded_pass = pspass.download()
    
    # Save the downloaded pass to a file
    with open('downloaded_pass.pkpass', 'wb') as file:
    file.write(downloaded_pass)

    
except passslot.PassSlotException as e:
    print('Something went wrong:')
    print(e)
```


***

## Sending a pass by email:

Emailing a Passport refers to the process of sending a created Passport to an email address to allow the recipient to access and use the Passport.




users

```python
import passslot

appKey = '<YOUR APP KEY>'
passTemplateId = '<TEMPLATE ID>'

values = {
          'name': 'John',
          'Level': 'Platinum',
          'Balance': 20.50
}

images = {
          'thumbnail': open('thumbnail.png', 'rb')   
}


try:
    engine = passslot.PassSlot.start(appKey)
    pspass = engine.create_pass_from_template(passTemplateId, values, images)
    
    # Email the pass
    recipient_email = 'john@example.com'
    pass_slot.email_pass(pspass, recipient_email)

except passslot.PassSlotException as e:
    print('Something went wrong:')
    print(e)
```



***

## Updating a Pass:

Updating a passport refers to the process of changing the information or values of an existing passport to update it with new data.

```python
import passslot

appKey = '<YOUR APP KEY>'
passTemplateId = '<TEMPLATE ID>'

values = {
          'name': 'John',
          'Level': 'Platinum',
          'Balance': 20.50
}

images = {
          'thumbnail': open('thumbnail.png', 'rb')   
}


try:
    engine = passslot.PassSlot.start(appKey)
    pspass = engine.create_pass_from_template(passTemplateId, values, images)
    
    # Update the pass with new stats
    updated_values = {'name': 'Jane Smith', 'member_id': '987654'}
    pspass.update_pass_values(updated_values)

except passslot.PassSlotException as e:
    print('Something went wrong:')
    print(e)
```