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
