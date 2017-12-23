THE BLACK ENGINE ITSELF.
<div class=""><b>Extends:</b> MessageDispatcher</div>

<h2>Methods</h2><a href="#Black" class="method-name">constructor</a><a href="#pause" class="method-name">pause</a><a href="#resume" class="method-name">resume</a><a href="#addSystem" class="method-name">addSystem</a><a href="#removeSystem" class="method-name">removeSystem</a><a href="#start" class="method-name">start</a><a href="#stop" class="method-name">stop</a><a href="#onTagUpdated" class="method-name">onTagUpdated</a><a href="#onChildrenAdded" class="method-name">onChildrenAdded</a><a href="#onChildrenRemoved" class="method-name">onChildrenRemoved</a><a href="#onComponentAdded" class="method-name">onComponentAdded</a><a href="#onComponentRemoved" class="method-name">onComponentRemoved</a><a href="#on" class="method-name">on</a><a href="#hasOn" class="method-name">hasOn</a><a href="#removeOn" class="method-name">removeOn</a><a href="#post" class="method-name">post</a><h2>Properties</h2><a href="#root" class="method-name">root</a><a href="#video" class="method-name">video</a><a href="#simulationTimestep" class="method-name">simulationTimestep</a><a href="#simulationTimestep" class="method-name">simulationTimestep</a><a href="#FPS" class="method-name">FPS</a><a href="#maxAllowedFPS" class="method-name">maxAllowedFPS</a><a href="#maxAllowedFPS" class="method-name">maxAllowedFPS</a><a href="#viewport" class="method-name">viewport</a><a href="#containerElement" class="method-name">containerElement</a><a href="#uptime" class="method-name">uptime</a><a href="#pauseOnHide" class="method-name">pauseOnHide</a><a href="#pauseOnHide" class="method-name">pauseOnHide</a><a href="#pauseOnBlur" class="method-name">pauseOnBlur</a><a href="#pauseOnBlur" class="method-name">pauseOnBlur</a><a href="#enableFixedTimeStep" class="method-name">enableFixedTimeStep</a><a href="#isPaused" class="method-name">isPaused</a><a href="#enableFixedTimeStep" class="method-name">enableFixedTimeStep</a>
<div class="method-info">
<a name="Black"></a>
<h3>Black(containerElementId, rootClass, videoDriverClass) <span class="id-kind-method">constructor</span></h3>
Creates a new Black instance.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>containerElementId</td>
<td>string</td>
<td>true</td>
<td>-</td>
<td>The id of an DOM element.</td>
</tr>
<tr>
<td>rootClass</td>
<td>function</td>
<td>true</td>
<td>-</td>
<td>Type name of an GameObject to start execution from.</td>
</tr>
<tr>
<td>videoDriverClass</td>
<td>function</td>
<td>false</td>
<td>-</td>
<td>Type name of an VideoDriver (VideoNullDriver, DOMDriver or CanvasDriver)</td>
</tr>
</table>


</div>

<div class="method-info">
<a name="pause"></a>
<h3>pause() <span class="id-kind-method">method</span></h3>
Pauses all engine update logic. Note: RAF is not going to be paused and will work in background.


<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="resume"></a>
<h3>resume() <span class="id-kind-method">method</span></h3>
Resumes update execution.


<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="addSystem"></a>
<h3>addSystem(system) <span class="id-kind-method">method</span></h3>
Adds a given system to the execution list.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>system</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/System">System</a></td>
<td>true</td>
<td>-</td>
<td>The System object you want to add.</td>
</tr>
</table>

<span class="doc-returns">Returns</span><a href="http://blacksmith2d.io/Docs/API/core/System">System</a>
</div>

<div class="method-info">
<a name="removeSystem"></a>
<h3>removeSystem(system) <span class="id-kind-method">method</span></h3>
Removes the given system from execution list.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>system</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/System">System</a></td>
<td>true</td>
<td>-</td>
<td>The System instance to remove.</td>
</tr>
</table>

<span class="doc-returns">Returns</span><a href="http://blacksmith2d.io/Docs/API/core/System">System</a> | null
</div>

<div class="method-info">
<a name="start"></a>
<h3>start() <span class="id-kind-method">method</span></h3>
Boots up the engine!


<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="stop"></a>
<h3>stop() <span class="id-kind-method">method</span></h3>
Stops any executions, destroys resources and scene.


<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="onTagUpdated"></a>
<h3>onTagUpdated(child, oldTag, newTag) <span class="id-kind-method">method</span></h3>
-

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>child</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/GameObject">GameObject</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>oldTag</td>
<td>string | null</td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>newTag</td>
<td>string | null</td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="onChildrenAdded"></a>
<h3>onChildrenAdded(child) <span class="id-kind-method">method</span></h3>
-

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>child</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/GameObject">GameObject</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="onChildrenRemoved"></a>
<h3>onChildrenRemoved(child) <span class="id-kind-method">method</span></h3>
-

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>child</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/GameObject">GameObject</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="onComponentAdded"></a>
<h3>onComponentAdded(child, component) <span class="id-kind-method">method</span></h3>
-

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>child</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/GameObject">GameObject</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>component</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/Component">Component</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="onComponentRemoved"></a>
<h3>onComponentRemoved(child, component) <span class="id-kind-method">method</span></h3>
-

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>child</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/GameObject">GameObject</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>component</td>
<td><a href="http://blacksmith2d.io/Docs/API/core/Component">Component</a></td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="on"></a>
<h3>on(name, callback, context) <span class="id-kind-method">method</span></h3>
Listens to message by given name

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>true</td>
<td>-</td>
<td>Name of a message to listen</td>
</tr>
<tr>
<td>callback</td>
<td>function</td>
<td>true</td>
<td>-</td>
<td>The callback function</td>
</tr>
<tr>
<td>context</td>
<td>Object</td>
<td>false</td>
<td>-</td>
<td>The context for callback function</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="hasOn"></a>
<h3>hasOn(name) <span class="id-kind-method">method</span></h3>
Returns true if this object is subscribed for any messages with a given name.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>true</td>
<td>-</td>
<td>Message name to check.</td>
</tr>
</table>

<span class="doc-returns">Returns</span>boolean — True if found.
</div>

<div class="method-info">
<a name="removeOn"></a>
<h3>removeOn(name, callback) <span class="id-kind-method">method</span></h3>
Removes listener.If callback is null then all callbacks will be removed.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>true</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>callback</td>
<td>function</td>
<td>false</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="post"></a>
<h3>post(name, params) <span class="id-kind-method">method</span></h3>
Sends message with given pattern and params

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>true</td>
<td>-</td>
<td>The name of a message</td>
</tr>
<tr>
<td>params</td>
<td>*</td>
<td>true</td>
<td>-</td>
<td>A list of params to send</td>
</tr>
</table>

<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="root"></a>
<h3>root <span class="id-kind-property">property</span></h3>
Returns the root GameObject.
<span class="doc-returns">Returns</span><a href="http://blacksmith2d.io/Docs/API/core/GameObject">GameObject</a>
</div>

<div class="method-info">
<a name="video"></a>
<h3>video <span class="id-kind-property">property</span></h3>
Returns current video driver instance.
<span class="doc-returns">Returns</span><a href="http://blacksmith2d.io/Docs/API/drivers/VideoNullDriver">VideoNullDriver</a>
</div>

<div class="method-info">
<a name="simulationTimestep"></a>
<h3>simulationTimestep <span class="id-kind-property">property</span></h3>
If `enableFixedTimeStep` is set to `true` returns number of milliseconds fixed-time-step will run over.
<span class="doc-returns">Returns</span>number
</div>

<div class="method-info">
<a name="simulationTimestep"></a>
<h3>simulationTimestep <span class="id-kind-property">property</span></h3>
Sets the number of milliseconds for fixed-time-step to run over.
<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="FPS"></a>
<h3>FPS <span class="id-kind-property">property</span></h3>
Returns current frame rate
<span class="doc-returns">Returns</span>number
</div>

<div class="method-info">
<a name="maxAllowedFPS"></a>
<h3>maxAllowedFPS <span class="id-kind-property">property</span></h3>
Returns max number of updates engine must do in a second.
<span class="doc-returns">Returns</span>number
</div>

<div class="method-info">
<a name="maxAllowedFPS"></a>
<h3>maxAllowedFPS <span class="id-kind-property">property</span></h3>
maxAllowedFPS - Sets the number of update engine must do per second.
<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="viewport"></a>
<h3>viewport <span class="id-kind-property">property</span></h3>
Returns the current viewport instance. Used to get size of a game screen, or listen for resize messages.
<span class="doc-returns">Returns</span><a href="http://blacksmith2d.io/Docs/API/core/Viewport">Viewport</a>
</div>

<div class="method-info">
<a name="containerElement"></a>
<h3>containerElement <span class="id-kind-property">property</span></h3>
Retruns the DOM element the engine runs in.
<span class="doc-returns">Returns</span>Element
</div>

<div class="method-info">
<a name="uptime"></a>
<h3>uptime <span class="id-kind-property">property</span></h3>
Returns amount of seconds since engine start.
<span class="doc-returns">Returns</span>number
</div>

<div class="method-info">
<a name="pauseOnHide"></a>
<h3>pauseOnHide <span class="id-kind-property">property</span></h3>
Returns if engine should be automatically paused when window is hidden.
<span class="doc-returns">Returns</span>boolean
</div>

<div class="method-info">
<a name="pauseOnHide"></a>
<h3>pauseOnHide <span class="id-kind-property">property</span></h3>
Sets if engine should be automatically paused when window is hidden.
<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="pauseOnBlur"></a>
<h3>pauseOnBlur <span class="id-kind-property">property</span></h3>
Returns if engine should be automatically paused when container element is blured.
<span class="doc-returns">Returns</span>boolean
</div>

<div class="method-info">
<a name="pauseOnBlur"></a>
<h3>pauseOnBlur <span class="id-kind-property">property</span></h3>
Sets if engine should be automatically paused when container element is blured.
<span class="doc-returns">Returns</span>void
</div>

<div class="method-info">
<a name="enableFixedTimeStep"></a>
<h3>enableFixedTimeStep <span class="id-kind-property">property</span></h3>
Returns if fixed-time-step update should happen. When disabled the physics system and other systems may not work.
<span class="doc-returns">Returns</span>boolean
</div>

<div class="method-info">
<a name="isPaused"></a>
<h3>isPaused <span class="id-kind-property">property</span></h3>
Returns True if engine is paused.
<span class="doc-returns">Returns</span>boolean
</div>

<div class="method-info">
<a name="enableFixedTimeStep"></a>
<h3>enableFixedTimeStep <span class="id-kind-property">property</span></h3>
Sets if fixed-time-step update should happen. When disabled the physics system and other systems may not work.
<span class="doc-returns">Returns</span>void
</div>
