# List of files used in komodo extension developer

root
## chrome.manifest

* content alias

content jphpextgen jar:jphpextgen.jar!/content/

* skin alias

skin jphpextgen classic/1.0 jar:jphpextgen.jar!/skin/

* locale alias

locale jphpextgen en-US jar:jphpextgen.jar!/locale/en-US/


* overlay files 

overlay chrome://komodo/content/komodo.xul chrome://jphpextgen/content/jphpextgen_overlay.xul
overlay chrome://komodo/content/pref/pref-jphp.xul  chrome://jphpextgen/content/pref/pref-jphpOverlay.xul

## Install.rdf

* user data
* target application

<code>

<?xml version="1.0"?>
<RDF xmlns="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
     xmlns:em="http://www.mozilla.org/2004/em-rdf#">
    <Description about="urn:mozilla:install-manifest">
        <em:id>jphpextgen@silverpcgroup.com</em:id>
        <em:name>jphpextgen</em:name>
        <em:version>0.1b</em:version>
        <em:description></em:description>
        <em:creator>Me</em:creator>
        <em:homepageURL>http://silverpcgroup.com/jphpextgen</em:homepageURL>
        <em:type>2</em:type> <!-- type=extension -->

        <em:targetApplication>
            <Description>
                <!-- Komodo IDE's uuid -->
                <em:id>{36E66FA0-F259-11D9-850E-000D935D3368}</em:id>
                <em:minVersion>6.0</em:minVersion>
                <em:maxVersion>9.*</em:maxVersion>
            </Description>
        </em:targetApplication>
        <em:targetApplication>
            <Description>
                <!-- Komodo Edit's uuid -->
                <em:id>{b1042fb5-9e9c-11db-b107-000d935d3368}</em:id>
                <em:minVersion>6.0</em:minVersion>
                <em:maxVersion>9.*</em:maxVersion>
            </Description>
        </em:targetApplication>
    </Description>
</RDF>

</code>

# root/content

## komodoOverlay.xul
contains list of menu selections

<code>

    <?xml version="1.0" encoding="utf-8" ?>

</code>

*  Location of language file used with xul 

<code>

    <!DOCTYPE overlay SYSTEM "chrome://jphpext/locale/jphpextgen.dtd">

</code>

* location of stylesheets

<code>

    <?xml-stylesheet href="chrome://createjphpextproject/skin/komodoOverlay.css" type="text/css" ?>
    <?xml-stylesheet href="chrome://createjphpextproject/skin/hyperlink/cssImagePreview.css" type="text/css" ?>

</code>

* overlay id

<code>
    
    <overlay id="createjphpextproject" xmlns="http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul">

</code>

* scripts used in xul

<code>
    
    <script type="application/x-javascript;version=1.7" src="chrome://komodo/content/library/encodingmenu.js" />
    <script type="application/x-javascript"             src="chrome://jphpextgen/content/createJPHPExtProject.js" />
    <script type="application/x-javascript"             src="chrome://jphpextgen/content/scripts/statusbar.js" />

</code>

* menubar

<code>
    
    <menubar id="menubar_main">
    
</code>

* inserts menu after helpmenu

<code>
    
		<menu id="jphptools" label="JPHP Tools" insertafter="helpMenu">
			<menupopup>
            
</code>
            
* first menu item about
        
<code>
    
                    <menuitem id="info" label="About JPHP Tools …"     oncommand="window.openDialog('chrome://jphpextgen/content/info/info.xul','Info','chrome,centerscreen,modal');"
                        class="menuitem-iconic" image="chrome://jphpextgen/content/skin/classic/images/information.png"/>
                    <menuseparator />
                    <menuitem id="createJPHPExtProject"
                            label="Create Joomla Extension Project"
                            oncommand="ko.jphpextgen.createExtGenProject('jphp');"
                            class="menuitem-iconic"/>
                    <menuseparator />
                    <menuitem id="modifyJPHPExtPrefs"
                            label="Modify Joomla Extension Prefs"
                            oncommand="window.openDialog('chrome://jphpextgen/content/pref/jextprefs.xul','Info','chrome,centerscreen,modal');"
                            class="menuitem-iconic"/>
                    <menuseparator />
                </menupopup>
            </menu>
        </menubar>
    </overlay>
                 

</code>

*   draws a line on the menu list

<code>
    
    <menuseparator />
    
</code>
