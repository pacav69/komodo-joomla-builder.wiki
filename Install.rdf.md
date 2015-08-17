## Install.rdf
* Located in root
* user data
* target application

====================
* required header

    <?xml version="1.0"?>

  <RDF xmlns="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
       xmlns:em="http://www.mozilla.org/2004/em-rdf#">
      <Description about="urn:mozilla:install-manifest">
* Unique id application@mysite.com
        <em:id>jphpextgen@silverpcgroup.com</em:id>
* extension name
        <em:name>myext</em:name>
* version number
        <em:version>0.1</em:version>
* unpack true for Extension to remain uncompressed
        <em:unpack>true</em:unpack>
* Extension description that will appear in addons
        <em:description>Extension Description</em:description>
* creator's name
        <em:creator>Me</em:creator>
* website of extension
        <em:homepageURL>http://myweb.com/myext</em:homepageURL>
* icon that will appear in addons
** note that myext refers to the extension's root directory


     <em:iconURL>chrome://myext/skin/images/extensiondev.png</em:iconURL>

* type of Extension
        <em:type>2</em:type> <!-- type=extension -->
* target Application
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
