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
