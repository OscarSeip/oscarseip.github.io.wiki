The following code can be pasted into a static html webpage in order to install Mirador (for more information see: https://github.com/ProjectMirador/mirador/wiki/M3---Mirador-3-Frequently-Asked-Questions#q-how-do-i-install-mirador or use this example: https://glitch.com/edit/#!/mirador-start?path=index.html%3A20%3A37). Then, in order to add your own manifests, you can  replace the examples that are provided in the "catalog" with your own. You can find additional configuration options here: https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js


    <!DOCTYPE html>
    <html>
    <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:300,400,500">
    </head>
    <body>
    <div id="my-mirador"></div> 
    <script src="https://unpkg.com/mirador@rc/dist/mirador.min.js"></script>
    <script type="text/javascript">
      var mirador = Mirador.viewer({
        "id": "my-mirador",
        "selectedTheme": "dark",
        "openManifestsPage": true,
        "workspace": {
        "isWorkspaceAddVisible": true
        },
      "catalog" : [
          {"manifestId": "https://raw.githubusercontent.com/OscarSeip/oscarseip.github.io/master/Manifests/7LICDDCH/manifest.json", "provider": "University of Virginia Library"}, /* Perrière, Le theatre de bons engins, 1540 */
          {"manifestId": "https://raw.githubusercontent.com/OscarSeip/oscarseip.github.io/master/Manifests/6AVF8YTD/manifest.json", "provider": "BSB"}, /* Cardano, Artis magnae, 1545 */
      ],
      "annotations": {
    "htmlSanitizationRuleSet": 'iiif', // See src/lib/htmlRules.js for acceptable values
    "filteredMotivations": ['oa:commenting', 'oa:tagging', 'sc:painting', 'commenting', 'tagging'],
    },  
      });
    </script>
    </body>
    </html>