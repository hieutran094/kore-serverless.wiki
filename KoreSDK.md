# KoreSDK note list

## 1. Add autocomplete template to input message:
### 1.1 In web koresdk
 - Open file `chatWindow.js`
 - Add new `prototype` to chatWindow object like below:
```
/** stop autocomplete  */
chatWindow.prototype.stopAutocomplete = function () {
    var me = this
    if (me.isInputAutocomplete) {
        me.isInputAutocomplete = false
        $('.chatInputBox').autocomplete('destroy')
        $('.chatInputBox').removeClass('isInputAutocomplete')
    }
}
/** start autocomplete  */
chatWindow.prototype.startAutocomplete = function () {
    var me = this
    me.isInputAutocomplete = true
    $('.chatInputBox').addClass('algoliaAutocomplete')
    chatWindow.prototype.startAutocomplete = function () {
        var me = this
        me.isInputAutocomplete = true
        $('.chatInputBox').addClass('algoliaAutocomplete')
        $('.isInputAutocomplete').autocomplete({
            source: function (request, response) { // simple can using array to provide source like: source: ['Item A', 'Item B']
                $.ajax({ // using ajax to call HTTP request
                    url: 'URL to get Items',
                    dataType: 'jsonp',
                    data: {
                        term: request.term
                    },
                    success: function (data) {
                        response(data)
                    }
                })
            },
            position: { collision: 'flip' }
        })
    }
}

```
 - Handle autocomplete message on `chatWindow.prototype.renderMessage`  and start autocomplete if `template_type == "auto_complete_location"`:
```
 /**check auto_complete_location search */
 else if (msgData.message[0] && msgData.message[0].component && msgData.message[0].component.payload && msgData.message[0].component.payload.template_type == "auto_complete_location") {
    messageHtml = $(me.getChatTemplate("templatebutton")).tmpl({
        'msgData': msgData,
        'helpers': helpers,
        'extension': extension
    });
    if(!msgData.fromHistory) { // ignore old messages
        me.startAutocomplete (); //start mount autocomplete element
    }
}
``` 
 - Stop autocomplete after send message, add to `chatWindow.prototype.bindEvents` -> `_chatContainer.off('keydown', '.chatInputBox').on('keydown', '.chatInputBox', function (event) {` -> inside this code block `if (event.keyCode === 13) {`:
```
/** stop autocomplete */
if(me.isInputAutocomplete){
    me.stopAutocomplete (); 
}
```
### 1.2 In kore platform
 - Print advanced message to start autocomplete:
```
var message = {
    "type": "template",
    "payload": {
        "text": "We are start autocomplete.",
        "template_type": "auto_complete_location",
    }
};
print(JSON.stringify(message));

```
That all!

