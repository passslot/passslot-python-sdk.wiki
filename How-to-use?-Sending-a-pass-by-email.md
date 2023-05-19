## Sending a pass by email:

Emailing a Passport refers to the process of sending a created Passport to an email address to allow the recipient to access and use the Passport.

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

