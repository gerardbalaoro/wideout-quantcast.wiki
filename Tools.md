Collection of tools and applications
that I found useful during development

<br/>

## Adobe Animate DevTools
A self developed Chrome Extension for debugging Adobe Animate
HTML5 projects. Useful on preview links.
This will add play / pause controls, frame by frame navigation,
and screenshot and recoding features.

To install,
<a href="../../raw/develop/animate-devtools/dist/animate-devtools.zip" download>download the extension</a>
and extract it in a safe folder.

Go to your [chrome extensions page](chrome://extensions), and enable **`Developer mode`**
on the top right corner. Then, drag and drop the folder to the extensions page.

To use, you must enable it for each website. Click the icon in the extensions
panel, then click **`Enable on page`** and do a hard reload.

<p align="center">
	<figure align="center">
		<img src="images/animate-devtools.gif" alt="Adobe Animate Developer Tools"><br/>
		<figcaption align="center">
			<small><b>Adobe Animate Developer Tools</b></small>
		</figcaption>
	</figure>
</p>


:exclamation: This extension does not work if HTML files opened locally 
(opening the file using finder). This is only compatible with files
hosted in a server or on the page opened by Adobe Animate's play movie feature.

<br/>

## Teseve

A lightweight and easy to use static web server. Useful for viewing creatives
that have dynamic content such as those using the 
[Dynamic Carousel Template](./Adobe-Animate-Template:-Dynamic-Carousel).

To install, download the binary for your operating system from their
[releases page](https://github.com/teseve/teseve/releases).
Extract the file and double click it to run. You may have to grant
it some permissions depending on your system. For Mac OS users,
consider copying it to your Applications folder to install it on your system.

To use, simply drag the folder you want to preview to the in the window,
or click the **`Change`** button to use finder to select your folder.
Then, click the link after the "**Your server is ready**" to open it 
on your browser.
