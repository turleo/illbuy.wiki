# Websocket API description

[Basic description](BasicDescription)

## types


### get_lists

Sends current user's lists


### change_list

Change opened list and recirve updates of another list

#### arguments
##### id
Integer
another list id


### new

Command, that creates new list

#### arguments
##### name 
String
New list name


### new_item

Adds item to opened list

#### arguments
##### name
String

Item name


### toggle_item

Toggle item

#### arguments
##### id
Integer

Item id