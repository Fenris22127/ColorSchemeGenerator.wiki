# Using the Color Scheme Generator
<ol>
<li>Download the latest release file (the <code>.jar</code> file) from the <a href="https://github.com/Fenris22127/ColorSchemeGenerator/releases">releases page</a>.</li>
<li>Open the file by double clicking it.</li>
</ol>

# Troubleshooting
If the <code>.jar</code> file doesn't work or double-clicking it results in an error, such as: <code>Error: A JNI error has occurred, please check your installation and try again</code>, your Java version might not be recent enough. The program requires Java 8 to run. The following steps will guide you through updating your Java version.

## Checking the Java version
### Windows
1. Open the Terminal by pressing the Windows key and searching for Terminal
2. Type `java -version` and hit enter. You should see something like this:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/adc33889-93ab-4cc8-98b9-4d32e776e478" width="600"/>

3. If nothing happens or your Java version is lower than 1.8.0, follow these steps described <a href="#installing-java">here</a> to update your Java version. If your Java version is higher than 1.8.0, you should be able to run the program without any issues.

### macOS
1. Open your Spotlight, search Terminal and open it.
2. Type `java -version` and hit enter. You should see something like this:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/9f2102d7-9a36-4849-874a-f7f26d5b7fc3" width="600"/>

3. If nothing happens or your Java version is lower than 1.8.0, follow these steps described <a href="#installing-java">here</a> to update your Java version. If your Java version is higher than 1.8.0, you should be able to run the program without any issues.


## Installing Java
<a id="installing-java"></a>

<ol>
<li> Go to the <a href="https://www.java.com/en/download/manual.jsp">Java Archive Downloads</a> and look for your operating system or check below for the direct download link.</li>
<li> Download the appropriate file for your operating system.
<ul>
<li>If you are using Windows, click on <code>Windows Online</code> — <a href="https://javadl.oracle.com/webapps/download/AutoDL?BundleId=249848_43d62d619be4e416215729597d70b8ac">Direct Link</a>
</li>
<li>If you are using Mac OS, click on <code>macOS x64</code> or <code>macOS ARM64</code>, depending on your version (find out which version you are on by clicking on the Apple-Logo in the upper-left corner, then choose 'About This Mac'. Under 'macOS', you will see the version name, followed by the version number) — <a href="https://javadl.oracle.com/webapps/download/AutoDL?BundleId=249843_43d62d619be4e416215729597d70b8ac">Direct Link (version 10.7.3+)</a>/<a href="https://javadl.oracle.com/webapps/download/AutoDL?BundleId=249841_43d62d619be4e416215729597d70b8ac">Direct Link (version 12+)</a>
</li>
</ul>
</li>
<li>Execute the JDK Installer by double-clicking it and click <code>yes</code> if it requests system permission.</li>
<li>Now, the Installer Welcome Screen should open. Click on <code>Next</code> to change the installation location if required. Click <code>Next</code> again to start the installation. After successfully installing Java, you can click <code>Close</code>.</li>
</ol>

<b>The following steps might not be necessary but should be followed if the program does not work.</b>

### Windows
<ol>
<li>Windows 11: Press the Windows key and enter <code>environment variables</code>, then open <code>Edit the system environment variables</code>.<br>
Windows 10: Press <code>Windows key + R</code> and enter <code>sysdm.cpl</code> into the dialogue, then hit enter.</li>
<li>A window titled <code>System Properties</code> should have opened. Switch to the <code>Advanced</code> tab.</li>
<li>Click on <code>Environment Variables</code></li>
<li>Under <code>System Variables</code> look for <code>JAVA_HOME</code>.<br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/a18ab69f-f6e0-45ca-8f29-1f734c50f522" width="400"/>
<ul>
<li> If it is there, double-click it and verify, that the variable value is the path to the installed Java version. This is usually <code>C:\Program Files\Java\[jdk-##]</code> with the <code>##</code> representing the version number (e.g. Java 18 would be jdk-18).</li>
<li>If it is not there, click <code>New</code>, enter <code>JAVA_HOME</code> as the variable name and the path to the installed Java version (usually <code>C:\Program Files\Java\[jdk-##]</code> with the <code>##</code> representing the version number) <br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/6db239a9-776c-430e-9294-902a0637e01c" width="500"/>
</li>
</ul>
</li>
<li>Then look for <code>PATH</code> and double-click it.<br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/bd104a3a-bf62-4a00-9f9e-0dd533dc61fb" width="400"/>
</li>
<li>If not already there, click <code>New</code> and add <code>%JAVA_HOME%\bin</code>.<br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/ab04206f-8daa-470c-8cd7-2129d7c1bbbd" width="400"/>
</li>
<li>Close the windows with the <code>OK</code> buttons.</li>
<li>Press the Windows key and type in <code>Terminal</code> but run it as an administrator by right-clicking it and then clicking <code>Run as administrator</code>.</li>
<li>Enter <code>javac --version</code> and hit enter. The Java version should now be displayed.</li>
<li>Press the Windows key, type in <code>Control Panel</code> and open it.</li>
<li>Open the <code>Programs</code> page and click on <code>Java</code>.</li>
<li>Switch to the <code>Java</code> tab in the window that should have opened and click on <code>View</code>.</li>
<li> A new window with a table should now open. Click on <code>Find</code> and then on <code>Next</code> in the JRE Finder.<br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/7f66e3c9-9fd2-43f5-b0c1-7cec96ff06f5" width="400"/>
</li>
<li>Enter the file path to the Java installation as determined in Step 4 of <a href="#installing-java">installing Java</a> and click on <code>Finish</code>.<br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/a5c6954d-4b1f-4a58-b7f3-c1e95eba42b1" width="400"/>
</li>
<li>Click <code>Okay</code>, then <code>Apply</code> and restart your PC to make sure that all changes will be applied.</li>
</ol>

### macOS
<ol>
<li>Open your Spotlight, search <code>Terminal</code> and open it.</li>
<li> If you don’t know where the JDK was installed, enter <code>/usr/libexec/java_home</code> and press enter. It’s usually under <code>/Library/Java/JavaVirtualMachines/</code><br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/9eace33b-0c03-4eca-9491-cf86c5ca9f18" width="500"/>
</li>
<li>Find the path to the target file by typing open <code>~/.bash-profile</code> and hitting enter. The file will be opened automatically.</li>
<li>The current Java Home variable will usually be in the first line and looks like this (<code>[jdk-##]</code> is the Java version, e.g. Java 18 would be jdk-18)<br>
<code>export JAVA_HOME=/Library/Java/JavaVirtualMachines/[jdk-##].jdk/Contents/Home</code></li>
<li>Replace the file path behind the <code>=</code> with the path to your JDK as determined in Step 2 and make sure to not leave a space behind the <code>=</code><br>
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/43a76530-49ba-42cf-8fe1-027501ba64be" width="650"/>
</li>
<li>Save the file with <code>CMD + S</code> (the original file should now be modified) and close it.</li>
<li>Execute the new file by reopening the Terminal.</li>
<li> Verify that the new Java version was set by entering <code>java -version</code> and hitting enter. The Java version that will be displayed should match the version you just set.</li>
<li>Now restart your PC to make sure that all changes will be applied.</li>
</ol>
