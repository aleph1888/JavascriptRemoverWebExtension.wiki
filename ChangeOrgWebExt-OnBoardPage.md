See general overview on [[Change.org]].

This is building diary. Summer 2016.

Map
==============
![ChangeOrgWebExt map](https://raw.githubusercontent.com/aleph1888/JavascriptRemoverWebExtension/changedotorg/change.org-inpage-toolbar-ui/changeorgwebext_map.png)
[Source odg](https://github.com/aleph1888/JavascriptRemoverWebExtension/blob/changedotorg/change.org-inpage-toolbar-ui/changeorgwebext_map.odg).

[Help here] Current break holes
=====================

1) Change.org API demands "an authorization key" to sign any petition. This is given on async callback endpoint service. ***So, how can this Firefox Webextension provide a callback?***
See: [petitionGET(objSignatureData)](https://notabug.org/aleph/ChangeOrgWebExt/commit/7aac107a6599e0f7e3b5647783cceb0dbf479598). For now we are [followuping the request](https://github.com/vbuck/change-js-api/blob/master/examples/ChangeOrgApiPetition/getAuthorization.md#sending-a-follow-up-request).

Basic on WebExtensions applied to *ChangeOrgWebExt*
==============================

WebExtensions Port
-----------
A <code>Port</code> object provides a dedicated messaging channel between two specific endpoints.</p>

<p>You can use a <code>Port</code> to communicate:</p>

<ul>
 <li>within your extension (for example, between <a href="/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts">content scripts</a> running in a particular tab and your extension's <a href="/en-US/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#Background_scripts">background scripts</a>)</li>
 <li>with other extensions</li>
 <li>with web pages.</li>
</ul>

<p>You create a <code>Port</code> object by calling <a href="/en-US/docs/Mozilla/Add-ons/WebExtensions/API/Runtime/connect" title="Attempts to connect listeners within an extension (such as the background page), or other extensions. This is useful for content scripts connecting to their extension processes and extension communication."><code>runtime.connect()</code></a> or, if you are connecting to content scripts running in a tab, by calling <a href="/en-US/docs/Mozilla/Add-ons/WebExtensions/API/Tabs/connect" title="Connects to the content script(s) in the specified tab. The runtime.onConnect event is fired in each content script running in the specified tab for the current extension. For more details, see content script messaging."><code>tabs.connect()</code></a>.</p>
 You create a Port object by calling [runtime.connect()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/Runtime/connect) or, if you are connecting to content scripts running in a tab, by calling [tabs.connect()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/Tabs/connect). <p>The other end can listen for the new port using <a href="/en-US/docs/Mozilla/Add-ons/WebExtensions/API/Runtime/onConnect" title="Fired when a connection is made from either an extension process or a content script."><code>runtime.onConnect</code></a> for intra-extension ports, or <a href="/en-US/docs/Mozilla/Add-ons/WebExtensions/API/Runtime/onConnectExternal" title="Fired when a connection is made from another extension."><code>runtime.onConnectExternal</code></a> for extension-to-extension or page-to-extension ports.</p>

*ChangeOrgWebExt* - ChangeJS API
------------------------------
Just as commanded above, cloned [engine/change-js-api](https://notabug.org/aleph/ChangeOrgWebExt/src/changedotorg/change.org-inpage-toolbar-ui/engine/change-js-api). ***TODO: Could use it as ''git submodule''!***

*ChangeOrgWebExt* - Ports
-----------------------------
# Background
 [engine/background.js](https://notabug.org/aleph/ChangeOrgWebExt/src/changedotorg/change.org-inpage-toolbar-ui/engine/background.js)
## Actions provided:
### Load petition.
 **Input** *{signer data, petition url}* **Does**: *{API query to change.org server}* **Output** *{Authorization key for given petition, petition sign form data}*.
### Sign petition.
 **Input** *{signer authorization key for given petition, petition id}*

# Load Bar UI Content
 [engine/contentscript](https://notabug.org/aleph/ChangeOrgWebExt/src/changedotorg/change.org-inpage-toolbar-ui/engine/contentscript.js)
 [loadbar/ui.html](https://notabug.org/aleph/ChangeOrgWebExt/src/changedotorg/change.org-inpage-toolbar-ui/loadbar/ui.html)
## Actions provided:
[loadbar/ui.js](https://notabug.org/aleph/ChangeOrgWebExt/src/changedotorg/change.org-inpage-toolbar-ui/loadbar/ui.js)
### Load petition form.
 **Input** *{Signer data form, petition url, submit button}*
### Sign petition form. 
**Input** *{signer authorization key, petition signin form, submit}*

# Port transmision sequence
## User shows...
... **ChangeOrgWebExt Load Bar** (A) by clicking on **browser toolbar button** (B).
## User fills...
... **petition load form** (C) and *submits* (1).
## **Background** (D) receives... 
... *order to load petition* (2). *Swipes to API Change.org server* (2.1) and messages **contentscript** (E) with *petition signin form data* (2.2) and proper *authorization key* (2.2).
## User gets...
... data on **petition sign form** (F). Submits *signin order* (3).
## **Background** receives...
... *order to sign petition* (4). Swipes to API Change.org server and messages **contentscript** to *reset the forms* (5) and notify commit.

THINGS AND MODULES
===============
- **ChangeOrgWebExt Load Bar** (A)
- **browser toolbar button** (B)
- **petition load form** (C) 
- **background** (D) 
- **contentscript** (E) 
- **petition sign form** (F) 

ACTIONS & PROCESS DATA
===========
- submits (1)
- *order to load petition* (2) 
- swipes to API Change.org server (2.1)
- *petition signin form data* (2.2)
- *authorization key* (2.2)
- submits *signin order* (3)
- *order to sign petition* (4) 
- swipes to API Change.org server and messages **contentscript** to *reset the forms* and notify commit.(5)