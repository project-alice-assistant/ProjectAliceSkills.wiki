We do create our decorators and more will be added with time. These decorators are avaible by importing core.commons.commons

### @deprecated
Marks a method as deprecated, automatically printing a warning if it is being used. Deprecation means the method used might disappear in a new coming version of Alice

### @online
Marks a method to be used only if connected to internet, replacing the method actions by Alice telling you that you need to be online to use that said function. Usefull if your function requires a punctual call to an online api such as weather. If your module constantly requires connectivity you can mark it as online only in the install file