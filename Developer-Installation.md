<h3>Developer Installation</h3>

<p>
We prefer to use one of the following IDE softwares.
<ul>
<li><a href="https://www.jetbrains.com/de-de/idea/">IntelliJ IDEA</a>
<li><a href="https://www.eclipse.org/downloads/">Eclipse</a>
<li><a href="https://code.visualstudio.com/">Visual Studio Code</a>
<li><a href="https://atom.io/">Atom</a>
</ul>
</p>
<p>
In our example we used the IDE IntelliJ IDEA.
</p>

<h4>Creating Project</h4>
<p>
After starting the developer IDE it will open a new window where you can create on the right side an new project.
</p>
<img src="https://i.gyazo.com/e6aad9bde0ffdd45224098d045924bce.png"><br>
<p>
Select on the left side "Java" and continue without selecting checkboxes.<br>
Setup the project name and the location. and click on finish<br>
</p>

<h4>Creating Package<h4>
<p>
To start the developing we need a <a href="https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html">package</a>.<br>
Right click on the left side on the "src" direcotry and click on "new". <br>
Select package and fill it with a name. Example: org.example.test<br>
</p>
<img src="https://i.gyazo.com/b46bfe477dff8f7a8e0e0abe18366960.png">

<h4>Creating the Main class</h4>
<p>
Select on the left side "Java Class" on the package and call it "Main" or your project name.<br>
</p>
<img src="https://i.gyazo.com/8d0127daab469081dd9c17a1e3cfbcaa.png">

<h4>Downloading libraries</h4>
<p>
We need two libraries<br>
<ul>
<li><a href="https://papermc.io/downloads#Paper-1.16">PaperSpigot</a></li>
<li><a href="https://www.spigotmc.org/resources/mzp-core-api-dynamic-sql-inventory-anvil-itembuilder-title-actionbar-more.85694/">MZP-Core</a></li>
</ul>
</p>

<h4>Setuping libraries<h4>
<p>
Click in header bar on "File -> Project Structures"<br>
In the new window, click on left side on "libraries" and create an new entry. <br>
Select one of the downloaded libraries and continue it with the second one. <br>
</p>
<img src="https://i.gyazo.com/e16e7b3cfbde75262cfc4e9ee3cc2d36.png">

<h4>Setuping Artifacts</h4>
<p>
Switch to the "Artifacts" section and create an new Entry "JAR -> Empty".<br>
Give the Artifact an name. Check the "Include in project build" checkbox.<br>
In right view, it is important to include the project source.
</p>
<img src="https://i.gyazo.com/c2ef63a8254f3b6a3e26206e8e89469b.png">
<p>Click on "Put into Output Root", apply and close the window.

<p>
The installation is done. Well done!<br>
Continue with the next tutorial Hello World
</p>