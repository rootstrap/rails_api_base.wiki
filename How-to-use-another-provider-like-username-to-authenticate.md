Add a method provider in `SessionsController` (and any other devise controller that you might need):
```
def provider
  'username'
end
```