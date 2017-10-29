# Setting a timeout for the entire script
As a fail safe, each script has a default timeout of 60 seconds. (note that a lot of commands such as `navigate` and `wait` also have their own timeouts)

```javascript
'Openrunner-Script: v1';
'Openrunner-Script-Timeout: 120s';
```

# Logging
The normal javascript logging functions can be used to help debug your script. You can find these messages in "Tools" -> "Web Developer" -> "Browser Console" (⌘⇧J).

```javascript
'Openrunner-Script: v1';
console.log('Hello!');
```