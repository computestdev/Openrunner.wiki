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

The result of all transactions end up in the script result json document.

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

# Tabs
The "tabs" module is used to create new tabs, to navigate them to an URL, to run scripts within the tab and to wait until the content of a tab has reached a certain condition.

```javascript
'Openrunner-Script: v1';
const tabs = await include('tabs');
await include('wait');

// Create a new tab (another tab may be created by calling this function a 
// second time)
const tab = await tabs.create();

// Navigate the tab to the given URL, as if a user entered something in the 
// address bar. This function will wait until the HTML begins to load, if 
// this takes longer than 10 seconds, an error is thrown. (the default 
// timeout is 30s) 
await tab.navigate('http://computest.nl/', {timeout: '10s'});

// Run the given function within the content of the tab and wait until the 
// function is done. Note: if the tab navigates to a new page before the 
// function is done, an error will be thrown
await tab.run(async () => {
    console.log('The url is:', document.location.href)
});

// Run the given function within the content of the tab and wait until the
// function is done. However if the tab navigates to a new page before the
// function is done, execute the function again on the new page.
// `tab.wait()` (instead of `tab.run()`) is recommended when you are 
// waiting for a DOM element to be present because any redirects performed
// by the web page will be handled transparently
await tab.wait(async () => {
    await wait.selector('.cookieConsentButton');
});

// Run the given function within the content of the tab and wait until the 
// tab has navigated to a different page.
// This function is useful if you are clicking on a regular link and you 
// would like to wait until the next page is starting to load
await tab.waitForNewPage(async () => {
    const button = await wait.selector('.cookieConsentButton');
    button.click();
});

// It is also possible to pass data to your function:
await tab.run(async ({foo}) => {
    console.log('foo is:', foo);
}, {foo: 'bar baz'});

// Or, to return data from your function:
const bodyClass = await tab.run(async () => {
    return document.body.className;
});
console.log('body class is', bodyClass);
```

# Assertions
The chaijs library is included to perform assertions with.
The [_expect_](http://chaijs.com/api/bdd/) and [_assert_](http://chaijs.com/api/assert/) styles are available. A few useful plugins are also included: [chai-subset](http://chaijs.com/plugins/chai-subset/), [chai-arrays](chaijs.com/plugins/chai-arrays/), [chai-dom](http://chaijs.com/plugins/chai-dom/).

```javascript
'Openrunner-Script: v1';
const tabs = await include('tabs');
await include('wait');
const assert = await include('assert'); // http://chaijs.com/api/assert/

assert.deepEqual({foo: 123}, {foo: 123});

const tab = await tabs.create();
await tab.navigate('http://computest.nl/', {timeout: '10s'});
await tab.wait(async () => {
    await wait.documentComplete();
    assert.include(document.body.textContent, 'performance');
});
```

```javascript
'Openrunner-Script: v1';
const tabs = await include('tabs');
await include('wait');
const expect = await include('expect'); // http://chaijs.com/api/bdd/

expect({foo: 123}).to.deep.equal({foo: 123});

const tab = await tabs.create();
await tab.navigate('http://computest.nl/', {timeout: '10s'});
await tab.wait(async () => {
    await wait.documentComplete();
    expect(document.body.textContent).to.include('performance');
});
```

# Events
During a script run, all sorts of events about the script itself and the page are logged. These events end up in the script result json. All events have a name, begin time, end time and meta data.
Examples of events include: performed script commands, http requests, document ready state progression, slow render frames.
Many events are not logged by default. A special module has to be activated first

## contentEvents
If this module is enabled various events generated by the "content" (the web page) are logged. For now only the following events are logged:
* document readyState progression (navigation start, interactive, complete)
* Slow animation frames, these events usually indicate that the rendering is blocked by slow javascript code on the web page
Other events from content will be added in future releases

```javascript
'Openrunner-Script: v1';
await include('contentEvents');
// ...
```

## httpEvents
If this module is enabled, all http requests generated by the web page are logged.
Note that the current implementation is not yet entirely accurate because of a missing feature in firefox, see [Issue #3](https://github.com/computestdev/Openrunner/issues/3).

```javascript
'Openrunner-Script: v1';
await include('httpEvents');
// ...
```

## screenshot 
If this module is enabled, a screenshot will be taken if the script run stops because of an error. It also lets you take screenshots manually.

```javascript
'Openrunner-Script: v1';
const tabs = await include('tabs');
await include('wait');
const screenshot = await include('screenshot');

const tab = await tabs.create();
await tab.navigate('http://computest.nl/', {timeout: '10s'});
await tab.wait(async () => {
    await wait.documentComplete();
});
await screenshot.take('A comment describing my pretty screenshot');
```

# Wait
The "wait" module lets you wait for various conditions on the web page, such as the loading state of the web page, the presence or absence of DOM elements/attributes, the loading of images, etc.

When using this module you construct a wait "expression", which consists of various actions chained together. The script run (and your transaction) is paused until all the actions have been completed.

A complex example:
```javascript
'Openrunner-Script: v1';
const tabs = await include('tabs');
await include('wait');

const tab = await tabs.create();
await tab.navigate('http://computest.nl/', {timeout: '10s'});

await transaction('HomePage', async t => {
    await tab.wait(async () => {
        // 1. wait until document has a readyState of "complete" (All 
        // synchronous resources of the HTML document have been loaded)
        // 2. Wait for the given CSS Selector to return a result
        // 3. Wait for the result from step 2 to contain the given text
        // 4. Wait for the result from step 2 to be displayed on the screen
        await wait.timeout('10s')
            .documentComplete()            
            .selector('#layerslider_1 p.slider-text')
            .containsText('Hoe snel zijn je systemen')
            .isDisplayed();
    });
});
```