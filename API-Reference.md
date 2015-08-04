###RPC Index###

##AddCommand##

Adds a Command to the application's Command Menu.
A Command will be added to the end of the list of elements in the Command Menu under the following conditions:
-	When a Command is added with no MenuParams value provided
- When a MenuParams value is provided with a MenuParam.position value greater than or equal to the number of menu items currently defined in the menu specified by the MenuParam.parentID value

The set of choices which the application builds using AddCommand can be a mixture of:
- Choices having only VR synonym definitions, but no MenuParams definitions
- Choices having only MenuParams definitions, but no VR synonym definitions
- Choices having both MenuParams and VR synonym definitions

When a user initiates an interaction, the user may choose from whatever choices are defined at that moment. It is up to the application to ensure that all appropriate choices are defined before the user initiates an interaction.

**Note:**  _A consequence of this is that it is possible for the application to be in the middle of adding commands (or submenu items) when the user presses the PTT or Menu button and only the commands added up to that moment will be available for the user to choose from (either by VR or Menu). It is possible in this situation for the user to not have had all intended options available when they started the interaction. The application will receive an OnHMIStatus with a SystemContext value of VRSESSION or MENU indicating that such a user-initiated interaction has begun. The application can make use of this notification to know that, if it is still building a Command Menu using AddCommand/AddSubMenu, the results of the interaction should be discarded. This approach is necessary because there is no way to "cancel" an interaction in progress (neither a user initiated interaction, nor an app-initiated interaction)._

**Note:** _smartdevicelink™ batches together AddCommand and AddSubMenu requests before making them available for selection by the user via PTT or the menu. The end of a batch of successive AddCommand/AddSubMenu requests is defined as 500 milliseconds passing with no further AddCommand/AddSubMenu requests arriving at SDL®. When the batch of requests has ended, SDL® then prepares these commands for use by the user. A command should be available for use 1 second after the end of the batch in which that command was added (timing based batch size)._

**Note:** Commands should be “grouped” by using position id. If you are planning to create child commands of a parent command to keep the commands grouped together. Add the commands to the top level menu (basically the root); you can pass in a 0 for the parentID. If you would like to add the commands to a submenu, then the submenuID is passed in for the parentID.

The position ID can be used to sort the commands in the menu. However, the logic isn't always straightforward. The position is relative to the commands that are currently in existence. However, once commands are added, they drop the Position parameter and the sync hardware just tracks their sequential order.

For example: send add: command1, Position 5 send add: command2, Position 10 send add: command3, Position 20

Results in on tdk: command1, command2, command3

If you then followed up with: send add: command4, Position 1

You get the following result on the TDK: command1, command4, command2, command3


There are a few other noteworthy consequences of MenuParams for a given command:
- Commands that do not have vrCommands associated with them will not be accessible by voice commands (when the user hits push-to-talk).
- Commands that do not have menuParams associated with them will not be accessible through the HMI application menu

###HMI Status Requirements###
HMILevel needs to be FULL, LIMITED, or BACKGROUND.

##Request##

<b>Parameter List</b>
<table border="1" rules="all">
 <tr>
   <th>Param Name</th>
   <th>Type</th>
   <th>Description</th>
              <th> Req.</th>
   <th>Notes</th>
   <th>Version Available</th>
 </tr>
 <tr>
   <td>cmdID</td>
   <td> Integer</td>
   <td>unique ID of the command to add</td>
              <td>Y</td>
   <td> minvalue:0<br>maxvalue:2000000000</td>
   <td>SmartDeviceLink 1.0</td>
 </tr>
 <tr>
   <td>menuParams</td>
   <td>ButtonName</td>
   <td>Name of the button to unsubscribe.</td>
              <td>Y</td>
   <td></td>
   <td>SmartDeviceLink 1.0</td>
 </tr>
 <tr>
   <td>vrCommands</td>
   <td>String</td>
   <td>An array of strings to be used as VR synonyms for this command.<br>    	If this array is provided, it may not be empty.</td>
              <td>N</td>
   <td>minsize:1<br> maxsize:100</td>
   <td>SmartDeviceLink 1.0</td>
 </tr>
 <tr>
   <td>cmdIcon</td>
   <td>Image</td>
   <td>Image struct determining whether static or dynamic icon.<br>If omitted on supported displays, no (or the default if applicable) icon shall be displayed.</td>
              <td>N</td>
   <td></td>
   <td>SmartDeviceLink 1.0</td>
 </tr>
</table>

###Response###

Indicates that the corresponding request has failed or succeeded, if the response returns with a SUCCESS result code, this means a command was added to the Command Menu successfully.

Non-default Result Codes:

    - SUCCESS
    - INVALID_DATA
    - OUT_OF_MEMORY
    - TOO_MANY_PENDING_REQUESTS
    - APPLICATION_NOT_REGISTERED
    - GENERIC_ERROR
    - REJECTED
    - INVALID_ID
    - DUPLICATE_NAME
    - UNSUPPORTED_RESOURCE
    - DISALLOWED

###Related Operations###
- DeleteCommand
- AddSubMenu
- DeleteSubMenu

###Example Function Call###
```java
commandReq = RPCRequestFactory.buildAddCommand(100, "Skip", new Vector<String>(Arrays.asList(new String[] {"Skip"})), autoIncCorrID++);
_sdlProxy.sendRPCRequest(commandReq);
```
###AddSubMenu###
Adds a SubMenu to the Command Menu (See the Programming Guide for a discussion of Command Menu). A SubMenu can only be added to the Top Level Menu (i.e. a SubMenu cannot be added to a SubMenu), and may only contain commands as children.
For a discussion of conflict with user-initiated interaction, see AddCommand.
###HMI Status Requirements###
HMILevel needs to be FULL, LIMITED, or BACKGROUND.
###Request###
<b>Parameter List</b>
<table border="1" rules="all">
   <tr>
     <th>Param Name</th>
     <th>Type</th>
   <th>Description</th>
               <th> Req.</th>
     <th>Notes</th>
     <th>Version Available</th>
   </tr>
   <tr>
     <td>menuID</td>
     <td>Integer</td>
   <td>Unique ID that identifies this sub menu. This value is used in AddCommand to which SubMenu is the parent of the command being added.</td>
               <td>Y</td>
     <td></td>
     <td>SmartDeviceLink 1.0</td>
   </tr>
   <tr>
   <td>position</td>
     <td>Integer</td>
     <td>Position within the items of the top level Command Menu. 0 will insert at the front, 1 will insert after the first existing element, etc. Position of any submenu will always be located before the return and exit options.</td>
               <td>N</td>
     <td>Min Value: 0 <br>Max Value: 1000<br> If position is greater or equal than the number of items on top level, the sub menu will be appended by the end.<br>If this parameter is omitted, the entry will be added at the end of the list.</td>
     <td>SmartDeviceLink 1.0</td>
   </tr>
   <tr>
     <td>menuName</td>
     <td>String</td>
     <td>Text which is displayed representing this submenu item</td>
               <td>Y</td>
     <td>maxlength:500</td>
     <td>SmartDeviceLink 1.0</td>
   </tr>
</table>

###Response###

Indicates that the corresponding request either failed or succeeded. If the response returns with a SUCCESS result code, this means the SubMenu was added to the Command Menu successfully

###Non-default Result Codes:###

    - SUCCESS
    - INVALID_DATA
    - OUT_OF_MEMORY
    - TOO_MANY_PENDING_REQUESTS
    - APPLICATION_NOT_REGISTERED
    - GENERIC_ERROR
    - REJECTED  
    - INVALID_ID
    - DUPLICATE_NAME

Related Operations
- DeleteSubMenu
- AddCommand
- DeleteCommand
###Example Function Call###
```java
RPCMessage req;
req = RPCRequestFactory.buildAddSubMenu(menuID, menuName,autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```
###DeleteSubMenu###

Deletes a submenu from the Command Menu.

For a discussion of conflict with user-initiated interaction, see AddCommand.

When an app deletes a submenu that has child commands, those child commands are also deleted.
###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
<b>Parameter List</b>
<table border="1" rules="all">
   <tr>
     <th>Name</th>
     <th>Type</th>
     <th>Description</th>
               <th>Reg.</th>
           <th>Notes</th>
     <th>Version</th>
   </tr>
   <tr>
     <td>menuID</td>
     <td>Integer</td>
     <td>Unique ID that identifies the SubMenu to be delete</td>
               <td>Y</td>
               <td>Min Value: 0<br>Max Value: 2000000000</td>
   <td>SmartDeviceLink 1.0</td>
   </tr>
</table>

###Response###

###Non-default Result Codes:###

* SUCCESS
* INVALID_DATA
* OUT_OF_MEMORY
* TOO_MANY_PENDING_REQUESTS
* APPLICATION_NOT_REGISTERED
* GENERIC_ERROR
* REJECTED
* INVALID_ID
* IN_USE

###Related Operations###

* AddCommand
* AddSubMenu
* DeleteCommand

###Example Function Call###

```java
RPCMessage req;
req = RPCRequestFactory.buildDeleteSubMenu(menuID, autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```
###DeleteCommand###

Removes a command from the Command Menu

For a discussion of conflict with user-initiated interaction, see AddCommand.
###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
<b>Parameter List</b>
<table border="1" rules="all">
   <tr>
     <th>Name</th>
     <th>Type</th>
     <th>Description</th>
               <th>Reg.</th>
             <th>Notes</th>
     <th>Version</th>
   </tr>
   <tr>
     <td>cmdID</td>
     <td>Integer</td>
     <td>Unique ID that identifies the Command to be deleted from Command Menu</td>
               <td>Y</td>
               <td>Min Value: 0<br>Max Value: 2000000000</td>
     <td>SmartDeviceLink 1.0</td>
   </tr>
</table>

###Response###
Indicates that the corresponding request either failed or succeeded. If the response returns with a SUCCESS result code, this means a command was removed from the Command Menu successfully.

###Non-default Result Codes:###
- SUCCESS
- INVALID_DATA
- OUT_OF_MEMORY
- TOO_MANY_PENDING_REQUESTS
- APPLICATION_NOT_REGISTERED
- GENERIC_ERROR
- REJECTED
- INVALID_ID
- IN_USE

###Related Operations###

- AddCommand
- AddSubMenu
- DeleteSubMenu

###Example Function Call###
```java
DeleteCommand req;
req = RPCRequestFactory.buildDeleteCommand(commandID, autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```
###Alert###

Provides information to the user using either TTS, the Display or both and can include a system-generated alert tone.

  - The displayed portion of the Alert, if any, will persist until the specified timeout has elapsed, or the Alert is preempted.
  - An Alert will preempt (abort) any smartdevicelink Operation that is in-progress, except an already-in-progress Alert.
  - An Alert cannot be preempted by any smartdevicelink Operation.
  - An Alert can be preempted by a user action (button push).
  - An Alert will fail if it is issued while another Alert is in progress. Assuming it's coming from the same app, the current Alert gets ABORTED and the new Alert will get displayed/audible.
 - Although each Alert parameter is optional, in fact each Alert request must supply at least one of the following **parameters:**
 - alertText1
- alertText2
- alertText3
-	ttsChunks

###HMI Status Requirements###

HMILevel needs to be FULL or LIMITED.

If the app has been granted function group Notification the HMILevel can also be BACKGROUND
###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
 			<th>Type</th>
 			<th>Description</th>
                 <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
 		</tr>
 		<tr>
  			<td>alertText1</td>
  			<td>String</td>
 			<td>Text to be displayed in the first field of the display during the Alert. </td>
                  <td>N</td>
 			<td>•	Length is limited to what is indicated in RegisterAppInterface response. • If omitted, top display line will be cleared. Text is always centered</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
 		<tr>
  			<td>alertText2</td>
  			<td>String</td>
  			<td>Text to be displayed in the second field of the display during the Alert. </td>
                  <td>N</td>
  			<td>•	Only permitted if HMI supports a second display line.•<br>	Length is limited to what is indicated in RegisterAppInterface response. •<br>	If omitted, second display line will be cleared.  </td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>alertText3</td>
  			<td>String</td>
  			<td>Text to be displayed in the third field of the display during the Alert.</td>
                  <td>N</td>
  			<td>Array must have a least one element. </td>
  			<td>SmartDeviceLink 1.0</td>
		</tr>
  		<tr>
  			<td>ttsChunks</td>
  			<td>TTSChunk[]</td>
  			<td>Array of type TTSChunk which, taken together, specify what is to be spoken to the user.</td>
                  <td>N</td>
  			<td>Array must have a least one element. </td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>duration</td>
  			<td>Integer</td>
  			<td>The duration of the displayed portion of the alert, in milliseconds.<br> After this amount of time has passed, the display fields<br> alertText1 and alertText2 will revert to what was displayed in those fields before the alert began.</td>
                  <td>N</td>
  			<td>Min Value: 3000 <br> Max Value: 10000<br>•	If omitted, the default is 5000 milliseconds</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>playTone</td>
  			<td>Boolean</td>
  			<td>Specifies whether the alert tone should be played before the TTS (if any) is spoken.</td>
                  <td>N</td>
  			<td>If omitted, default is true.</td>
 			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>softButtons</td>
  			<td>SoftButton[]</td>
  			<td>Specifies the softbuttons, the apps wants to use in this alert.</td>
                  <td></td>
  			<td>If omitted on supported displays, the alert will not have any SoftButton.<br> ArrayMin: 0<br> ArrayMax: 4</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>progressIndicator</td>
  			<td>Boolean</td>
  			<td>If supported on the given platform, the alert GUI will include some sort of animation indicating that loading of a feature is progressing.  e.g. a spinning wheel or hourglass, etc.</td>
                  <td>N</td>
  			<td></td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
   </table>

### Response###

If a resultCode of "SUCCESS" is returned, the request was accepted by SDL. By the time the corresponding response is received, the Alert will have completed.
###Non-default Result Codes:###
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR  
	- REJECTED
	- ABORTED
	- DISALLOWED
	- USER_DISALLOWED
	- UNSUPPORTED_RESOURCE


   <table border="1" rules="all">
    		<tr>
    			<th>Name</th>
    			<th>Type</th>
    			<th>Description</th>
                    <th> Req.</th>
    			<th>Notes</th>
    			<th>Version Available</th>
    		</tr>
   		<tr>
   			<td>tryAgainTime</td>
    			<td> Integer</td>
    			<td>Amount of time (in seconds) that an app must wait before resending an alert.</td>
                    <td>N</td>
   			<td> If provided, another system event or overlay currently has a higher priority than this alert. An app must not send an alert without waiting at least the amount of time dictated.</td>
    			<td>smartdevicelink 1.0</td>
    		</tr>  
    </table>

###Related Operations###
Show

Speak

###Example Function Call###
```java
Alert req;
req = RPCRequestFactory.buildAlert(ttsText, _mainInstance.logTag, alertText2, playTone, duration, autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```
###CreateInteractionChoiceSet###

Creates a Choice Set which can be used in subsequent PerformInteraction Operations.

A Choice Set is a list of commands (menu or voice) that can be used in certain operations to gain input from the user. Multiple Choices with the same id can be added to SDL from one application.

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
 <table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
               <th>Notes</th>
  			<th>Version</th>
  		</tr>
  		<tr>
  			<td>interactionChoiceSetID</td>
  			<td>Integer</td>
  			<td>A unique ID that identifies the Choice Set</td>
                  <td>Y</td>
                  <td>Min Value: 0<br>Max Value: 2000000000</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
			<td>choiceSet</td>
 			<td>Choice[]</td>
  			<td>Array of one or more elements.</td>
                  <td>Y</td>
                  <td>Min Value: 1<br>Max Value: 100</td>
  			<td>SmartDeviceLink 1.0 </td>
  		</tr>
   </table>

   <b>Note:</b><br>Second Utterance issue with CreateInteractionChoiceSet RPC. <br> Before a perform interaction
  is sent you MUST wait for the success from the CreateInteractionChoiceSet RPC.<br>
     If you do not wait the system may not recognize the first utterance from the user.
     </p>
    <b>Response</b><br>
    <p>
    Indicates that the corresponding request either failed or succeeded. If the response returns with a SUCCESS result code, this means the Choice Set was created.
    </p>
     <b>Non-default Result Codes:</b><br>

    - SUCCESS
    - INVALID_DATA
    - OUT_OF_MEMORY
    - TOO_MANY_PENDING_REQUESTS
    - APPLICATION_NOT_REGISTERED
    - GENERIC_ERROR
    - REJECTED
    - INVALID_ID
    - DUPLICATE_NAME
    - UNSUPPORTED_RESOURCE

###Related Operations###
DeleteInteractionChoiceSet
PerformInteraction
###Example Function Call###

```java
RPCMessage req;
req = RPCRequestFactory.buildCreateInteractionChoiceSet(_choiceSet, choiceSetID, autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```
###DeleteInteractionChoiceSet###
Deletes an existing Choice Set identified by the parameter interactionChoiceSetID. If the specified interactionChoiceSetID is currently in use by an active PerformInteraction, this call to delete the Choice Set will fail returning an IN_USE resultCode.
###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                 <th>Reg.</th>
                  <th>Notes</th>
 			<th>Version</th>
  		</tr>
  		<tr>
  			<td>interactionChoiceSetID</td>
  			<td>Integer</td>
 			<td> A unique ID that identifies the Choice Set (specified in a previous call to CreateInteractionChoiceSet)</td>
                  <td>Y</td>
                  <td>Min Value: 0 <br>Max Value: 2000000000</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
   </table>

####Response###

 If a resultCode of "SUCCESS" is returned, the requested choice set has been created and can now be referenced by the application using the value of interactionChoiceSetID provided by the application.

####Non-default Result Codes:####

    - SUCCESS
    - INVALID_DATA
    - OUT_OF_MEMORY
    - TOO_MANY_PENDING_REQUESTS
    - APPLICATION_NOT_REGISTERED
    - GENERIC_ERROR
    - REJECTED
    - INVALID_ID
    - IN_USE  

###Related Operations###
CreateInteractionChoiceSet

PerformInteraction

###Example Function Call###
```java
RPCMessage req;
req = RPCRequestFactory.buildDeleteInteractionChoiceSet(choiceSetID, autoIncCorrID++);
	_sdlProxy.sendRPCRequest(req);
```
####RegisterAppInterface####
Registers the application's interface with SDL, declaring properties of the registration, including the messaging interface version, the app name, etc. The mobile application must establish its interface registration with SDL before any other interaction with SDL can take place. The registration lasts until it is terminated either by the application calling the UnregisterAppInterface method, or by SDL sending an OnAppInterfaceUnregistered notification, or by loss of the underlying transport connection, or closing of the underlying message transmission protocol RPC session.

Until the application receives its first OnHMIStatus Notification, its HMI Status is assumed to be: HMILevel=NONE, AudioStreamingState=NOT_AUDIBLE, SystemContext=MAIN.

All SDL resources which the application creates or uses (e.g. Choice Sets, Command Menu, etc.) are associated with the application's interface registration. Therefore, when the interface registration ends, the SDL resources associated with the application are disposed of. As a result, even though the application itself may continue to run on its host platform (e.g. mobile device) after the interface registration terminates, the application will not be able to use the SDL HMI without first establishing a new interface registration and re-creating its required SDL resources. That is, SDL resources created by (or on behalf of) an application do not persist beyond the life span of the interface registration.

Resources and settings whose lifespan is tied to the duration of an application's interface registration:
- 	Choice Sets
- Command Menus (built by successive calls to AddCommand)
-	Media clock timer display value
- Media track display value
- Button subscriptions

The autoActivateID is used to grant an application the HMILevel and AudioStreamingState it had when it last disconnected.

**Note:** The autoActivateID parameter, and associated behavior, is currently ignored by SDL.

When first calling this method (i.e. first time within life cycle of mobile app), an autoActivateID should not be included. After successfully registering an interface, an autoActivateID is returned to the mobile application for it to use in subsequent connections. If the connection between SDL and the mobile application is lost, such as the vehicle is turned off while the application is running, the autoActivateID can then be passed in another call to RegisterAppInterface to re-acquire HMILevel=FULL.

If the application intends to stream audio it is important to indicate so via the isMediaApp parameter. When set to true, audio will reliably stream without any configuration required by the user. When not set, audio may stream, depending on what the user might have manually configured as a media source on SDL®.

There is no time limit for how long the autoActivateID is "valid" (i.e. would confer focus and opt-in)

###HMI Status Requirements###

HMILevel is not defined before registering.

###Request####
<table border="1" rules="all">
		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
			<th>Version</th>
  		</tr>
  		<tr>
  			<td>MsgVersion</td>
  			<td>MsgVersion</td>
  			<td>Declares what version of the SDL interface the application expects to use with SDL</td>
                  <td>Y</td>
                  <td>To be compatible, app msg major version number must be less than or equal to SDL major version number. <br>If msg versions are incompatible, app has 20 seconds to attempt successful RegisterAppInterface (w.r.t. msg version) on underlying protocol session, else will be terminated. <br>Major version number is a compatibility declaration. Minor version number indicates minor functional variations (e.g. features, capabilities, bug fixes) when sent from SDL to app (in RegisterAppInterface response).<br> However, the minor version number sent from the app to SDL (in RegisterAppInterface request) is ignored by SDL.</td>
  			<td>SmartDeviceLink 1.0 </td>
  		</tr>
  		<tr>
  			<td>appName</td>
  			<td>String</td>
  			<td>The mobile application's name. This name is displayed in the SDL Mobile Applications menu. It also serves as the unique identifier of the application for SDL .</td>
                  <td>Y</td>
                  <td>- Must be 1-100 characters in length.<br>- Must consist of following characters: <br>- May not be the same (by case insensitive comparison) as the name or any synonym of any currently-registered application. </td>
  			<td>SmartDeviceLink 1.0 </td>
  		</tr>
  		<tr>
 			<td>ttsName</td>
      			<td>TTSChunk</td>
  			<td>TTS string for VR recognition of the mobile application name. Meant to overcome any failing on speech engine in properly pronouncing / understanding app name.</td>
                  <td>N</td>
                 <td>- Size must be 1-100<br>- Needs to be unique over all applications<br>- May not be empty.<br>- May not start with a new line character.</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>ngnMediaScreenAppName</td>
 			<td>String</td>
			<td>Provides an abbreviated version of the app name (if necessary) that will be displayed on the NGN media screen.</td>
                  <td>N</td>
                                  <td>- Must be 1-5 characters<br>- If not provided, value will be derived from appName truncated to 5 characters.</td>
  			<td>SmartDeviceLink 1.0 </td>
  		</tr>
  		<tr>
  			<td>vrSynonyms</td>
  			<td>String</td>
  			<td>An array of 1-100 elements, each element containing a voice-recognition synonym by which this app can be called when being addressed in the mobile applications menu.</td>
                  <td>N</td>
                  <td>- Each vr synonym is limited to 40 characters, and there can be 1-100 synonyms in array-<br> May not be the same (by case insensitive comparison) as the name or any synonym of any currently-registered application.</td>
  			<td>SmartDeviceLink 1.0 </td>
 		</tr>
  		<tr>
  			<td>isMediaApplication</td>
  			<td>Boolean</td>
			<td>Indicates that the application will be streaming audio to SDL (via A2DP) that is audible outside of the BT media source.</td>
                  <td>Y</td>
                 <td></td>
  			<td>SmartDeviceLink 1.0 </td>
  		</tr>
  		<tr>
			<td>languageDesired</td>
  			<td>Language</td>
  			<td>An enumeration indicating what language the application intends to use for user interaction (Display, TTS and VR).</td>
                  <td>Y</td>
                  <td>- If the language indicated does not match the active language on SDL, the interface registration will be rejected.<br>- If the user changes the SDL language while this interface registration is active, the interface registration will be terminated. </td>
  			<td>SmartDeviceLink 1.0</td>
 		</tr>
 		<tr>
  			<td>hmiDisplayLanguageDesired</td>
  			<td>Language</td>
			<td>An enumeration indicating what language the application intends to use for user interaction ( Display).</td>
                  <td>Y</td>
                  <td></td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>appHMIType</td>
  			<td>AppHMIType</td>
  			<td>List of all applicable app types stating which classifications to be given to the app.e.g. for platforms this will determine which "corner(s)" the app can populate</td>
                  <td>N</td>
                  <td>Array Minsize: 1<br>Array Maxsize: 100</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>hashID</td>
  			<td>String</td>
  			<td>ID used to uniquely identify current state of all app data that can persist through connection cycles (e.g. ignition cycles).<br>This registered data (commands, submenus, choice sets, etc.) can be reestablished without needing to explicitly reregister each piece.<br>If omitted, then the previous state of an app's commands, etc. will not be restored.<br>When sending hashID, all RegisterAppInterface parameters should still be provided (e.g. ttsName, etc.). </td>
                 <td>N</td>
                  <td>maxlength:100</td>
			<td>SmartDeviceLink 2.3.1 </td>
 		</tr>
  		<tr>
  			<td>deviceInfo</td>
 			<td>DeviceInfo</td>
  			<td>Various information about connecting device.</td>
                 <td>N</td>
                  <td></td>
  			<td>SmartDeviceLink 2.3.1 </td>
  		</tr>
  		<tr>
 			<td>appID</td>
  			<td>String</td>
  			<td>ID used to validate app with policy table entries</td>
                  <td>Y</td>
                 <td>Maxlength: 100</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
   </table>

###Response###
The response message contains essential information about the SDL system that the request was sent to. This information can be used by an application to alter functionality depending on which type of SDL system it is running on. For instance, an application can use the displayCapabilities parameter to see whether the SDL HMI offers a touch screen, a two-line display, or a one-line display.

The application could then use that information to make sure that the text written to the screen is readable for the given platform. If a resultCode other than SUCCESS is received, the application will have to send one or more RegisterAppInterface Requests until one has a result code of SUCCESS; otherwise, the application is not permitted to send any other Requests.

###Non-default Result Codes:###
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- GENERIC_ERROR
	- DUPLICATE_NAME
	- TOO_MANY_APPLICATIONS
	- APPLICATION_REGISTERED_ALREADY
	- UNSUPPORTED_VERSION
	- WRONG_LANGUAGE
	- DISALLOWED
###Related Operations###
UnregisterAppInterface

OnAppInterfaceUnregistered
###Example Function Call###
```java

RegisterAppInterface req;
req = RPCRequestFactory.buildRegisterAppInterface(_mainInstance.logTag, false, null);
	_sdlProxy.sendRPCRequest(req);
  ```
###UnregisterAppInterface###
Terminates an application's interface registration. This causes SDL to dispose of all resources associated with the application's interface registration (e.g. Command Menu items, Choice Sets, button subscriptions, etc.).

After the UnregisterAppInterface operation is performed, no other operations can be performed until a new app interface registration is established by calling RegisterAppInterface.

This operation will fail if no interface registration is currently in effect (i.e. no RegisterAppInterface operation was performed prior to this call).

###HMI Status Requirements###

HMILevel can be FULL, LIMITED, BACKGROUND or NONE.
###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>SmartDeviceLink Version</th>
  		</tr>
  		<tr>
  			<td>gps</td>
  			<td>Boolean</td>
  			<td>GPS data. See GPSData for details</td>
                  <td>N</td>
                 <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
 		<tr>
  			<td>speed</td>
 		<td>Boolean</td>
  			<td>The vehicle speed in kilometers per hour</td>
                  <td>N</td>
                  <td>Subscribable</td>
 			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>rpm</td>
  			<td>Boolean</td>
  			<td>The number of revolutions per minute of the engine</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>fuelLevel</td>
  			<td>Boolean</td>
  			<td>The fuel level in the tank (percentage)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>fuelLevel_State</td>
  			<td>Boolean</td>
  			<td>The fuel level state</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>instantFuelConsumption</td>
  			<td>Boolean</td>
  			<td>The instantaneous fuel consumption in microlitres</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>externalTemperature</td>
  			<td>Boolean</td>
  			<td>The external temperature in degrees celsius</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>prndl</td>
  			<td>Boolean</td>
  			<td>Currently selected gear.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>tirePressure</td>
  			<td>Boolean</td>
  			<td>Tire pressure status</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>odometer</td>
  			<td>Boolean</td>
  			<td>Odometer in km</td>
                 <td>N</td>
                  <td>Max Length: 500</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
 			<td>beltStatus</td>
  			<td>Boolean</td>
  			<td>The status of the seat belts</td>
                  <td>N</td>
                 <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>bodyInformation</td>
  			<td>Boolean</td>
  			<td>The body information including ignition status and internal temp</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>deviceStatus</td>
  			<td>Boolean</td>
  			<td>The device status including signal and battery strength</td>
                  <td>N</td>
                  <td>Subscribable</td>
 			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>driverBraking</td>
  			<td>Boolean</td>
  			<td>The status of the brake pedal</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>wiperStatus</td>
  			<td>Boolean</td>
  			<td>The status of the wipers</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>headLampStatus</td>
  			<td>Boolean</td>
  			<td>Status of the head lamps</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>engineTorque</td>
  			<td>Boolean</td>
  			<td>Torque value for engine (in Nm) on non-diesel variants</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>accPedalPosition</td>
  			<td>Boolean</td>
  			<td>Accelerator pedal position (percentage depressed)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>steeringWheelAngle</td>
  			<td>Boolean</td>
  			<td>Current angle of the steering wheel (in deg)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>eCallInfo</td>
  			<td>Boolean</td>
  			<td>Emergency Call notification and confirmation data.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>airbagStatus</td>
  			<td>Boolean</td>
  			<td>The status of the air bags.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>emergencyEvent</td>
  			<td>Boolean</td>
  			<td>Information related to an emergency event (and if it occurred).</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>clusterModeStatus</td>
  			<td>Boolean</td>
  			<td>The status modes of the instrument panel cluster.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>myKey</td>
  			<td>Boolean</td>
  			<td>Information related to the MyKey feature.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  </table>

###Response###
Once this response is received, no other Operations will be accepted by SDL and no Notifications will be sent by SDL.

####Non-default Result Codes:####

    - SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR


###Related Operations###

RegisterAppInterface

OnAppInterfaceUnregistered

###Example Function Call###
```java
RPCMessage req;
	req = RPCRequestFactory.buildUnregisterAppInterface(autoIncCorrID++);
	_sdlProxy.sendRPCRequest(req);
```
###Speak###
Speaks a phrase over the vehicle’s audio system using SDL's TTS (text-to-speech) engine. The provided text to be spoken can be simply a text phrase, or it can consist of phoneme specifications to direct SDL's TTS engine to speak a "speech-sculpted" phrase.

Receipt of the Response indicates the completion of the Speak operation, regardless of how the Speak operation may have completed (i.e. successfully, interrupted, terminated, etc.).

Requesting a new Speak operation while the application has another Speak operation already in progress (i.e. no corresponding Response for that in-progress Speak operation has been received yet) will terminate the in-progress Speak operation (causing its corresponding Response to be sent by SDL) and begin the requested Speak operation.

Requesting a new Speak operation while the application has an Alert operation already in progress (i.e. no corresponding Response for that in-progress Alert operation has been received yet) will result in the Alert operation being canceled (indicated in the Response to the Request).

Requesting a new Alert operation while the application has a Speak operation already in progress (i.e. no corresponding Response for that in-progress Speak operation has been received yet) will terminate the in-progress Speak operation (causing its corresponding Response to be sent by SDL) and begin the requested Alert operation.

Requesting a new Speak operation while the application has a PerformInteraction operation already in progress (i.e. no corresponding Response for that in-progress PerformInteraction operation has been received yet) will result in the Speak operation request being rejected (indicated in the Response to the Request).

Requesting a PerformInteraction operation while the application has a Speak operation already in progress (i.e. no corresponding Response for that in-progress Speak operation has been received yet) will terminate the in-progress Speak operation (causing its corresponding Response to be sent by SDL) and begin the requested PerformInteraction operation.

**Note:** Total character limit depends on platform. Chunks are limited to 500 characters; however, you can have multiple TTS chunks.  This could vary according to the VCA.  

###HMI Status Requirements###
HMILevel:FULL, Limited

AudioStreamingState:Any

SystemContext:MAIN, MENU, VR

**Note:** When Alert is issued with MENU in effect, Alert is queued and "played" when MENU interaction is completed (i.e. SystemContext reverts to MAIN). When Alert is issued with VR in effect, Alert is queued and "played" when VR interaction is completed (i.e. SystemContext reverts to MAIN).

Note: When both Alert and Speak are queued during MENU or VR, they are "played" back in the order in which they were queued, with all existing rules for "collisions" still in effect.

###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th> Ver. Available</th>
  		</tr>
  		<tr>
  			<td>ttsChunks</td>
  			<td>String</td>
  			<td>An array of 1-100 TTSChunk structs which, taken together, specify the phrase to be spoken.</td>
  			<td>Y</td>
  			<td>The array must have 1-100 elements. <br>The total length of the phrase composed from the ttsChunks provided must be less than 500 characters or the request will be rejected. <br>Each chunk can be no more than 500 characters.</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
   </table>

###Response###

This Response notifies the application of the completion, interruption, or failure of a Speak Request.

###Non-default Result Codes:###

    - SUCCESS
    - INVALID_DATA
    - OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED
	- DISALLOWED
	- ABORTED
###Related Operations###
Alert

###Example Function Call###
```java
Speak req;
	req = RPCRequestFactory.buildSpeak(ttsText, autoCorrIncID++);
_sdlProxy.sendRPCRequest(req);
```
###ResetGlobalProperties###
Resets the passed global properties to their default values as defined by SDL

The HELPPROMPT global property default value is generated by SDL consists of the first vrCommand of each Command Menu item defined at the moment PTT is pressed.

The TIMEOUTPROMPT global property default value is the same as the HELPPROMPT global property default value.

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

<b>Parameter List</b>
 <table border="1" rules="all">
 		<tr>
 			<th>Param Name</th>
 			<th>Type</th>
 			<th>Description</th>
                 <th> Req.</th>
 			<th>Notes</th>
 			<th>Version Available</th>
 		</tr>
 		<tr>
 			<td>properties</td>
 			<td>GlobalProperty</td>
 			<td>An array of one or more GlobalProperty enumeration elements indicating which global properties to reset to their default value.</td>
                 <td>Y</td>
 			<td>Array must have at least one element.<br>minsize:1<br> maxsize:100</td>
			<td>SmartDeviceLink 1.0</td>
 		</tr>
  </table>

###Response###

Indicates whether the Global Properties were successfully set to their default values.

###Non-default Result Codes:###

* SUCCESS
* INVALID_DATA
* OUT_OF_MEMORY
* TOO_MANY_PENDING_REQUESTS
* APPLICATION_NOT_REGISTERED
* GENERIC_ERROR
* REJECTED
* DISALLOWED

###Related Operations###

* SetGlobalProperties

###Example Function Call###
```java
ResetGlobalProperties req = new ResetGlobalProperties();
	req.setCorrelationID(autoIncCorrID++);
	Vector<GlobalProperty> properties = new Vector<GlobalProperty>();
	properties.add(HELPPROMPT):
	req.setProperties(properties);
_sdlProxy.sendRPCRequest(req);
```

###SetGlobalProperties###

Sets value(s) for the specified global property(ies).

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
 			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>helpPrompt</td>
  			<td>TTSChunk</td>
  			<td>The help prompt. An array of text chunks of type TTSChunk. See {@linkplain TTSChunk}.The array must have at least one item.</td>
                  <td>N</td>
  			<td>Array must have at least one element.<br>Only optional it timeoutPrompt has been specified.<br>minsize:1<br> maxsize: 100</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>timeoutPrompt</td>
  			<td>TTSChunk</td>
  			<td>Array of one or more TTSChunk elements specifying the help prompt used in an interaction started by PTT.</td>
                  <td>N</td>
  			<td>Array must have at least one element<br>Only optional it helpPrompt has been specified<br> minsize: 1<br> maxsize: 100</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>vrHelpTitle</td>
  			<td>string</td>
  			<td>Text, which is shown as title of the VR help screen used in an interaction started by PTT.</td>
                  <td>N</td>
  			<td>If omitted on supported displays, the default SDL help title will be used. <br> If omitted and one or more vrHelp items are provided, the request will be rejected. <br>maxlength: 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>vrHelp</td>
  			<td>VrHelep</td>
  			<td>Items listed in the VR help screen used in an interaction started by PTT.</td>
                  <td>N</td>
  			<td>If omitted on supported displays, the default SDL VR help / What Can I Say? screen will be used<br>If the list of VR Help Items contains nonsequential positions (e.g. [1,2,4]), the RPC will be rejected.<br>If omitted and a vrHelpTitle is provided, the request will be rejected.<br>minsize:1<br> maxsize: 100 </td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>menuTitle</td>
  			<td></td>
  			<td>Optional text to label an app menu button (for certain touchscreen platforms).</td>
                  <td>N</td>
  			<td>maxlength: 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>menuIcon</td>
  			<td> Image</td>
  			<td>Optional icon to draw on an app menu button (for certain touchscreen platforms).</td>
                  <td>N</td>
  			<td></td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>keyboardProperties</td>
  			<td>KeyboardProperties</td>
  			<td>On-screen keybaord configuration (if available).</td>
                  <td>N</td>
  			<td></td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
   </table>

**Note**   Your application shall send a SetGlobalProperties to establish an advanced help prompt before sending any voice commands.

###Response###

 Indicates whether the requested Global Properties were successfully set.

###Non-default Result Codes:###

* SUCCESS
*  INVALID_DATA
* OUT_OF_MEMORY
* TOO_MANY_PENDING_REQUESTS
* APPLICATION_NOT_REGISTERED
* GENERIC_ERROR
* REJECTED  
* DISALLOWED

###Related Operations###

* ResetGlobalProperties
* Example Function Call
```java
RPCMessage req;
req = RPCRequestFactory.buildSetGlobalProperties (helpText, timeoutText, autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```

###SetMediaClockTimer###

Sets the media clock/timer value and the update method (e.g. count-up, countdown, etc.).
###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
 <table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>startTime</td>
  			<td>StartTime</td>
  			<td>StartTime struct specifying hour, minute, second values to which media clock timer is set.</td>
                  <td>N</td>
  			<td> </td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>endTime</td>
  			<td>StartTime</td>
  			<td> EndTime can be provided for "COUNTUP" and "COUNTDOWN"; to be used to calculate any visual progress bar (if not provided, this feature is ignored)
      	If endTime is greater then startTime for COUNTDOWN or less than startTime for COUNTUP, then the request will return an INVALID_DATA.
      	endTime will be ignored for "RESUME", and "CLEAR"
      	endTime can be sent for "PAUSE", in which case it will update the paused endTime</td>
                  <td>N</td>
  			<td>Array must have at least one element<br>Only optional it helpPrompt has been specified<br> minsize: 1<br> maxsize: 100</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>updateMode</td>
  			<td>UpdateMode</td>
  			<td>Specifies how the media clock/timer is to be updated (COUNTUP/COUNTDOWN/PAUSE/RESUME), based at the startTime.</td>
                  <td>Y</td>
  			<td>If "updateMode" is COUNTUP or COUNTDOWN, this parameter must be provided. <br>Will be ignored for PAUSE,RESUME and CLEAR</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>

   </table>

###Response###

###Non-default Result Codes:###

* SUCCESS
* INVALID_DATA
*  OUT_OF_MEMORY
* TOO_MANY_PENDING_REQUESTS
*  APPLICATION_NOT_REGISTERED
*  GENERIC_ERROR
*  REJECTED
*  IGNORED

###Example Function Calls###
```java
RPCMessage req;
req = RPCRequestFactory.buildSetMediaClockTimer (0,15,30, updateMode, autoIncCorrID++);
	_sdlProxy.sendRPCRequest(req);
```
###Show###

Updates the application's display text area, regardless of whether or not this text area is visible to the user at the time of the request. The application's display text area remains unchanged until updated by subsequent calls to Show.

The content of the application's display text area is visible to the user when the application's HMILevel is FULL or LIMITED, and the SystemContext=MAIN and no Alert is in progress.

The Show operation cannot be used to create an animated scrolling screen. To avoid distracting the driver, Show commands cannot be issued more than once every 4 seconds. Requests made more frequently than this will be rejected.
###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
 <table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>mainField1</td>
  			<td>String</td>
  			<td>Text to be displayed in a single-line display, or in the upper display line in a two-line display.</td>
                  <td>N</td>
  			<td>If this parameter is omitted, the text of mainField1 does not change. <br>If this parameter is an empty string, the field will be cleared. <br>Maxlength = 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>mainField2</td>
  			<td>String</td>
  			<td>Text to be displayed on the second display line of a two-line display.</td>
                  <td>N</td>
  			<td>If this parameter is omitted, the text of mainField2 does not change. <br> If this parameter is an empty string, the field will be cleared.<br>If provided and the display is a single-line display, the parameter is ignored.<br>Maxlength = 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>mainField3</td>
  			<td>String</td>
  			<td>Text to be displayed on the first display line of the second page.</td>
                  <td>N</td>
  			<td>If this parameter is omitted, the text of mainField3 does not change. <br>f this parameter is an empty string, the field will be cleared.<br>If provided and the display is a single-line display, the parameter is ignored.<br> Maxlength = 500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>mainField4</td>
  			<td>String</td>
  			<td>Text to be displayed on the second display line of the second page.</td>
                  <td>N</td>
  			<td>If this parameter is omitted, the text of mainField4 does not change. <br>If this parameter is an empty string, the field will be cleared.<br>If provided and the display is a single-line display, the parameter is ignored.<br>Maxlength = 500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>alignment</td>
  			<td>TextAlignment</td>
  			<td>Specifies how mainField1 and mainField2 text should be aligned on display.</td>
                  <td>N</td>
  			<td>Applies only to mainField1 and mainField2 provided on this call, not to what is already showing in display.<br>If this parameter is omitted, text in both mainField1 and mainField2 will be centered. <br>Has no effect with navigation display</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>statusBar</td>
  			<td>String</td>
  			<td>The text is placed in the status bar area.</td>
                  <td>N</td>
  			<td>Note: The status bar only exists on navigation displays<br>If this parameter is omitted, the status bar text will remain unchanged.<br>If this parameter is an empty string, the field will be cleared.<br>If provided and the display has no status bar, this parameter is ignored.<br>Maxlength = 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>mediaClock</td>
  			<td>String</td>
  			<td>Text value for MediaClock field.<br> Has to be properly formatted by Mobile App according to SDL capabilities.<br>If this text is set, any automatic media clock updates previously set with SetMediaClockTimer will be stopped.</td>
                  <td>N</td>
  			<td>Must be properly formatted as described in the MediaClockFormat enumeration. <br>If a value of five spaces is provided, this will clear that field on the display (i.e. the media clock timer field will not display anything) <br>Maxlength = 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>mediaTrack</td>
  			<td>String</td>
  			<td>Array of one or more TTSChunk elements specifying the help prompt used in an interaction started by PTT.</td>
                  <td>N</td>
  			<td>If parameter is omitted, the track field remains unchanged.<br>If an empty string is provided, the field will be cleared.<br>This field is only valid for media applications on navigation displays.<br>Maxlength = 500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>graphic</td>
  			<td>Image</td>
  			<td>Image to be shown on supported displays.</td>
                  <td>N</td>
  			<td>If omitted on supported displays, the displayed graphic shall not change.</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>secondaryGraphic</td>
  			<td>Image</td>
  			<td>	Image struct determining whether static or dynamic secondary image to display in app.<br>If omitted on supported displays, the displayed secondary graphic shall not change.</td>
                  <td>N</td>
  			<td> </td>
  			<td>SmartDeviceLink 2.3.2</td>
  		</tr>
  		<tr>
  			<td>softButtons</td>
  			<td>SoftButton</td>
  			<td>Soft buttons as defined by the App</td>
                  <td>N</td>
  			<td>If omitted on supported displays, the currently displayed SoftButton values will not change.<br>Array Minsize: 0<br>Array Maxsize: 8</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>customPresets</td>
  			<td>String</td>
  			<td>Custom presets as defined by the App.</td>
                  <td>N</td>
  			<td>If omitted on supported displays, the presets will be shown as not defined.<br>Minsize: 0<br> Maxsize: 6</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>

   </table>

###Response###

####Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED
	- DISALLOWED  
	- UNSUPPORTED_RESOURCE
	- ABORTED
###Related Operations###

* Alert
* SetMediaClockTimer

###Example Function Call###
```java
Show req;
req = RPCRequestFactory.buildShow(mainText1, mainText2, null, mediaClock, mediaTrack, alignment, autoIncCorrID++);
_syncProxy.sendRPCRequest(req);
```

###SubscribeButton###

Establishes a subscription to button notifications for HMI buttons. Buttons are not necessarily physical buttons, but can also be "soft" buttons on a touch screen, depending on the display in the vehicle. Once subscribed to a particular button, an application will receive both OnButtonEvent and OnButtonPress notifications whenever that button is pressed. The application may also unsubscribe from notifications for a button by invoking the UnsubscribeButton operation.

When a button is depressed, an OnButtonEvent notification is sent to the application with a ButtonEventMode of BUTTONDOWN. When that same button is released, an OnButtonEvent notification is sent to the application with a ButtonEventMode of BUTTONUP.

When the duration of a button depression (that is, time between depression and release) is less than two seconds, an OnButtonPress notification is sent to the application (at the moment the button is released) with a ButtonPressMode of SHORT. When the duration is two or more seconds, an OnButtonPress notification is sent to the application (at the moment the two seconds have elapsed) with a ButtonPressMode of LONG.
The purpose of OnButtonPress notifications is to allow for programmatic detection of long button presses similar to those used to store presets while listening to the radio, for example.

When a button is depressed and released, the sequence in which notifications will be sent to the application is as follows:
For short presses:
* OnButtonEvent (ButtonEventMode = BUTTONDOWN)
*	OnButtonEvent (ButtonEventMode = BUTTONUP)
*	OnButtonPress (ButtonPressMode = SHORT)
For long presses:
*	OnButtonEvent (ButtonEventMode = BUTTONDOWN)
*	OnButtonPress (ButtonPressMode = LONG)
*	OnButtonEvent (ButtonEventMode = BUTTONUP)
###HMI Status Requirements##

HMILevel needs to be FULL, LIMITED, or BACKGROUND.
###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>Version</th>
  		</tr>
  		<tr>
  			<td>buttonName</td>
  			<td>ButtonName</td>
  			<td>Name of the button to subscribe.</td>
                  <td>Y</td>
                  <td></td>
  			<td>SmartDeviceLink 1.0 </td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- UNSUPPORTED_RESOURCE
	- IGNORED
	- REJECTED

###Related Operations###
* UnsubscribeButton
###Example Function Call###
```java
SubscribeButton buttonReq;
    	buttonReq = RPCRequestFactory.buildSubscribeButton(ButtonName.OK, autoIncCorrID++);
_sdlProxy.sendRPCRequest(buttonReq);
```
###UnSubscribeButton###
Deletes a subscription to button notifications for the specified button. For more information about button subscriptions, see SubscribeButton.

Application can unsubscribe from a button that is currently being pressed (i.e. has not yet been released), but app will not get button event.
###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>buttonName</td>
  			<td>ButtonName</td>
  			<td>Name of the button to unsubscribe.</td>
                  <td>Y</td>
  			<td></td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
   </table>

####Response####

###Non-default Result Codes:###
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- UNSUPPORTED_RESOURCE
	- IGNORED
	- REJECTED

###Related Operations###
* SubscribeButton
###Example Function Call###
```java
RPCMessage req;
	req = RPCRequestFactory.buildUnsubscribeButton(ButtonName.OK, autoIncCorrID++);
	_sdlProxy.sendRPCRequest(req);
```
###PerformInteraction###
Performs an application-initiated interaction in which the user can select a Choice from among the specified Choice Sets. For instance, an application may use a PerformInteraction to ask a user to say the name of a song to play. The user's response is only valid if it appears in the specified Choice Sets and is recognized by SDL.
###HMI Status Requirements###

HMILevel needs to be FULL.

###Request###

  <table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>initialText</td>
  			<td>String</td>
  			<td>Displayed when the interaction begins. This text may be overlaid by the "Listening" prompt during the interaction. Text is displayed on first line of multiline display, and is centered. If text does not fit on line, it will be truncated</td>
                  <td>Y</td>
  			<td>maxlength:500</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>initialPrompt</td>
  			<td>TTSChunk</td>
  			<td>An array of one or more TTSChunks that, taken together, specify what is to be spoken to the user at the start of an interaction.</td>
                  <td>Y</td>
  			<td>minsize:1<br>maxsize:100</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>interactionMode</td>
  			<td>InteractionMode</td>
  			<td>Indicates how user selects interaction choice. User can choose either by voice (VR_ONLY), by visual selection from the menu (MANUAL_ONLY), or by either mode (BOTH). </td>
                  <td>Y</td>
  			<td></td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>interactionChoiceSetIDList</td>
  			<td>Integer</td>
  			<td>Array of one or more Choice Set IDs. User can select any choice from any of the specified Choice Sets.</td>
                  <td>Y</td>
  			<td>minsize:0<br>maxsize:100<br>minvalue:0<br>maxvalue:2000000000</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>helpPrompt</td>
  			<td>TTSChunk</td>
  			<td>An array of TTSChunks which, taken together, specify the help phrase to be spoken when the user says "help" during the VR session. <br>If this parameter is omitted, the help prompt will be constructed by SDL from the first vrCommand of each choice of all the Choice Sets specified in the interactionChoiceSetIDList parameter. </td>
                  <td>N</td>
  			<td>minsize:1<br>maxsize:100<br><p><p>The helpPrompt specified in SetGlobalProperties is not used by PerformInteraction.</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>timeoutPrompt</td>
  			<td>TTSChunk</td>
  			<td>An array of TTSChunks which, taken together, specify the phrase to be spoken when the listen times out during the VR session. <br>If this parameter is omitted, the timeout prompt will be the same as the help prompt (see helpPrompt parameter). </td>
                  <td>N</td>
  			<td>The timeoutPrompt specified in SetGlobalProperties is not used by PerformInteraction. <br>minsize:1<br>maxsize:100</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>timeout</td>
  			<td>Integer</td>
  			<td>The amount of time, in milliseconds, SDL will wait for the user to make a choice (VR or Menu). If this time elapses without the user making a choice, the timeoutPrompt will be spoken. After this timeout value has been reached, the interaction will stop and a subsequent interaction will take place after SDL speaks the timeout prompt. If that times out as well, the interaction will end completely. If omitted, the default is 10000ms.</td>
                  <td>N</td>
  			<td>minvalue:5000<br>maxvalue:100000<br>defvalue:10000</td>
  			<td>SmartDeviceLink 1.0</td>
  		</tr>
  		<tr>
  			<td>vrHelp</td>
  			<td>VrHelpItem</td>
  			<td>Ability to send suggested VR Help Items to display on-screen during Perform Interaction If omitted on supported displays, the default SDL generated list of suggested choices will be displayed.</td>
                  <td>N</td>
  			<td>Min = 1<br>Max = 100</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>interactionLayout</td>
  			<td>LayoutMode</td>
  			<td>See LayoutMode</td>
                  <td>N</td>
  			<td></td>
  			<td>SmartDeviceLink 3.0</td>
  		</tr>
   </table>

###Response###

Indicates that interaction is complete, or was rejected.
An interaction can complete when the user selects a choice, or when the interaction times out (no user selection was made), or when the interaction was interrupted by the user (pressing PTT or Menu button), or by system events (e.g. phone call), etc.
This is sent to the mobile application after the user makes a choice from the PerformInteraction Request; or if the user fails to make a selection and the Request times out. Two additional parameters, cmdID and triggerSource, are provided with this Response. The cmdID parameter represents the ID of the Choice in the InteractionChoices that was selected by the user. The triggerSource parameter indicates where said Choice selection came from (either Menu or VR).

###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED
	- INVALID_ID
	- DUPLICATE_NAME
	- TIMED_OUT
	- ABORTED
	- UNSUPPORTED_RESOURCE
	- WARNINGS

###Related Operations##

* CreateInteractionChoiceSet
* DeleteInteractionChoiceSet

###Example Function Call###

```java
RPCMessage req;
req = RPCRequestFactory.buildPerformInteraction(initPrompt, displayText, interactionChoiceSetIDList, helpPrompt, timeoutPrompt, interactionMode, timeout, autoIncCorrID++);
_sdlProxy.sendRPCRequest(req);
```
###PerformAudioPassThru###

This will open an audio pass thru session. By doing so the app can receive audio data through the vehicle’s microphone.
###HMI Status Requirements###

HMILevel needs to be FULL or LIMITED.

###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th> Version</th>
  		</tr>
  		<tr>
  			<td>initialPrompt</td>
  			<td>TTSChunk[]</td>
  			<td>SDL will speak this prompt before opening the audio pass thru session. </td>
                  <td>N</td>
                  <td>This is an array of text chunks of type TTSChunk. The array must have at least one item If omitted, then no initial prompt is spoken: <br> Array Minsize: 1<br> Array Maxsize: 100</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>audioPassThruDisplayText1</td>
  			<td>String</td>
  			<td>First line of text displayed during audio capture.</td>
                  <td>N</td>
                  <td>Maxlength = 500</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>samplingRate</td>
  			<td>SamplingRate</td>
  			<td>This value shall is allowed to be 8 or 16 or 22 or 44 khz.</td>
                  <td>Y</td>
                  <td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>maxDuration</td>
  			<td>Integer</td>
  			<td>The maximum duration of audio recording in milliseconds.</td>
                  <td>Y</td>
                  <td>Minvalue: 1<br> Maxvalue: 1000000</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>bitsPerSample</td>
  			<td>BitsPerSample</td>
  			<td>Specifies the quality the audio is recorded - 8 bit or 16 bit.</td>
                  <td>Y</td>
                  <td></td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>audioType</td>
  			<td>AudioType</td>
  			<td>Specifies the type of audio data being requested.</td>
                  <td>Y</td>
                  <td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>muteAudio</td>
  			<td>Boolean</td>
  			<td>N</td>
                  <td>N</td>
                  <td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- DISALLOWED
	- REJECTED
	- ABORTED
	- RETRY

###Related Operations###

EndAudioPassThru
###EndAudioPassThru###

When this request is invoked, the audio capture stops

###HMI Status Requirements###

HMILevel needs to be FULL or LIMITED.
###Request###

No parameters.

###Response###

###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED
	- DISALLOWED  

###Related Operations###

PerformAudioPassThru

###SubscribeVehicleData###

Subscribes for specific published vehicle data items. The data will be only sent, if it has changed.
The application will be notified by the onVehicleData notification whenever new data is available. The update rate is very much dependent on sensors, vehicle architecture and vehicle type. Be also prepared for the situation that a signal is not available on a vehicle.
To unsubscribe the notifications, use unsubscribe with the same subscriptionType.

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>SmartDeviceLink Version</th>
  		</tr>
  		<tr>
  			<td>gps</td>
  			<td>Boolean</td>
  			<td>GPS data. </td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>speed</td>
  			<td>Boolean</td>
  			<td>The vehicle speed in kilometers per hour</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>rpm</td>
  			<td>Boolean</td>
  			<td>The number of revolutions per minute of the engine</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>fuelLevel</td>
  			<td>Boolean</td>
  			<td>The fuel level in the tank (percentage)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>fuelLevel_State</td>
  			<td>Boolean</td>
  			<td>The fuel level state</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>instantFuelConsumption</td>
  			<td>Boolean</td>
  			<td>The instantaneous fuel consumption in microlitres</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>externalTemperature</td>
  			<td>Boolean</td>
  			<td>The external temperature in degrees celsius</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>prndl</td>
  			<td>Boolean</td>
  			<td>Currently selected gear.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>tirePressure</td>
  			<td>Boolean</td>
  			<td>Tire pressure status</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>odometer</td>
  			<td>Boolean</td>
  			<td>Odometer in km</td>
                  <td>N</td>
                  <td>Max Length: 500</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>beltStatus</td>
  			<td>Boolean</td>
  			<td>The status of the seat belts</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>bodyInformation</td>
  			<td>Boolean</td>
  			<td>The body information including ignition status and internal temp</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>deviceStatus</td>
  			<td>Boolean</td>
  			<td>The device status including signal and battery strength</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>driverBraking</td>
  			<td>Boolean</td>
  			<td>The status of the brake pedal</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>wiperStatus</td>
  			<td>Boolean</td>
  			<td>The status of the wipers</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>headLampStatus</td>
  			<td>Boolean</td>
  			<td>Status of the head lamps</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>engineTorque</td>
  			<td>Boolean</td>
  			<td>Torque value for engine (in Nm) on non-diesel variants</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>accPedalPosition</td>
  			<td>Boolean</td>
  			<td>Accelerator pedal position (percentage depressed)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>steeringWheelAngle</td>
  			<td>Boolean</td>
  			<td>Current angle of the steering wheel (in deg)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>eCallInfo</td>
  			<td>Boolean</td>
  			<td>Emergency Call notification and confirmation data.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>airbagStatus</td>
  			<td>Boolean</td>
  			<td>The status of the air bags.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>emergencyEvent</td>
  			<td>Boolean</td>
  			<td>Information related to an emergency event (and if it occurred).</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>clusterModeStatus</td>
  			<td>Boolean</td>
  			<td>The status modes of the instrument panel cluster.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>myKey</td>
  			<td>Boolean</td>
  			<td>Information related to the MyKey feature.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###
	- SUCCESS
	- WARNINGS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- IGNORED
	- DISALLOWED
	- USER_DISALLOWED

###UnsubscribeVehicleData###

This function is used to unsubscribe the notifications from the subscribeVehicleData function.

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>Version</th>
  		</tr>
  		<tr>
  			<td>gps</td>
  			<td>Boolean</td>
  			<td>GPS data. See {@linkplain GPSdata} for details</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>speed</td>
  			<td>Boolean</td>
  			<td>The vehicle speed in kilometers per hour</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>rpm</td>
 			<td>Boolean</td>
  			<td>The number of revolutions per minute of the engine</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>fuelLevel</td>
  			<td>Boolean</td>
  			<td>The fuel level in the tank (percentage)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>fuelLevel_State</td>
  			<td>Boolean</td>
  			<td>The fuel level state</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>instantFuelConsumption</td>
  			<td>Boolean</td>
  			<td>The instantaneous fuel consumption in microlitres</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>externalTemperature</td>
  			<td>Boolean</td>
  			<td>The external temperature in degrees celsius</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>prndl</td>
 			<td>Boolean</td>
  			<td>Currently selected gear.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>tirePressure</td>
  			<td>Boolean</td>
  			<td>Tire pressure status</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>odometer</td>
  			<td>Boolean</td>
  			<td>Odometer in km</td>
                  <td>N</td>
                  <td>Max Length: 500</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>beltStatus</td>
  			<td>Boolean</td>
  			<td>The status of the seat belts</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>bodyInformation</td>
  			<td>Boolean</td>
  			<td>The body information including ignition status and internal temp</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>deviceStatus</td>
  			<td>Boolean</td>
  			<td>The device status including signal and battery strength</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>driverBraking</td>
  			<td>Boolean</td>
  			<td>The status of the brake pedal</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>wiperStatus</td>
  			<td>Boolean</td>
  			<td>The status of the wipers</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>headLampStatus</td>
  			<td>Boolean</td>
  			<td>Status of the head lamps</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>engineTorque</td>
  			<td>Boolean</td>
  			<td>Torque value for engine (in Nm) on non-diesel variants</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>accPedalPosition</td>
  			<td>Boolean</td>
  			<td>Accelerator pedal position (percentage depressed)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>steeringWheelAngle</td>
  			<td>Boolean</td>
  			<td>Current angle of the steering wheel (in deg)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
 		</tr>
  		<tr>
  			<td>eCallInfo</td>
  			<td>Boolean</td>
  			<td>Emergency Call notification and confirmation data.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>airbagStatus</td>
  			<td>Boolean</td>
  			<td>The status of the air bags.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>emergencyEvent</td>
  			<td>Boolean</td>
  			<td>Information related to an emergency event (and if it occurred).</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>clusterModeStatus</td>
  			<td>Boolean</td>
  			<td>The status modes of the instrument panel cluster.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>myKey</td>
  			<td>Boolean</td>
  			<td>Information related to the MyKey feature.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###

	- SUCCESS
	- WARNINGS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- IGNORED
	- DISALLOWED

###Related Operations###

* SubscribeVehicleData
* GetVehicleData

###GetVehicleData###

Non-periodic vehicle data read request.

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

 <table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>Version</th>
 		</tr>
  		<tr>
  			<td>gps</td>
  			<td>Boolean</td>
  			<td>GPS data. See {@linkplain GPS data }for details</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>speed</td>
  			<td>Boolean</td>
  			<td>The vehicle speed in kilometers per hour</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>rpm</td>
  			<td>Boolean</td>
  			<td>The number of revolutions per minute of the engine</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>fuelLevel</td>
  			<td>Boolean</td>
  			<td>The fuel level in the tank (percentage)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>fuelLevel_State</td>
  			<td>Boolean</td>
  			<td>The fuel level state</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>instantFuelConsumption</td>
  			<td>Boolean</td>
  			<td>The instantaneous fuel consumption in microlitres</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>externalTemperature</td>
  			<td>Boolean</td>
  			<td>The external temperature in degrees celsius</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>vin</td>
  			<td>Boolean</td>
  			<td>Vehicle identification number</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>prndl</td>
  			<td>Boolean</td>
  			<td>Currently selected gear.</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>tirePressure</td>
  			<td>Boolean</td>
  			<td>Tire pressure status</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>odometer</td>
  			<td>Boolean</td>
  			<td>Odometer in km</td>
                  <td>N</td>
                  <td>Max Length: 500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>beltStatus</td>
  			<td>Boolean</td>
  			<td>The status of the seat belts</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>bodyInformation</td>
  			<td>Boolean</td>
  			<td>The body information including ignition status and internal temp</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>deviceStatus</td>
  			<td>Boolean</td>
  			<td>The device status including signal and battery strength</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>driverBraking</td>
  			<td>Boolean</td>
  			<td>The status of the brake pedal</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>wiperStatus</td>
  			<td>Boolean</td>
  			<td>The status of the wipers</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>headLampStatus</td>
  			<td>Boolean</td>
  			<td>Status of the head lamps</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>engineTorque</td>
  			<td>Boolean</td>
  			<td>Torque value for engine (in Nm) on non-diesel variants</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>accPedalPosition</td>
  			<td>Boolean</td>
  			<td>Accelerator pedal position (percentage depressed)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>steeringWheelAngle</td>
  			<td>Boolean</td>
  			<td>Current angle of the steering wheel (in deg)</td>
                  <td>N</td>
                  <td>Subscribable</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###

-	SUCCESS
-	INVALID_DATA
-	OUT_OF_MEMORY
-	TOO_MANY_PENDING_REQUESTS
-	APPLICATION_NOT_REGISTERED
-	GENERIC_ERROR
-	REJECTED
-	VEHICLE_DATA_NOT_ALLOWED
-	VEHICLE_DATA_NOT_AVAILABLE
-	USER_DISALLOWED

###ReadDID###

Non-periodic vehicle data read request. This is an RPC to get diagnostics data from certain vehicle modules. DIDs of a certain module might differ from vehicle type to vehicle type.

###HMI Status Requirements###

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

 <table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>ecuName</td>
  			<td>Integer</td>
  			<td>Name of ECU.</td>
                  <td>Y</td>
  			<td>Minvalue: 0<br>Maxvalue: 65535</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>

  		<tr>
  			<td>didLocation</td>
  			<td>Integer</td>
  			<td>Get raw data from vehicle data DID location(s).</td>
                  <td>Y</td>
  			<td>Minvalue: 0<br>Maxvalue: 65535</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  			<td>appID</td>
  			<td>Integer</td>
  			<td>ID of the application that requested this RPC.</td>
                  <td>Y</td>
  			<td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

Non-default Result Codes:
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED  
	- DISALLOWED
	- USER_DISALLOWED
	- TRUNCATED_DATA

###GetDTCs###

This RPC allows you to request diagnostic module trouble codes from a vehicle module.
HMI Status Requirements

HMILevel needs to be FULL, LIMITED, or BACKGROUND.

###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>Version</th>
  		</tr>
  		<tr>
  			<td>ecuName</td>
  			<td>Integer</td>
  			<td>Name of ECU.</td>
                  <td>Y</td>
                  <td>Min Value: 0<br>Max Value: 65535</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
  		<tr>
  			<td>dtcMask</td>
  			<td>Integer</td>
  			<td>DTC Mask Byte to be sent in diagnostic request to module.</td>
                  <td>N</td>
                  <td>Min Value: 0<br>Max Value: 255</td>
  			<td>SmartDeviceLink 2.0 </td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED  
	- DISALLOWED
	- USER_DISALLOWED
 	- TRUNCATED_DATA

###ScrollableMessage###

Creates a full screen overlay containing a large block of formatted text that can be scrolled with up to 8 SoftButtons defined.
###HMI Status Requirements###

HMILevel needs to be FULL.

###Request###

 <table border="1" rules="all">
 		<tr>
 			<th>Name</th>
 			<th>Type</th>
 			<th>Description</th>
                 <th>Reg.</th>
               <th>Notes</th>
 			<th>Version</th>
 		</tr>
 		<tr>
 			<td>scrollableMessageBody</td>
 			<td>String</td>
 			<td>Body of text that can include newlines and tabs.</td>
                 <td>Y</td>
                 <td></td>
 			<td>SmartDevice Link 1.0 </td>
 		</tr>
 		<tr>
 			<td>timeout</td>
 			<td>Integer</td>
 			<td>App defined timeout.  Indicates how long of a timeout from the last action (i.e. scrolling message resets timeout).</td>
                 <td>N</td>
                 <td>minvalue=1000<br> maxvalue=65535<br> defvalue=30000</td>
 			<td>SmartDevice Link 1.0 </td>
 		</tr>
 		<tr>
 			<td>softButtons</td>
 			<td>SoftButton</td>
 			<td>App defined SoftButtons. If omitted on supported displays, only the system defined "Close" SoftButton will be displayed.</td>
                 <td>N</td>
                 <td>minsize=0<br> maxsize=8</td>
 			<td>SmartDevice Link 1.0 </td>
 		</tr>
  </table>

###Response###

###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- CHAR_LIMIT_EXCEEDED
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- DISALLOWED
	- UNSUPPORTED_RESOURCE
	- REJECTED
	- ABORTED

###Slider###

Creates a full screen or pop-up overlay (depending on platform) with a single user controlled slider.
###HMI Status Requirements###

HMILevel needs to be FULL.

###Request###

 <table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>numTicks</td>
  			<td>Integer</td>
  			<td>Number of selectable items on a horizontal axis.</td>
                  <td>Y</td>
  			<td>Minvalue=2 <br>Maxvalue=26</td>
  			<td>SmartDeviceLink 2.0</td>
 		</tr>

  		<tr>
  			<td>position</td>
  			<td>Integer</td>
  			<td>Initial position of slider control (cannot exceed numTicks),</td>
                  <td>Y</td>
  			<td>Minvalue=1<br>Maxvalue=26</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>sliderHeader</td>
  			<td>String</td>
  			<td>Text header to display</td>
                  <td>N</td>
  			<td>Maxlength=500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>sliderFooter</td>
  			<td>Integer</td>
  			<td>Text footer to display (meant to display min/max threshold descriptors).<br> For a static text footer, only one footer string shall be provided in the array. For a dynamic text footer, the number of footer text string in the array must match the numTicks value.For a dynamic text footer, text array string should correlate with potential slider position index.If omitted on supported displays, no footer text shall be displayed.</td>
                  <td>N</td>
  			<td>Maxlength=500<br>Minvalue=1<br> Maxvalue=26</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>

  		<tr>
  			<td>timeout</td>
  			<td>String</td>
  			<td>App defined timeout.  Indicates how long of a timeout from the last action (i.e. sliding control resets timeout). If omitted, the value is set to 10000.</td>
                  <td>N</td>
  			<td>Minvalue=0<br>Maxvalue=65535<br>Defvalue= 10000</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###
*  SAVED
*  INVALID_DATA
*  OUT_OF_MEMORY
*  TOO_MANY_PENDING_REQUESTS
*  APPLICATION_NOT_REGISTERED
*  GENERIC_ERROR
*  DISALLOWED
*  UNSUPPORTED_RESOURCE
*  REJECTED
*  ABORTED
* TIMED_OUT

###ChangeRegistration###

If the app recognizes during the app registration that the SDL HMI language (voice/TTS and/or display) does not match the app language, the app will be able (but does not need) to change this registration with changeRegistration prior to app being brought into focus.

###HMI Status Requirements###

HMILevel any.

###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>Language</td>
  			<td>Language</td>
  			<td>Requested SDL voice engine (VR+TTS) language registration.</td>
                  <td>Y</td>
  			<td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>hmiDisplayLanguage</td>
  			<td>Language</td>
  			<td>Request display language registration.</td>
                  <td>Y</td>
  			<td>Minvalue=0 <br>Maxvalue=2000000000</td>
  			<td>SmartDeviceLink 2.0</td>
 		</tr>

            <tr>
  			<td>appName</td>
  			<td>String</td>
  			<td>Request new app name registration</td>
                  <td>N</td>
                  <td>maxlength:100</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>ttsName</td>
  			<td>TTSChunk</td>
  			<td>Request new ttsName registration</td>
                  <td>N</td>
                  <td>minsize:1<br> maxsize:100</td>
  			<td>SmartDeviceLink 2.0</td>
 		</tr>
             <tr>
  			<td>ngnMediaScreenAppName</td>
  			<td>String</td>
  			<td>Request new app short name registration</td>
                  <td>N</td>
                  <td>maxlength: 100</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>vrSynonyms</td>
  			<td>String</td>
  			<td>Request new VR synonyms registration</td>
                 <td>N</td>
                  <td>maxlength: 40<br>minsize:1<br>maxsize:100</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###
	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED  
	- DISALLOWED

###Related Operations###

* RegisterAppInterface

###GenericResponse###

Generic Response is sent, when the name of a received msg cannot be retrieved. Only used in case of an error. Currently, only resultCode INVALID_DATA is used.

###Related Operations###

All functions.

###PutFile###

Used to push a binary data onto the SDL module from a mobile device, such as icons and album art.

###Request###
 <table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>FileName</td>
  			<td>String</td>
  			<td>File reference name.</td>
                  <td>Y</td>
  			<td>Maxlength=500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>fileType</td>
  			<td>FileType</td>
  			<td>Selected file type.</td>
                 <td>Y</td>
  			<td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>persistentFile</td>
  			<td>Boolean</td>
  			<td>Indicates if the file is meant to persist between sessions / ignition cycles.<br> If set to TRUE,then the system will aim to persist this file through session / cycles.<br>While files with this designation will have priority over others,<br> they are subject to deletion by the system at any time.<br> In the event of automatic deletion by the system,<br> the app will receive a rejection and have to resend the file.<br> If omitted, the value will be set to false.</td>
                  <td>N</td>
  			<td></td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
  		<tr>
  			<td>systemFile</td>
  			<td>Boolean</td>
  			<td>Indicates if the file is meant to be passed thru core to elsewhere on the system. If set to TRUE, then the system will instead pass the data thru as it arrives to a predetermined area outside of core. If omitted, the value will be set to false.</td>
                  <td>N</td>
  			<td></td>
  			<td>SmartDeviceLink 2.3.2</td>
  		</tr>
  		<tr>
  			<td>offset</td>
  			<td>Float</td>
  			<td>Optional offset in bytes for resuming partial data chunks</td>
                  <td>N</td>
  			<td>Minvalue=0 <br>Maxvalue=100000000000</td>
  			<td>SmartDeviceLink 2.3.2</td>
  		</tr>
  		<tr>
  			<td>length</td>
  			<td>Float</td>
  			<td>Optional length in bytes for resuming partial data chunks. If offset is set to 0, then length is the total length of the file to be downloaded</td>
                  <td>N</td>
  			<td>Minvalue=0<br> Maxvalue=100000000000</td>
  			<td>SmartDeviceLink 2.3.2</td>
 		</tr>
   </table>

###Response###
Response is sent, when the file data was copied (success case). Or when an error occurred.

###Non-default Result Codes:###

•	SUCCESS
•	INVALID_DATA
•	OUT_OF_MEMORY
•	TOO_MANY_PENDING_REQUESTS
•	APPLICATION_NOT_REGISTERED
•	GENERIC_ERROR
•	REJECTED

###Related Operations###
* DeleteFile
* ListFiles

###DeleteFile###

Used to delete a file resident on the SDL module in the app's local cache.
Not supported on first generation SDL vehicles.

###HMI Status Requirements###


###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th>Reg.</th>
                <th>Notes</th>
  			<th>SmartDeviceLink 2.0</th>
  		</tr>
  		<tr>
  			<td>SDLFileName</td>
  			<td>String</td>
  			<td> File reference name.</td>
                  <td>Y</td>
                  <td>maxlength:500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###
* Non-default Result Codes:
* SUCCESS
* INVALID_DATA
* OUT_OF_MEMORY
* TOO_MANY_PENDING_REQUESTS
* APPLICATION_NOT_REGISTERED
* GENERIC_ERROR
* REJECTED

###Related Operations###
* PutFile
* ListFiles

###ListFiles###
Requests the current list of resident filenames for the registered app.

###Request###

No parameters.

####Response###

Returns the current list of resident filenames for the registered app along with the current space available.


###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED

###SetAppIcon###

Used to set existing local file on SDL as the app's icon. Not supported on first generation SDL vehicles.

###Request###
<table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>SDLFileName</td>
  			<td>String</td>
  			<td>File reference name.</td>
                  <td>Y</td>
  			<td>Maxlength=500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>
   </table>

###Response###

###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED

###SetDisplayLayout###

Used to set an alternate display layout. If not sent, default screen for given platform will be shown.

###Request###

<table border="1" rules="all">
  		<tr>
  			<th>Param Name</th>
  			<th>Type</th>
  			<th>Description</th>
                  <th> Req.</th>
  			<th>Notes</th>
  			<th>Version Available</th>
  		</tr>
  		<tr>
  			<td>displayLayout</td>
  			<td>string</td>
  			<td>Predefined or dynamically created screen layout.<br> Currently only predefined screen layouts are defined.<br> Predefined layouts include: "ONSCREEN_PRESETS"<br> Custom screen containing app-defined onscreen presets. <br></td>
                  <td>Y</td>
  			<td>maxlength: 500</td>
  			<td>SmartDeviceLink 2.0</td>
  		</tr>

   </table>

###Response###

###Non-default Result Codes:###

	- SUCCESS
	- INVALID_DATA
	- OUT_OF_MEMORY
	- TOO_MANY_PENDING_REQUESTS
	- APPLICATION_NOT_REGISTERED
	- GENERIC_ERROR
	- REJECTED

###Notifications###

Notifications indicate to the application that an event has happened on SDL. These events include things such as: the user pressing a button, user-initiated interactions completing, a change in HMILevel or AudioStreamingState, etc. The notification indicates that the event has occurred, and provides data associated with that event (e.g. an interaction selection, button name, etc.).
The HMI Status Requirements section for each notification indicates under which HMI Status conditions the notification can be received.
Notifications do not contain a correlationID because a notification does not correlate to any specific request.

###OnButtonEvent###

Notifies application that user has depressed or released a button to which the application has subscribed.
Further information about button events and button-presses can be found at SubscribeButton.
HMI Status Requirements

<table border="1" rules="all">
  		<tr>
  			<th>Element</th>
  			<th>Requirement</th>
  		</tr>
 		<tr>
 			<td>HMILevel</td>
  			<td> The application will receive OnButtonEvent notifications for all subscribed buttons when HMILevel is FULL.
The application will receive OnButtonEvent notifications for subscribed media buttons when HMILevel is LIMITED.
Media buttons include SEEKLEFT, SEEKRIGHT, TUNEUP, TUNEDOWN, and PRESET_0-PRESET_9.
The application will not receive OnButtonEvent notification when HMILevel is BACKGROUND</td>
  			  		</tr>
 <tr>
 			<td>AudioStreamingState</td>
  			<td> ANY</td>
  			  		</tr>
<tr>
 			<td>SystemContext</td>
  			<td> MAIN, VR. In MENU, only PRESET buttons. In VR, pressing any subscribable button will cancel VR.</td>
  			  		</tr>

  </table>
<table  border="1" rules="all">
  <tr>
  <th>Name</th>
  <th>Type</th>
  <th>Description</th>
  <th>Req</th>
  <th>Notes</th>
  <th>SmartDeviceLink Ver Available</th>
  </tr>
  <tr>
  <td>buttonName</td>
  <td>ButtonName</td>
  <td>Name of the button which triggered this event</td>
  <td></td>
  <td></td>
  <td>SmartDeviceLink 1.0</td>
  </tr>
  <tr>
  <td>buttonEventMode</td>
  <td>ButtonEventMode</td>
  <td>Indicats button was depressed (DOWN) or released (UP)</td>
  <td></td>
  <td></td>
  <td>SmartDeviceLink 1.0</td>
  </tr>
  <tr>
  <td>customButtonID</td>
  <td>Integer</td>
  <td>If ButtonName is CUSTOM_BUTTON", this references the integer ID passed
  by a custom button. (e.g. softButton ID)</td>
  <td>N</td>
  <td>Minvalue=0 Maxvalue=65536</td>
  <td>SmartDeviceLink 2.0</td>
  </tr>
  </table>
###Related Operations###

* SubscribeButton
* UnsubscribeButton

###Example Function Call###

```java
	@Override
	public void onOnButtonEvent(OnButtonEvent notification) {
		if (notification.getButtonEventMode() == BUTTONDOWN ) {
			if (notification.getButtonName() == SEEKRIGHT) {
				_audioDetails.skipAudioPlayer();
			}
		}
		}
```
