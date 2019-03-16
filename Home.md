## Classes

<dl>
<dt><a href="#PackageManager">PackageManager</a></dt>
<dd><p>A class to represent a unified package manager</p>
</dd>
<dt><a href="#PackageManagerUtils">PackageManagerUtils</a></dt>
<dd><p>Utils around package managers</p>
</dd>
<dt><a href="#PathUtils">PathUtils</a></dt>
<dd><p>Extra utils around the use of the path module</p>
</dd>
<dt><a href="#GitManager">GitManager</a></dt>
<dd><p>A class to hold git operations</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#request">request</a></dt>
<dd><p>In TEST file</p>
</dd>
<dt><a href="#express">express</a></dt>
<dd><p>It&#39;s a test.</p>
</dd>
</dl>

<a name="PackageManager"></a>

## PackageManager
A class to represent a unified package manager

**Kind**: global class  
<a name="new_PackageManager_new"></a>

### new PackageManager()

| Param |
| --- |
| options.executableCommand | 
| options.runCommand | 

<a name="PackageManagerUtils"></a>

## PackageManagerUtils
Utils around package managers

**Kind**: global class  
<a name="PackageManagerUtils.getPackageManager"></a>

### PackageManagerUtils.getPackageManager() ⇒ [<code>PackageManager</code>](#PackageManager)
Returns the selected package manager to use

**Kind**: static method of [<code>PackageManagerUtils</code>](#PackageManagerUtils)  
<a name="PathUtils"></a>

## PathUtils
Extra utils around the use of the path module

**Kind**: global class  
<a name="PathUtils.doesPathExists"></a>

### PathUtils.doesPathExists(path) ⇒ <code>boolean</code>
Checks if a given path exists or not

**Kind**: static method of [<code>PathUtils</code>](#PathUtils)  

| Param |
| --- |
| path | 

<a name="GitManager"></a>

## GitManager
A class to hold git operations

**Kind**: global class  

* [GitManager](#GitManager)
    * [new GitManager()](#new_GitManager_new)
    * _instance_
        * [.gitRootDirectory](#GitManager+gitRootDirectory) : <code>string</code>
    * _static_
        * [.hasChanges()](#GitManager.hasChanges) ⇒ <code>Boolean</code>
        * [.getInitialCommitHash()](#GitManager.getInitialCommitHash) ⇒ <code>string</code> \| <code>undefined</code>
        * [.isInitialCommitExists()](#GitManager.isInitialCommitExists) ⇒ <code>Boolean</code>
        * [.getGitRootDirectory()](#GitManager.getGitRootDirectory) ⇒ <code>string</code>

<a name="new_GitManager_new"></a>

### new GitManager()
The constructor for the GitManager class.
By default sets the gitRootDirectory field.

<a name="GitManager+gitRootDirectory"></a>

### gitManager.gitRootDirectory : <code>string</code>
The git root directory path

**Kind**: instance property of [<code>GitManager</code>](#GitManager)  
<a name="GitManager.hasChanges"></a>

### GitManager.hasChanges() ⇒ <code>Boolean</code>
Checks if we have uncommited changes or not

**Kind**: static method of [<code>GitManager</code>](#GitManager)  
**Returns**: <code>Boolean</code> - if the local git has uncommited changes  
<a name="GitManager.getInitialCommitHash"></a>

### GitManager.getInitialCommitHash() ⇒ <code>string</code> \| <code>undefined</code>
Gets the first commit hash on the current branch

**Kind**: static method of [<code>GitManager</code>](#GitManager)  
**Returns**: <code>string</code> \| <code>undefined</code> - The has of the first commit (of one exists)  
<a name="GitManager.isInitialCommitExists"></a>

### GitManager.isInitialCommitExists() ⇒ <code>Boolean</code>
Checks if an initial commit exists in the current branch

**Kind**: static method of [<code>GitManager</code>](#GitManager)  
**Returns**: <code>Boolean</code> - True if exists. False - no commits were made on thie branch.  
<a name="GitManager.getGitRootDirectory"></a>

### GitManager.getGitRootDirectory() ⇒ <code>string</code>
Gets the project's git root directory

**Kind**: static method of [<code>GitManager</code>](#GitManager)  
**Returns**: <code>string</code> - the git root directory  
<a name="request"></a>

## request
In TEST file

**Kind**: global constant  
<a name="express"></a>

## express
It's a test.

**Kind**: global constant  
