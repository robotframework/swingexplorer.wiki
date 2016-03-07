# Launching Swing Explorer from a command line

To launch Swing Explorer from IDE it is recommended to use IDE plugins. Currently plug-ins for NetBeans and Eclipse IDE are available. In case you want to use Swing Explorer without IDE or just execute it manually you have to download the following two Jar files from:

*     swexpl.jar - Swing Explorer UI
*     swag.jar - Instrumentation agent

The files can be downloaded from here. The instrumentation agent optional. It is needed when Event Dispatch Thread violation monitoring or Addition trace functionality is necessary. If you don't need it you can leave with just swexpl.jar. To launch full version of Swing Explorer with your application please download Jar files mentioned above and use the following command:

    `java -javaagent:swag.jar -Xbootclasspath/a:swag.jar -cp swexpl.jar;<your_class_path> org.swingexplorer.Launcher <your_main_class>`

for instance for SwingSet the command line looks like this:

    `java -javaagent:swag.jar -Xbootclasspath/a:swag.jar -classpath swexpl.jar;SwingSet2.jar org.swingexplorer.Launcher SwingSet2`

