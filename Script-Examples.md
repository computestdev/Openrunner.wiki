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

# Transactions
A transaction block is used in a script to record a single "stopwatch" measurement. After a script run, each transaction reports a start time and a duration. The script commands that are placed within a transaction block effect the duration of that transaction. A transaction might also report an error (when one of the script commands fails). 

Each transaction must be assigned an unique identification string (for example, these unique ID's could be used to store all of the measurements in a database). This ID should usually not be changed if you update your script, unless the body of your transaction has been changed so much that it could be considered a different kind of measurement. Instead, a `title` may optionally be set and continuously modified. Reporting tools that integrate with Openrunner should use the `id` to store measurements in their databases and use the `title` to represent the transaction to the end-user.

```javascript
'Openrunner-Script: v1';
const tabs = await include('tabs');
await include('wait');
const tab = await tabs.create();

// In this example, "HomePage" is the transaction ID
await transaction('HomePage', async t => {
    t.title = '00 Open the home page';
    await tab.navigate('http://computest.nl/', {timeout: '10s'});
    await tab.wait(async () => {
        await wait.documentComplete()
                  .selector('#layerslider_1 p.slider-text')
                  .isDisplayed();
    });
});
```