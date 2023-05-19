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