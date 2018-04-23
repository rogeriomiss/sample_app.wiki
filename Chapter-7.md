# Exercises 7.1.1

1. Visit /about in your browser and use the debug information to determine the controller and action of the params hash.
```
--- !ruby/object:ActionController::Parameters
parameters: !ruby/hash:ActiveSupport::HashWithIndifferentAccess
  controller: static_pages
  action: about
permitted: false
```
2. In the Rails console, pull the first user out of the database and assign it to the variable user. What is the output of puts user.attributes.to_yaml? Compare this to using the y method via y user.attributes.
```
2.5.0 :007 > puts user.attributes.to_yaml
---
id: 2
name: rogerio
email: rogeriomiss@gmail.com
created_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: &1 2018-04-23 21:57:51.727905143 Z
  zone: &2 !ruby/object:ActiveSupport::TimeZone
    name: Etc/UTC
  time: *1
updated_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: *1
  zone: *2
  time: *1
password_digest: "$2a$10$WrUKDgNTFPS.pVLGvFZzq.GOETN0LbTP1n7fp5naIplPv6VHD0zQy"
 => nil
-------------------------------------------------------------------------------------
2.5.0 :008 > y user.attributes
---
id: 2
name: rogerio
email: rogeriomiss@gmail.com
created_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: &1 2018-04-23 21:57:51.727905143 Z
  zone: &2 !ruby/object:ActiveSupport::TimeZone
    name: Etc/UTC
  time: *1
updated_at: !ruby/object:ActiveSupport::TimeWithZone
  utc: *1
  zone: *2
  time: *1
password_digest: "$2a$10$WrUKDgNTFPS.pVLGvFZzq.GOETN0LbTP1n7fp5naIplPv6VHD0zQy"
 => nil 

>> it was observed that after execution of both commands, the result is the same
```
# Exercises 7.1.2
1. Using embedded Ruby, add the created_at and updated_at “magic column” attributes to the user show page from Listing 7.4.
```
added  <%= @user.created_at %>, <%= @user.updated_at %> in show view to display the data.
```
2. Using embedded Ruby, add Time.now to the user show page. What happens when you refresh the browser?
```
After adding Time.now, each page refresh updates the time
```
# Exercises 7.1.3
1. With the debugger in the show action as in Listing 7.6, hit /users/1. Use puts to display the value of the YAML form of the params hash. Hint: Refer to the relevant exercise in Section 7.1.1.1. How does it compare to the debug information shown by the debug method in the site template?
```
(byebug) puts user.attributes.to_yaml
*** NameError Exception: undefined local variable or method `user' for #<UsersController:0x00007f102f1040f0>
Did you mean?  @user

nil
(byebug) 
```
2. Put the debugger in the User new action and hit /users/new. What is the value of @user?
```
(byebug) (byebug) puts user.attributes.to_yaml
*** SyntaxError Exception: (byebug):1: syntax error, unexpected tIDENTIFIER, expecting end-of-input
(byebug) puts user.attributes.to_yaml
         ^~~~

nil
(byebug) *** NameError Exception: undefined local variable or method `user' for #<UsersController:0x00007f102f1040f0>
*** SyntaxError Exception: (byebug):1: syntax error, unexpected **arg
*** NameError Exception: undefi...
^~
(byebug):1: unterminated string meets end of file
...sController:0x00007f102f1040f0>
...                               ^

nil
```


