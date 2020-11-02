The following code can be pasted into a static html webpage (e.g. Github pages) in order to instantiate Mirador. Then, in order to add your own manifests, you can  replace the examples that are provided in the "catalog" with your own.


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